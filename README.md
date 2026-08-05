# MAP: Modern Asynchronous Mail Protocol

`draft-meyer-map-01` | IETF Individual Submission | John Meyer

## What This Is

MAP is a proposed replacement for SMTP, the protocol that has carried email since 1982. SMTP's security model was built for a cooperative internet that no longer exists. Every mechanism added since (SPF, DKIM, DMARC, STARTTLS, MTA-STS, SMTP TLS Reporting) is a patch on a foundation that was never designed to authenticate the transport peer.

MAP makes mutual authentication a property of the transport itself rather than a layer added on top. A MAP session cannot be established without both endpoints proving control of static keys bound to their respective domains, where that binding is anchored in DNSSEC or a public append-only transparency log. There is no opportunistic mode and no anonymous submission path.

The cryptographic design draws on the Noise Protocol Framework and the operational lessons of WireGuard. Each cipher suite fixes a small, complete set of primitives; there is no open matrix of independently negotiated algorithms. Static keys are bound to domain identities and distributed out of band. Mutual authentication cannot be disabled or downgraded.

This is an early specification with no interoperable implementations, and parts of it are known to be incomplete or defective. Those parts are enumerated in the draft itself (Section 17) and summarized under Known Open Issues below. Read that before implementing anything.

## What MAP Is Not

This document specifies the MTA-to-MTA transfer protocol only. Submission by user agents (SMTP Submission, JMAP) and retrieval by user agents (IMAP, POP3, JMAP) are out of scope. Existing submission and retrieval protocols continue to function unchanged. Future specifications may define MAP profiles for those roles.

## Design Summary

A MAP session proceeds in five phases.

**Discovery.** The MAP client resolves SVCB or SRV records for the recipient domain to locate the service endpoint, then resolves MAPKEY records to obtain the static public key for that endpoint. All records are validated under the recipient's declared trust mode.

**Transport.** The MAP client opens a TCP connection to the discovered endpoint. TCP is mandatory-to-implement. UDP and QUIC bindings are reserved for future specifications.

**Handshake.** A Noise IK handshake runs over the TCP connection. The initiator's static public key is validated against the sender domain's MAPKEY records (this is what prevents domain spoofing). The trust anchor and the selected cipher suite are bound into the Noise handshake prologue, so a substituted key or a stripped suite list breaks the handshake itself.

**Framing.** Both endpoints exchange MAP control frames over the encrypted Noise channel. Envelopes are submitted, payloads are chunked and delivered, and per-recipient outcomes are returned.

**Termination or reuse.** Sessions may carry multiple envelope submissions, so a high-volume MTA pair amortizes one handshake across many messages. This is the only session-reuse mechanism that works in this revision; the resumption tickets the draft also defines do not (see Known Open Issues).

## Cipher Suites

Cryptographic algorithms are grouped into named suites. Each suite fixes a complete, non-negotiable primitive set. Suites are advertised out of band under the recipient's trust anchor and the selected suite is bound into the handshake transcript; they are never negotiated in band, because in-band negotiation is the historical source of downgrade attacks.

| | `MAP-SUITE-1` | `MAP-SUITE-FIPS` | `MAP-SUITE-PQ` |
|---|---|---|---|
| **Status** | Mandatory-to-implement | **Provisional** | **Provisional** |
| Key agreement | X25519 | ECDH P-384 | X25519 + ML-KEM-768 (hybrid) |
| AEAD cipher | ChaCha20-Poly1305 | AES-256-GCM | AES-256-GCM |
| Hash / KDF | BLAKE2s | SHA-384 | SHA-256 |
| Signatures | Ed25519 | ECDSA P-384 or Ed25519 | ML-DSA-65 |
| Proof-of-work | Argon2id | Tokens preferred | Argon2id |

**Only `MAP-SUITE-1` is specified completely.** It is stock Noise (`Noise_IK_25519_ChaChaPoly_BLAKE2s`). The other two are MAP-defined profiles, because the Noise framework defines key agreement only over Curve25519 and Curve448 — and that is also why neither is finished: stepping outside Noise's primitives means supplying construction details Noise otherwise provides. Draft Section 6.2.3 enumerates what each one is missing (for the FIPS profile, the P-384 public-key encoding that Noise's single length constant cannot express and the handling of a 48-octet hash length Noise does not define; for the PQ profile, where the ML-KEM encapsulation sits in the message flow and how the two shared secrets combine). Both are registered **Provisional** and must not be advertised in a MAP-STS `suites` field until a later revision completes them.

The intent stands: `MAP-SUITE-FIPS` uses only FIPS-approved primitives so a deployment can operate inside a FIPS 140-3 boundary, and `MAP-SUITE-PQ` performs both an X25519 exchange and an ML-KEM-768 encapsulation and mixes both secrets into the handshake, so a session stays secure as long as either primitive holds — which defends captured traffic against future quantum cryptanalysis. Neither is implementable from the current text.

A single handshake uses exactly one suite. Suite identifiers are the registered strings, verbatim and case-sensitive, everywhere they appear — including in DNS, where an abbreviated form would not reconcile with the copy bound into the handshake transcript. Optional end-to-end payload encryption (HPKE per RFC 9180, or MLS per RFC 9420) is independent of the transport suite and unchanged across suites.

## Trust Anchors

Key binding is pluggable. A domain declares its mechanism in its MAP-STS `trust` field:

| Mode | Binding | Status |
|---|---|---|
| `dnssec` | MAPKEY records validated under a DNSSEC-signed delegation. | The default, and the only one usable today |
| `transparency` | Bindings proven by inclusion and consistency proofs against a public append-only log. Removes the hard dependency on DNSSEC. | Provisional — see Known Open Issues |
| `bootstrap` | Records conveyed in a JWS document at the recipient domain's `/.well-known/map-bootstrap`, anchored to the Web PKI. | Specified |

Transparency mode is specified abstractly, in terms of the properties a log must provide, rather than against one log ecosystem. Key Transparency is the reference instantiation; Sigstore and Certificate Transparency are recognized alternatives. Like CT, it provides detection and accountability rather than prevention. It is not yet usable: the two endpoints have no way to agree on which log checkpoint to bind into the handshake.

Both non-DNSSEC modes are anchored on the **recipient domain**, never on the service endpoint, because in those modes the endpoint is learned from unsigned DNS and is therefore attacker-supplied. The bootstrap document is fetched from the recipient domain and its certificate must authenticate the recipient domain; a transparency inclusion proof must bind the recipient domain, the `keyid`, and the public key, and the log itself must come from the client's local configuration rather than from the record being validated. Anchoring either mode on the endpoint would let an attacker who substitutes it install keys of its own choosing while passing every other check.

## Key Design Properties

**Sender static keys.** Sending domains publish their authorized initiator keys as MAPKEY records with `usage=client`. Receivers verify the static key presented in the Noise handshake against the validated set. A spoofed sender domain cannot complete a handshake. Each domain's own MAP-STS governs how its keys are proven, so a `trust=dnssec` receiver can validate a `trust=transparency` sender without either party changing mode.

**Channel binding.** The trust anchor, the selected suite, and the recipient's full advertised suite list are bound into the Noise handshake prologue, which is mixed into the handshake hash before any keys are derived. A resolver-substitution attacker who swaps MAPKEY values, or an on-path attacker who strips or reorders the suite list, causes the two endpoints to compute different prologues, and the handshake fails at the Noise layer rather than being caught after the responder has committed state. There is no separate on-the-wire binding frame.

**Role-separated keys.** A key may not be shared across `server`, `client`, and `signing` usages, which prevents reflection attacks that replay a domain's own responder key back to it as an initiator.

**Reliable framing.** A CBOR-based framing layer with sequence numbers, credit-based flow control, and payload chunking runs on top of the Noise channel. Large messages transfer reliably without rebuilding TCP semantics.

**Signatures that survive forwarding.** The origin envelope signature excludes the mutable hop chain and the per-connection anti-abuse proof, so forwarding and deferred retries do not invalidate it. Hop chain integrity comes from per-hop signatures that each cover the hop's own fields, the envelope identity, and a digest of the preceding chain.

**Domain-separated signatures.** One `signing` key produces the envelope, hop, and DSN signatures, so each signed input is a CBOR array led by a context label unique to the object being signed, encoded deterministically and never by concatenation. A signature valid in one context cannot be presented in another, and the boundaries between the signed parts need no separate length-prefixing convention.

**Content-addressed identity.** `msg_id` addresses payload content and `envelope_id` addresses a specific envelope; deduplication and delivery results both key on the latter, so BCC fan-out to different recipient sets is not conflated. A payload is transferred at most once per session even when several envelopes reference it. Both identifiers are BLAKE3 regardless of the negotiated suite, keeping deduplication and gateway correlation interoperable across suites.

**Session resumption.** Specified but non-functional in this revision, and disabled: implementations should not offer or accept tickets. See Known Open Issues.

**Transition story.** Three policy modes (`enforce`, `testing`, `none`) let recipients dictate fallback behavior. MAP-to-SMTP gateways are specified explicitly with attribution preservation rules.

## Known Open Issues

These are documented in the draft rather than papered over — **draft Section 17** carries the full list, and the Introduction points a reader at it. Anyone reviewing or implementing should read that section first.

The short version:

- **Two of the three cipher suites are not implementable.** See the Cipher Suites section above and draft Section 6.2.3.
- **Sender-side trust binding is incomplete** (draft Section 14.5). The prologue binds the recipient's key material but not the receiver's lookup of the *sender's* MAPKEY set. A resolver-substitution adversary positioned against that lookup could present a sender key of its choosing — which is precisely the impersonation MAP exists to prevent. The lookup is validated but not yet bound into the transcript.
- **The sender-key lookup is an amplification vector** (draft Section 14.5). It happens before the sender is authenticated and is keyed on an attacker-chosen domain name, which under `trust=transparency` can drive one outbound proof fetch per named domain.
- **No From-header alignment rule yet.** The draft now requires the envelope's `sender_domain` to equal the authenticated session identity, but still does not constrain the payload `From:` header against either. A domain with valid keys can assert an unrelated `From:`. Targeted for `-02`.
- **Proof-of-work imposes cost symmetrically.** Verification costs the receiver the same Argon2id computation it costs the sender, and there is no difficulty target or search nonce, so nothing is actually searched for. The mechanism needs replacing rather than reparameterizing. Its cost now sets the throughput ceiling stated in draft Section 15.5, and receivers expecting volume should require tokens instead.
- **Session resumption does not work.** The ticket carries the PSK encrypted under a server-internal key, so the client cannot recover the PSK it must supply as the `psk2` input. Separately, `IKpsk2` costs the same round trips and key-agreement operations as plain `IK`, so even a corrected version would save little; amortizing one handshake across many envelopes is the saving that is actually available, and it needs no tickets. Disabled in this revision.
- **Prologue inputs cannot be reconciled across caches.** Every prologue element except the selected suite comes from published records an initiator may cache for as long as `max_age`, and nothing on the wire tells the responder which version was used, so changing a domain's suite list, DS RRset, or responder MAPKEY fails handshakes until caches drain. Draft Section 6.4 gives operators a transition procedure; a procedure is not a mechanism.
- **Transparency mode is provisional.** The checkpoint-agreement case of the problem above blocks it outright: both endpoints must hash the same signed log checkpoint, and checkpoints advance continuously. Transparency mode also proves only key bindings, not the MAP-STS policy that selects it, so stripping the record downgrades a sender to SMTP.
- **No test vectors.** The three constructions most likely to diverge between implementations are `msg_id` canonicalization, the prologue encoding, and the hop signature input.

### Fixed in this revision

Issues that earlier drafts of this README listed as open, or that review surfaced, and that are now closed: the suite identifier namespace collision between DNS and the handshake transcript; undefined signature inputs for hops and DSNs, and the absence of domain separation between the three signature types; `DELIVERY_RESULT` being keyed on `msg_id`, which became ambiguous once deduplication moved to `envelope_id`; the missing requirement that the envelope's `sender_domain` match the authenticated session; `Content-Type` and the other MIME framing headers sitting outside the origin signature; undefined address canonicalization; an Argon2id invocation that left the RFC 9106 salt, version, and tag length unstated; handshake-phase errors that had no wire representation and an error-code distinction no responder could make; a DNSSEC trust anchor with no selection rule for multi-record DS RRsets; unspecified MAPKEY query names; an undeclared `Ticket` structure and a `Pow` structure reused where its mandatory `digest` could not be populated; and a CBOR DSN with no MIME framing to travel as a payload.

## Files in This Repository

| File | Description |
|------|-------------|
| `draft-meyer-map-01.md` | Current draft, kramdown-rfc source. Canonical. |
| `draft-meyer-map-01.xml` | Current draft, xml2rfc v3. Generated from the `.md`. |
| `draft-meyer-map-01.txt` | Current draft, rendered Internet-Draft text. Generated from the `.md`. |
| `map-envelope.cddl` | CBOR Data Definition Language schema for envelopes, frames, and DSNs |
| `examples.zone` | DNS record examples (loads cleanly under `named-checkzone`) |
| `draft-meyer-map-00.md` | Previous revision, retained for history |
| `draft-meyer-map-00.xml` | Previous revision, xml2rfc v3 |
| `draft-meyer-map-00.txt` | Previous revision, rendered Internet-Draft text |
| `README.md` | This file |
| `LICENSE` | Apache 2.0 for supporting files; see file for draft text license terms |

For `-01`, the markdown is the single source of truth: the `.xml` and `.txt` are generated from it and are checked in for convenience, so that a reader can review the draft in Internet-Draft form without a toolchain. Regenerate both whenever the `.md` changes; do not edit them by hand. (In `-00` the `.xml` was hand-authored and the `.md` maintained alongside it. That dual-source arrangement is retired.)

`map-envelope.cddl` is the machine-readable schema and is a superset of the draft's Appendix B: it covers the frame layer, the control-frame payloads, and DSNs in addition to the envelope structures that Appendix B carries. Where both define a structure, the definitions match.

## Building the Draft

`kramdown-rfc` is a Ruby gem and `xml2rfc` is a Python package, so both toolchains are needed:

```
gem install kramdown-rfc2629
pip install xml2rfc

kramdown-rfc draft-meyer-map-01.md > draft-meyer-map-01.xml
xml2rfc --text draft-meyer-map-01.xml -o draft-meyer-map-01.txt
xml2rfc --html draft-meyer-map-01.xml -o draft-meyer-map-01.html
```

The generated `draft-meyer-map-01.txt` is the canonical IETF Internet-Draft format suitable for submission to the IETF Datatracker. Run [`idnits`](https://www.ietf.org/tools/idnits/) against it before submitting to check boilerplate and reference classification.

Reference entries resolve against the `xml2rfc` bibliography servers at build time, so the first build requires network access.

Alternatively, [IETF Author Tools](https://author-tools.ietf.org/) renders the markdown without a local toolchain:

```
curl -F file=@draft-meyer-map-01.md https://author-tools.ietf.org/api/render/xml
curl -F file=@draft-meyer-map-01.md https://author-tools.ietf.org/api/render/text
```

The format is `text`, not `txt`. The draft cites 36 references, and on a cold cache resolving them can exceed the service's 100-second edge timeout and return HTTP 524 with no error message; simply resubmit, as the references are cached from the failed attempt and the retry completes in seconds.

## IETF Status

Individual submission, not yet adopted by a working group. Target working group: IETF DISPATCH. Datatracker submission pending.

Discussion on the IETF DISPATCH mailing list is the appropriate channel for protocol-level review. Implementation feedback and editorial issues are welcome via GitHub Issues.

## Defensive Publication

This repository constitutes a public disclosure of the MAP protocol as described in `draft-meyer-map-01`. The author asserts no patent claims arising from this specification. The publication is intended to establish prior art and ensure the protocol remains freely implementable by anyone. Any attempt to patent the techniques described here is contrary to the author's intent and is undermined by this disclosure.

## License

The draft text (`draft-meyer-map-01.*`, `draft-meyer-map-00.*`) is subject to IETF Trust provisions per BCP 78 (`trust200902`).

Supporting files (`map-envelope.cddl`, `examples.zone`) are released under the Apache License 2.0, which includes an explicit patent grant. See `LICENSE`.

## Author

John Meyer (`jmeyer@sagosec.com`)
