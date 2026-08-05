---
title: "MAP: A Modern Asynchronous Mail Protocol"
abbrev: MAP
docname: draft-meyer-map-01
category: std
ipr: trust200902
submissiontype: IETF
area: ART
keyword:
  - email
  - mail
  - MTA
  - SMTP
  - Noise
  - DNSSEC
  - authentication
  - post-quantum
  - FIPS
  - transparency
  - MAP

author:
  - ins: J. Meyer
    name: John Meyer
    email: jmeyer@sagosec.com

date: 2026-08-05

normative:
  RFC2119:
  RFC8174:
  RFC2045:
  RFC2046:
  RFC2782:
  RFC3463:
  RFC4033:
  RFC4034:
  RFC4035:
  RFC4648:
  RFC5280:
  RFC5322:
  RFC5869:
  RFC5890:
  RFC5891:
  RFC6376:
  RFC6532:
  RFC7515:
  RFC7693:
  RFC8615:
  RFC8949:
  RFC9106:
  RFC9180:
  RFC9420:
  RFC9460:
  NOISE:
    target: https://noiseprotocol.org/noise.html
    title: The Noise Protocol Framework
    author:
      - ins: T. Perrin
    date: 2018-07-11
  BLAKE3:
    title: "BLAKE3: One Function, Fast Everywhere"
    target: https://github.com/BLAKE3-team/BLAKE3-specs/blob/master/blake3.pdf
    author:
      - ins: J. O'Connor
      - ins: J. Aumasson
      - ins: S. Neves
      - ins: Z. Wilcox-O'Hearn
    date: 2020
  FIPS180-4:
    title: "FIPS 180-4: Secure Hash Standard (SHS)"
    target: https://csrc.nist.gov/pubs/fips/180-4/upd1/final
    author:
      - org: National Institute of Standards and Technology
    date: 2015
  SP800-56A:
    title: "NIST SP 800-56A Rev. 3: Recommendation for Pair-Wise Key-Establishment Schemes Using Discrete Logarithm Cryptography"
    target: https://csrc.nist.gov/pubs/sp/800/56/a/r3/final
    author:
      - org: National Institute of Standards and Technology
    date: 2018
  SP800-38D:
    title: "NIST SP 800-38D: Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM) and GMAC"
    target: https://csrc.nist.gov/pubs/sp/800/38/d/final
    author:
      - org: National Institute of Standards and Technology
    date: 2007
  FIPS203:
    title: "FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard (ML-KEM)"
    target: https://csrc.nist.gov/pubs/fips/203/final
    author:
      - org: National Institute of Standards and Technology
    date: 2024
  FIPS204:
    title: "FIPS 204: Module-Lattice-Based Digital Signature Standard (ML-DSA)"
    target: https://csrc.nist.gov/pubs/fips/204/final
    author:
      - org: National Institute of Standards and Technology
    date: 2024
  FIPS186-5:
    title: "FIPS 186-5: Digital Signature Standard (DSS)"
    target: https://csrc.nist.gov/pubs/fips/186-5/final
    author:
      - org: National Institute of Standards and Technology
    date: 2023

informative:
  RFC5321:
  RFC6409:
  RFC6698:
  RFC7208:
  RFC7489:
  RFC7671:
  RFC8460:
  RFC8461:
  RFC9000:
  WIREGUARD:
    target: https://www.wireguard.com/papers/wireguard.pdf
    title: "WireGuard: Next Generation Kernel Network Tunnel"
    author:
      - ins: J. A. Donenfeld
    date: 2017
  RFC9162:
  I-D.ietf-keytrans-architecture:
  FIPS205:
    title: "FIPS 205: Stateless Hash-Based Digital Signature Standard (SLH-DSA)"
    target: https://csrc.nist.gov/pubs/fips/205/final
    author:
      - org: National Institute of Standards and Technology
    date: 2024
  SIGSTORE:
    title: "Sigstore: Software Supply Chain Transparency (Fulcio and Rekor)"
    target: https://www.sigstore.dev/
    date: 2023
  PQNOISE:
    title: "Post-Quantum Noise"
    target: https://eprint.iacr.org/2022/539
    date: 2022
  HYBRIDKEM:
    title: "Hybrid key exchange in TLS 1.3 (draft-ietf-tls-hybrid-design)"
    target: https://datatracker.ietf.org/doc/draft-ietf-tls-hybrid-design/
    date: 2024
---

--- abstract

This document specifies MAP, the Modern Asynchronous Mail Protocol, a federated store-and-forward message transfer protocol intended to coexist with, and over time replace, the Simple Mail Transfer Protocol (SMTP). MAP provides mandatory mutual authentication between Mail Transfer Agents (MTAs) and runs a Noise-based cryptographic handshake to establish confidential, integrity-protected, replay-resistant sessions. Authenticated service discovery and key binding are established either through the Domain Name System Security Extensions (DNSSEC) or, as an alternative that removes the hard dependency on DNSSEC, through a public append-only transparency log. Cryptographic algorithms are organized into named cipher suites, selected out of band and bound into the handshake transcript so that agility is provided without exposing the protocol to downgrade attacks; a classical suite is specified as mandatory to implement, and a FIPS-validated suite and a hybrid post-quantum suite are reserved but not yet completely specified. The design preserves email's federation and store-and-forward properties while integrating anti-abuse primitives, metadata minimization, and optional end-to-end content protection into the protocol itself rather than as bolt-on layers. This revision is an early specification with no interoperable implementations; known defects and unfinished mechanisms are enumerated within it.

--- middle

# Introduction

The Simple Mail Transfer Protocol (SMTP) {{RFC5321}} was designed for a cooperative internet. It assumes that any host claiming to send mail for a domain is acting in good faith. Decades of bolt-on mechanisms (SPF {{RFC7208}}, DKIM {{RFC6376}}, DMARC {{RFC7489}}, STARTTLS, MTA-STS {{RFC8461}}, SMTP TLS Reporting {{RFC8460}}) have improved this baseline, but each addresses a specific symptom of the same structural condition: SMTP has no mandatory cryptographic authentication of the transport peer.

MAP takes a different approach. Instead of layering authentication above an unauthenticated transport, MAP makes mutual authentication a property of the transport itself. A MAP session cannot be established without both endpoints proving control of static keys bound to their respective domains, where that binding is anchored in DNSSEC or a public transparency log (Section 4.5). There is no opportunistic mode, no downgrade path, and no anonymous submission. A receiver that completes a MAP handshake has a cryptographic guarantee about the identity of the sending domain.

MAP draws its cryptographic design from the Noise Protocol Framework {{NOISE}} and the operational lessons of WireGuard {{WIREGUARD}}: a small, fixed set of cryptographic primitives; static keys bound to identities and distributed out-of-band; mutual authentication that is impossible to disable; and a clear separation between the cryptographic core and the application framing built on top.

MAP preserves the properties of SMTP that make email durable infrastructure: federation across administrative boundaries, store-and-forward delivery with delayed retries, asynchronous delivery status notifications, and interoperability across heterogeneous implementations. It changes only what must change to make the transport itself trustworthy.

This revision preserves the fixed, minimal-primitive philosophy of the original design while introducing two capabilities operators asked for. First, cryptographic algorithms are grouped into a small set of named cipher suites (Section 6.2), so that a FIPS-validated or post-quantum deployment can be expressed without abandoning the anti-downgrade properties of the transport: suites are advertised out of band and the selected suite is bound into the handshake transcript, never negotiated in band. Second, the trust anchor for key binding is made pluggable (Section 4.5): a domain may prove its keys through DNSSEC, as before, or through a public append-only transparency log, removing the hard dependency on a DNSSEC-signed delegation.

This is an early revision of a protocol that has no interoperable implementations. Several mechanisms are known to be incomplete or defective, and two of the three cipher suites defined here are not yet specified in enough detail to implement. These are enumerated in Section 17 rather than left for a reader to discover, and anyone reviewing or implementing MAP should read that section first.

## Scope and Non-Goals

This document specifies the MTA-to-MTA transfer protocol. Submission by user agents (currently SMTP Submission {{RFC6409}}, JMAP, and similar) and retrieval by user agents (IMAP, POP3, JMAP) are out of scope for this document. Future specifications may define MAP profiles for those roles. Existing submission and retrieval protocols continue to function unchanged.

MAP is an inter-domain protocol. Intra-domain mail handling (queue management, local delivery, content filtering) is implementation-defined and out of scope.

# Conventions and Terminology

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 {{RFC2119}} {{RFC8174}} when, and only when, they appear in all capitals.

**MAP-SRV (MAP Server)**: An MTA accepting inbound MAP sessions for one or more domains.

**MAP-CLT (MAP Client)**: An MTA initiating outbound MAP sessions on behalf of a sender domain.

**Sender Domain**: The domain on whose behalf a MAP-CLT initiates a session. Identified in CLIENT_HELLO and in envelope attribution.

**Recipient Domain**: The domain serviced by a MAP-SRV.

**MAP Envelope**: A CBOR-encoded structure carrying per-message routing, attribution, anti-abuse proofs, policy hints, hop chain, and signature.

**MAP Payload**: A MIME entity {{RFC2045}} {{RFC2046}} whose headers follow the Internet Message Format {{RFC5322}}, optionally end-to-end protected, referenced by a `msg_id`.

**MAPKEY**: A DNS record binding a static public key to a domain endpoint, identified by a key identifier and a usage scope.

**MAP-STS**: A DNS-published policy record describing service requirements, anti-abuse parameters, and enforcement mode for a recipient domain.

**msg_id**: A content-addressed identifier computed as `BLAKE3(canonical-payload)` {{BLAKE3}}. See Section 9.2.

**envelope_id**: A content-addressed identifier for a specific envelope, computed as `BLAKE3` {{BLAKE3}} over the signature-covered envelope bytes. Used for delivery deduplication. See Section 10.4.

**MDE (MAP Deterministic Encoding)**: the core deterministic encoding requirements of {{RFC8949}}, Section 4.2.1, together with the requirement that no CBOR map contain a duplicate key. MAP uses no floating-point values, so the further considerations of {{RFC8949}}, Section 4.2.2, do not arise. Every MAP structure that is hashed, signed, or compared for equality is encoded under MDE.

A MAP-CLT or MAP-SRV MUST reject any received CBOR that is not encoded under MDE, and MUST do so before computing any hash over it, verifying any signature over it, or acting on any field in it. This includes rejecting non-preferred integer and length encodings, out-of-order map keys, indefinite-length items, and maps containing a duplicate key. Without this rule, `msg_id` (Section 9.2), `envelope_id` (Section 10.4), and every signature (Section 9.7) would be defined over one octet string while a receiver might verify over another, and an attacker could present two wire encodings of a single envelope that produce two distinct `envelope_id` values, defeating the deduplication that Sections 10.4 and 14.7 rely on for replay protection.

This abbreviation is deliberately not "CDE", which is the established name of the CBOR Common Deterministic Encoding profile (draft-ietf-cbor-cde), a separate and at the time of writing unfinished document. A future revision SHOULD replace MDE with a normative reference to that profile once it is published, since the two are intended to coincide.

# Protocol Overview

A MAP session proceeds in five phases.

1. **Discovery.** The MAP-CLT resolves SVCB or SRV records for the recipient domain to locate a MAP service endpoint, and resolves MAPKEY records to obtain the static public key for that endpoint. All records are validated under the recipient's trust mode (DNSSEC or a public transparency log; see Section 4.5).

2. **Transport.** The MAP-CLT opens a TCP connection to the discovered endpoint on the port named by the service binding.

3. **Handshake.** A Noise IK handshake is performed over the TCP connection. The MAP-CLT's static public key is delivered to the MAP-SRV during the handshake. The MAP-SRV validates this key against MAPKEY records published by the sender domain. The Noise handshake prologue binds the selected cipher suite and the trust-anchored MAPKEY material, so a substituted key or a stripped suite causes the handshake itself to fail (Section 6.4).

4. **Framing.** Both endpoints exchange MAP control frames over the encrypted Noise channel. The MAP-CLT submits one or more MAP Envelopes. For each envelope, the MAP-SRV either accepts, defers, or rejects per recipient, returning DELIVERY_RESULT frames.

5. **Termination or Reuse.** The session may carry multiple envelope submissions. Either endpoint may issue CLOSE. Servers MAY issue session resumption tickets so subsequent deliveries from the same MAP-CLT skip the full handshake.

# Discovery and DNS Records

## Service Binding

A recipient domain publishes one or more service binding records to advertise MAP availability. SVCB {{RFC9460}} is preferred; SRV {{RFC2782}} is supported for legacy resolvers.

```
_map.example.com. 3600 IN SVCB 1 map1.example.com. (
    port=7654
    mapver="1"
    keyid="2025-10" )
```

The `mapver` and `keyid` SvcParamKeys are requested from IANA by this document (Section 16.2) and the form above is their presentation form once allocated. Until allocation, an implementation MUST use the generic `keyNNNNN` presentation form of {{RFC9460}}, Section 2.1, with keys drawn from the private-use range 65280-65534, since an authoritative server cannot load an unallocated key by name. Appendix C shows this form.

If SVCB is unavailable:

```
_map._tcp.example.com. 3600 IN SRV 1 1 7654 map1.example.com.
```

When the recipient domain's trust mode is `trust=dnssec` with `dnssec=strict` (Section 4.4), the MAP-CLT MUST validate the SVCB or SRV response under DNSSEC, and MUST treat an unsigned or bogus response as a discovery failure. Under `trust=transparency` and `trust=bootstrap` there is by construction no signed delegation to validate against: the MAP-CLT obtains the service binding from the log or the bootstrap document respectively, or from unsigned DNS, and relies on the key binding rather than the service binding for authentication. An attacker who substitutes the endpoint in either mode causes the handshake to fail rather than succeed, so endpoint substitution is a denial of service in those modes and not an impersonation vector. What makes that true is that the key binding is scoped to the recipient domain and cannot be re-established at a name of the attacker's choosing: in `trust=transparency` the inclusion proof must name the recipient domain (Section 4.5), and in `trust=bootstrap` the bootstrap document is fetched from and certified for the recipient domain (Section 4.4). It is not `mapkey_digest` that provides this. Noise IK already fails when the responder does not hold the static key the initiator resolved, so the prologue's MAPKEY digest is largely redundant with the handshake pattern itself; the prologue elements that carry independent weight are the advertised suite list, the trust mode, and the trust anchor (Section 14.2).

The `mapver` SvcParamKey identifies the MAP protocol version; `keyid`, when present, identifies the MAPKEY record version expected at the target. Both are registered in Section 16. MAP does not use the TLS `alpn` SvcParamKey; it runs Noise directly over TCP.

## MAPKEY Records

MAPKEY binds a static public key to a domain for use in Noise IK handshakes. Until a dedicated RRTYPE is allocated by IANA, MAPKEY is published as a TXT record on a labeled name:

```
_mapkey.map1.example.com. 300 IN TXT "v=1; pk=BASE64URL...; alg=x25519; keyid=2025-10; usage=server"
```

After RRTYPE allocation, MAPKEY records will be published as:

```
_mapkey.map1.example.com. 300 IN MAPKEY
    v=1 pk=... alg=x25519 keyid=2025-10 usage=server
```

The name at which a MAPKEY record is published depends on its usage scope, because a `server` key belongs to a particular service endpoint while `client` and `signing` keys belong to the domain as a whole. A MAP-CLT or MAP-SRV MUST construct the query name as follows:

- `usage=server`: `_mapkey.` prefixed to the endpoint hostname obtained from the SVCB `TargetName` or SRV target for the recipient domain (for example, `_mapkey.map1.example.com`). A domain advertising several endpoints publishes a `server` MAPKEY at each.
- `usage=client` and `usage=signing`: `_mapkey.` prefixed to the domain itself (for example, `_mapkey.example.com`), not to any endpoint hostname. These keys identify the domain rather than a host, and a receiver resolving a sender domain's keys (Section 6.3) has no endpoint hostname to work from.

A single name MAY carry MAPKEY records of more than one usage, as `_mapkey.example.com` does for `client` and `signing` keys in Appendix C; a resolver retrieves the whole RRset and selects by the `usage` and `keyid` fields. A record whose `usage` does not match the scope expected at the name it was found under MUST be ignored.

### MAPKEY Fields

| Field | Description |
|-------|-------------|
| `v` | Version. MUST be `1` for this specification. |
| `pk` | Static public key, base64url-encoded without padding per {{RFC4648}}, Section 5. The octet string it encodes is the public-key encoding fixed by the key's `alg` (Section 6.2). |
| `alg` | Key algorithm for this key. For `MAP-SUITE-1`, `x25519` (Noise transport) or `ed25519` (signatures). Other suites define their own algorithms; see Section 6.2. |
| `keyid` | Opaque identifier, unique per `(domain, usage)` pair, used to reference the key in transcripts and signatures. |
| `usage` | One of `server`, `client`, or `signing`. See Section 4.2.2. |
| `suite` | Optional. MAP cipher suite(s) this key is valid for (Section 6.2). Absent implies `MAP-SUITE-1`. |
| `log` | Optional. Identifies the transparency log and position binding this key, when `trust=transparency` (Section 4.5). |

### MAPKEY Usage Scopes

A domain publishes distinct MAPKEY records for distinct uses. A key MUST NOT be shared across usages or across Noise roles; role separation prevents reflection attacks in which a domain's own responder key is replayed to it as an initiator.

- `server`: key-agreement static keys used by a MAP-SRV in the responder role. The algorithm is the key-agreement algorithm of the key's suite (X25519 for `MAP-SUITE-1`, P-384 ECDH for `MAP-SUITE-FIPS`, the hybrid X25519 + ML-KEM-768 construction for `MAP-SUITE-PQ`).
- `client`: key-agreement static keys used by a MAP-CLT in the initiator role. **A recipient domain MUST validate the MAP-CLT's initiator static key against the sender domain's `client` MAPKEY records.**
- `signing`: signature keys used for MAP Envelope and DSN signatures. The algorithm is the signature algorithm of the key's suite (Ed25519 for `MAP-SUITE-1`, ECDSA P-384 or Ed25519 for `MAP-SUITE-FIPS`, ML-DSA-65 for `MAP-SUITE-PQ`).

A domain MUST publish at least one `signing` key and at least one `server` key to participate in MAP. A domain that sends mail MUST also publish at least one `client` key. Multiple keys per usage are permitted to support rotation and load balancing.

### TXT Encoding and Parsing

While MAPKEY and MAP-STS are carried in TXT records, their RDATA is a sequence of one or more character-strings, each limited to 255 octets, and the split between them is chosen by the publisher rather than fixed by the record's content. A MAP-CLT MUST therefore concatenate all character-strings of a TXT RRSIG-validated record, in wire order, with no separator inserted, and parse the resulting octet string as the field list. Publishers SHOULD emit each MAPKEY and MAP-STS value as a single character-string where it fits within 255 octets, so that the presentation form matches the parsed form.

Field lists are semicolon-separated `name=value` pairs. Whitespace surrounding a separator or a value MUST be ignored on parsing, so a value split across presentation-format lines parses identically to one written on a single line. Unrecognized field names MUST be ignored, which is what permits future fields to be added without breaking deployed parsers. A field name MUST NOT appear more than once in a single record; a record containing a duplicate name MUST be treated as malformed rather than resolved to either value.

Because this canonicalization is publisher-dependent, it is deliberately not the basis for the prologue binding of Section 6.4: `mapkey_digest` is computed over the parsed field values, not the record's RDATA.

### Relationship to DANE

MAPKEY resembles DANE {{RFC6698}} {{RFC7671}} in that both bind key material to a domain name under DNSSEC, and a reader familiar with TLSA will reasonably ask why MAP does not simply reuse it. The reason is that TLSA binds a name to an X.509 certificate or its public key for use in a TLS handshake, and MAP does not run TLS: it runs Noise directly over TCP with raw static public keys and no certificate layer at all. Expressing a raw X25519 static key as a TLSA record would mean either carrying a certificate MAP never validates as a certificate, or defining a new TLSA selector whose semantics apply only to MAP, which is a new record type in all but name.

MAPKEY also carries the role separation that Section 4.2.2 requires, distinguishing `server`, `client`, and `signing` keys for the same domain, along with the `suite` and `log` parameters that Sections 6.2 and 4.5 depend on. TLSA has no field in which to express any of these. Where DANE's usage codes describe how to chain to a certificate, MAPKEY's `usage` describes which protocol role a key may be used in, which is a different axis. Deployments already operating DANE for SMTP gain useful experience for MAP, since the operational work of DNSSEC signing and key rollover is shared, but the records themselves are not interchangeable.

## MAP-STS Policy

A recipient domain publishes a MAP-STS record to declare enforcement mode and anti-abuse parameters:

```
_map-sts.example.com. 300 IN TXT "v=MAP-STS; mode=enforce; endpoint=map1.example.com; trust=dnssec; dnssec=strict; suites=MAP-SUITE-1; pow=argon2id:mem=65536:iters=3:lanes=4; token=optional; max_age=604800; smtp_fallback=no"
```

The value above is shown as a single TXT character-string, which is the RECOMMENDED form (Section 4.2.3). It is 189 octets and so fits within the 255-octet character-string limit; a longer policy split across multiple character-strings is concatenated before parsing. `suites` lists only `MAP-SUITE-1` because it is the only suite this revision specifies completely (Section 6.2); a domain supporting several suites lists them comma-separated, strongest first.

The `pow` value has an internal structure the general field grammar of Section 4.2.3 does not describe, since that grammar treats everything after the `=` as an opaque value. It is a colon-separated list whose first element is a proof-of-work algorithm identifier and whose remaining elements are `name=value` pairs drawn from the parameter names of Section 11.1. An unrecognized parameter name within the `pow` value MUST be ignored, as at the outer level. The value is advisory: it lets a sender provision for the cost before it connects, but the parameters a MAP-SRV actually verifies against are those it issues in the `pow_params` field of SERVER_POLICY (Section 8.2), and a MAP-SRV MUST NOT accept a digest computed under the published parameters where those differ from the ones it issued. A MAP-CLT MUST NOT treat a discrepancy between the two as an error.

A MAP-CLT MUST handle a multi-record response as follows. Of the TXT records returned at `_map-sts.<domain>`, those whose value does not begin with `v=MAP-STS` are discarded. If the number of remaining records is not exactly one, the MAP-CLT MUST proceed as though no MAP-STS record were published, applying the defaults of Section 4.4. This mirrors MTA-STS {{RFC8461}} and fails toward the published default rather than toward an operator's typo, at the cost that a domain which accidentally publishes two policies is treated as publishing none.

| Field | Description |
|-------|-------------|
| `v` | Version. MUST be `MAP-STS`. |
| `mode` | One of `enforce`, `testing`, `none`. See Section 12.2. |
| `endpoint` | Authoritative MAP-SRV hostname. |
| `pow` | Advisory proof-of-work parameters. Colon-separated: an algorithm identifier followed by zero or more `name=value` pairs, as in `argon2id:mem=65536:iters=3:lanes=4`. See Section 11.1. |
| `token` | Token requirement: `none`, `optional`, `required`. |
| `max_age` | Policy cache lifetime in seconds. |
| `trust` | Key-binding trust mechanism: `dnssec`, `transparency`, or `bootstrap`. See Section 4.5. |
| `dnssec` | DNSSEC validation strictness when `trust=dnssec`: `strict`, `none`. See Section 4.4. |
| `suites` | Comma-separated list of supported MAP cipher suite identifiers, strongest first. Each element MUST be a suite identifier exactly as registered in the MAP Cipher Suites registry (Section 16.7), for example `MAP-SUITE-1`; abbreviated or lowercased forms MUST NOT be used and an element that is not an exact match for a registered identifier MUST be ignored. See Sections 6.2 and 6.2.1. |
| `smtp_fallback` | One of `yes`, `no`. Whether senders MAY fall back to SMTP for this domain. See Section 12. `mode=enforce` implies `smtp_fallback=no`; if both appear and conflict, `mode` takes precedence. |

## DNSSEC Requirements and Bootstrap

When `trust=dnssec`, MAP relies on DNSSEC {{RFC4033}} {{RFC4034}} {{RFC4035}} for authenticated discovery and key binding. The `dnssec` field selects strictness:

- `dnssec=strict`: All MAP records for this domain MUST be DNSSEC-signed. A MAP-CLT that cannot obtain a DNSSEC-validated response MUST NOT establish a session. Implementations MUST treat responses in the Bogus or Insecure states of {{RFC4033}}, Section 5, as failure.

- `dnssec=none`: Discouraged. Only permitted when the recipient explicitly opts out and the MAP-CLT accepts the resulting weaker authentication guarantees. NOT RECOMMENDED for production use.

The two alternatives to `trust=dnssec` are `trust=transparency` (Section 4.5) and `trust=bootstrap`. In `trust=bootstrap`, the recipient domain is not DNSSEC-signed at the zone level but exposes a signed bootstrap channel over HTTPS at the well-known URI {{RFC8615}} `https://<recipient-domain>/.well-known/map-bootstrap`. The bootstrap document is a JSON Web Signature (JWS) {{RFC7515}} signed by a key whose certificate chain anchors to the Web PKI. MAP-STS, MAPKEY, and SVCB equivalents are conveyed in the JWS payload.

The document MUST be fetched from the recipient domain itself and the certificate MUST authenticate the recipient domain. It MUST NOT be fetched from, or anchored to, the service endpoint. In `trust=bootstrap` the endpoint is learned from unsigned DNS, so an attacker who substitutes it can serve a bootstrap document from a host for which it legitimately holds a Web PKI certificate; anchoring on the endpoint would let that document install MAPKEYs of the attacker's choosing, and every check below would pass. Anchoring on the recipient domain, whose name is not attacker-supplied, is what makes the mode safe. Accordingly, the MAP-CLT MUST:

- Verify the certificate chain by the path validation procedure of {{RFC5280}}, Section 6, and verify that the **recipient domain** is authenticated by the end-entity certificate.
- Verify the JWS signature, and verify that the signing key is the key certified by that end-entity certificate.
- Verify that the JWS payload names the recipient domain as its subject, and reject any MAPKEY, MAP-STS, or service binding in the payload that is scoped to a different domain.
- Verify the freshness of the document.

All four checks MUST succeed before any record the document contains is used. The JWS `alg` header parameter MUST be a digital signature algorithm; a MAP-CLT MUST reject a bootstrap document whose `alg` is `none` or a MAC algorithm, and MUST determine the expected algorithm from the certified key rather than from the `alg` value. A service endpoint learned from the bootstrap document is thereafter trusted to the extent the document is; an endpoint learned from unsigned DNS is not, and the key binding rather than the service binding remains what authenticates the session (Section 4.1).

A MAP-CLT MUST treat the absence of MAP-STS as `trust=dnssec; dnssec=strict; smtp_fallback=yes`.

## Transparency-Log Trust Mode

DNSSEC is not universally deployed. To remove the hard dependency on a DNSSEC-signed delegation, a domain MAY anchor its key bindings in a public, append-only transparency log instead of, or in addition to, DNSSEC. This is selected by publishing `trust=transparency` in MAP-STS.

The mode is defined abstractly in terms of the properties a log MUST provide, so that MAP is not bound to any single log ecosystem:

- **Append-only and publicly auditable.** The log is a verifiable, tamper-evident, append-only structure (for example, a Merkle tree). Its contents are public and any party may audit them.
- **Inclusion proofs.** Given a key binding, the log produces a cryptographic proof that the binding is present at a stated log position.
- **Consistency proofs.** Given two signed states of the log, the log produces a proof that the later state is a strict, append-only extension of the earlier one, so a log operator cannot rewrite history undetectably.
- **Signed state.** The log periodically publishes a signed checkpoint (a signed tree head) over its current root, using a well-known, independently verifiable key.
- **Monitorability.** Independent monitors observe the log for a domain and can detect an unexpected binding (equivocation or a split view), providing the accountability that replaces DNSSEC's chain of trust.

A domain operating in transparency mode publishes, for each MAPKEY, the log identity and the position at which the binding is recorded (in MAP-STS or in the MAPKEY `log` parameter). A MAP-CLT MUST:

1. Retrieve the MAPKEY for the target endpoint (from DNS as usual, or from the log).
2. Determine which log to verify against from its own local configuration, and verify that the log named by the `log` parameter is one it is configured to accept for this recipient domain.
3. Obtain a current signed checkpoint for that log and verify its signature against the log's configured public key.
4. Verify an inclusion proof at the stated position, and verify that the binding the proof covers names the **recipient domain**, the `keyid`, and the public key that the MAP-CLT intends to use.
5. Verify a consistency proof between the previously cached checkpoint, if any, and the current checkpoint.

If any step fails, the MAP-CLT MUST NOT establish a session and MUST treat the failure per the recipient's `mode`, using error `TRANSPARENCY_PROOF_FAILURE` where a code is reported.

Steps 2 and 4 are what make the mode meaningful, and neither may be relaxed. In transparency mode the `log` parameter and the log position are learned from unsigned DNS, so both are attacker-supplied. A MAP-CLT that took the log identity from the record it is validating would be trusting an attacker's choice of log, and a MAP-CLT that verified only that a binding is present in a log — rather than that the binding is *for the recipient domain* — would accept a proof for an entry the attacker had legitimately recorded under a name it controls. The set of acceptable logs is therefore a matter of local policy, established out of band in the same way a Web PKI trust store is, and never taken from the record under validation. The `log` parameter selects among logs the MAP-CLT already accepts; it does not introduce one.

Two instantiations are recognized. The primary reference instantiation is a Key Transparency log {{I-D.ietf-keytrans-architecture}}, which maps a domain identity to its current public keys with the inclusion and consistency proofs above. A deployed alternative is a software-supply-chain transparency service such as Sigstore {{SIGSTORE}}, in which short-lived signing credentials are issued to a domain identity and their issuance is recorded in a public append-only log; a MAP-CLT verifies inclusion of the binding in that log. Certificate Transparency {{RFC9162}} is a further example of the same underlying log structure. The choice of instantiation is a deployment matter; the abstract properties above are what MAP requires.

The transparency-log checkpoint serves as the trust-anchor digest in the Noise prologue binding of Section 6.4.

# Transport

## TCP as Mandatory-to-Implement

The mandatory-to-implement transport for MAP is TCP. TCP provides reliable, ordered byte-stream delivery, traverses firewall and NAT configurations universally, and is the natural fit for bulk message transfer. MAP-CLT and MAP-SRV implementations MUST support TCP as the transport.

The default TCP port for MAP is TBD (to be assigned by IANA; see Section 16). For development, port 7654 is suggested.

## Future Transports

QUIC {{RFC9000}} and UDP-based transports are out of scope for this version. A future specification MAY define MAP over QUIC for environments where 0-RTT resumption and connection migration provide operational benefits. Such bindings would reuse the Noise IK handshake and MAP framing layer unchanged; only the underlying transport differs.

## Noise Channel over TCP

After TCP connection establishment, the MAP-CLT sends a short cleartext handshake preamble and then initiates the Noise handshake (Section 6) directly over the TCP byte stream. The handshake messages are length-prefixed using two-octet network-order length fields. Once the handshake completes, all subsequent traffic is framed Noise transport messages (Section 7).

Transport messages carry the same two-octet network-order length prefix as the preamble and the handshake messages, so the byte stream is uniformly length-delimited from the first octet to the last. The prefix gives the length of the Noise transport message that follows, ciphertext and authentication tag included.

Exactly one MAP frame (Section 7.1) occupies exactly one Noise transport message. A frame is never split across transport messages and two frames are never combined into one, so a receiver that has read one transport message and decrypted it holds exactly one complete frame. {{NOISE}}, Section 3, limits a Noise message to 65535 octets in total, and a transport message spends 16 of those on the AEAD authentication tag, so the MDE encoding of a frame MUST NOT exceed 65519 octets. This is the constraint from which the envelope size ceiling of Section 7.3 is derived.

The preamble carries the same two-octet network-order length prefix as the handshake messages that follow it, so the byte stream is uniformly length-delimited from the first octet. A responder MUST reject a preamble whose length prefix exceeds 512 octets, and MUST do so without buffering the announced length, bounding pre-handshake memory to a fixed amount per connection.

The preamble lets the responder select the correct suite, prologue, and static key without trial-decrypting message 1 against every candidate. It is a CBOR array encoded under MDE:

```
preamble = [
  "MAP/1",             ; version
  selected_suite_id,   ; e.g. "MAP-SUITE-1"
  responder_keyid      ; keyid of the responder MAPKEY the initiator used
]
```

The preamble carries no security weight of its own: every value in it is also bound into the Noise prologue (Section 6.4), so tampering with the preamble makes the two endpoints' prologues diverge and the first Noise message fails its AEAD tag. A responder MUST treat the preamble only as a routing hint for selecting the tuple (Noise protocol, prologue, responder static key), MUST NOT derive any authorization from it, and MUST abort with `SUITE_UNSUPPORTED` before allocating handshake state if it does not recognize the version or suite. This also lets a responder discard a malformed or unsupported message 1 before performing any key-agreement operation.

## Reporting Handshake-Phase Failures

MAP has no cleartext error frame. Every frame defined in Section 8, CLOSE included, is a Noise transport message and is therefore available only after the handshake has completed and transport keys exist. A failure that occurs before that point — an unrecognized preamble, an unsupported suite, a prologue mismatch, a rejected resumption ticket, or any other handshake abort — is signalled by closing the TCP connection without sending a frame. The error codes named for these conditions in Section 16.6 identify them for local logging, metrics, and operator diagnosis; they are not transmitted to the peer.

This is a deliberate limitation rather than an omission. Reporting a handshake failure in cleartext would create an unauthenticated channel on which an off-path attacker could inject spurious diagnostics, and the initiator's recovery action is the same regardless of the reason: retry with a full handshake if resumption was attempted, otherwise treat the recipient as undeliverable for this attempt and apply the retry schedule of Section 10.3. An initiator MUST NOT infer from a bare TCP close which condition occurred, and in particular MUST NOT downgrade its suite selection or trust-mode requirements in response to one; doing so would reintroduce exactly the negotiation-by-failure behaviour that Section 6.2.1 exists to prevent.

A responder MUST NOT vary its externally observable behaviour on a handshake failure in a way that distinguishes the failure reasons from one another, since the reasons include whether a given static key is known to it.

MAP sessions are capped at one hour (Section 11.3), far below Noise's per-key message limit, so nonce exhaustion does not arise in normal operation; an implementation that would nonetheless approach 2^64 transport messages on a session MUST terminate it and perform a fresh handshake rather than reuse a nonce.

# Cryptographic Handshake

## Handshake Pattern

MAP uses the Noise IK handshake pattern as defined in the Noise Protocol Framework {{NOISE}}. In IK, the initiator (MAP-CLT) knows the responder's (MAP-SRV's) static public key in advance, obtained from validated MAPKEY records (Section 4). The initiator's static public key is transmitted to the responder during the handshake.

The concrete Noise protocol identifier is determined by the selected MAP cipher suite (Section 6.2). For the mandatory-to-implement classical suite `MAP-SUITE-1`, the identifier is:

```
Noise_IK_25519_ChaChaPoly_BLAKE2s
```

Implementations MUST support `MAP-SUITE-1`. `MAP-SUITE-FIPS` and `MAP-SUITE-PQ` are MAP-defined profiles rather than stock Noise protocols, because Noise's standard key-agreement functions are only Curve25519 and Curve448: `MAP-SUITE-FIPS` instantiates the Noise IK construction with P-384 ECDH, and `MAP-SUITE-PQ` adds a key-encapsulation step (Section 6.2.2). A single handshake uses exactly one suite; suites are never mixed within a handshake, and the suite is selected out of band rather than negotiated in band (Section 6.2.1).

## MAP Cipher Suites

Cryptographic algorithms are organized into named cipher suites. Each suite fixes a complete, non-negotiable set of primitives, following the WireGuard philosophy of a small number of coherent, well-understood combinations rather than an open matrix of independently negotiated algorithms. Three suites are defined by this document. Optional payload encryption (HPKE {{RFC9180}} or MLS {{RFC9420}}) is independent of the transport suite and is unchanged across suites.

Suite identifiers are the exact strings registered in Section 16.7. They are case-sensitive and are compared as octet strings, wherever they appear: in the MAP-STS `suites` field, in the MAPKEY `suite` parameter, in the cleartext preamble of Section 5.3, and in the Noise prologue of Section 6.4. There is no abbreviated form. This matters because `selected_suite_id` and `advertised_suites` are prologue inputs and the two endpoints must produce byte-identical encodings of them or the handshake fails.

Only `MAP-SUITE-1` is fully specified by this revision. `MAP-SUITE-FIPS` and `MAP-SUITE-PQ` state their primitive choices and their rationale, but both omit construction details that an implementer needs and neither is interoperably implementable from this document; see Sections 6.2.3 and 17. They are registered with Provisional status (Section 16.7) and MUST NOT be advertised in a MAP-STS `suites` field until a subsequent revision completes them.

**MAP-SUITE-1 (classical, mandatory-to-implement):**

| Role | Algorithm |
|------|-----------|
| Noise pattern | `Noise_IK_25519_ChaChaPoly_BLAKE2s` |
| Key agreement | X25519 |
| AEAD cipher | ChaCha20-Poly1305 |
| Hash / KDF | BLAKE2s {{RFC7693}} / HKDF per the Noise framework |
| Envelope, DSN, and hop signatures | Ed25519 |
| Proof-of-work | Argon2id {{RFC9106}} |

**MAP-SUITE-FIPS (FIPS-validated profile):**

| Role | Algorithm |
|------|-----------|
| MAP profile identifier | `MAP_FIPS1_IK_P384_AESGCM_SHA384` |
| Key agreement | ECDH on NIST P-384 (ECC CDH per {{SP800-56A}}) |
| AEAD cipher | AES-256-GCM {{SP800-38D}} |
| Hash / KDF | SHA-384 {{FIPS180-4}} / HKDF-SHA-384 {{RFC5869}} |
| Envelope, DSN, and hop signatures | ECDSA P-384, or Ed25519 per {{FIPS186-5}} |
| Proof-of-work | See note below |

`MAP-SUITE-FIPS` is a MAP-defined profile: it applies the Noise IK construction with the key-agreement function instantiated as P-384 ECDH, the AEAD as AES-256-GCM, and the hash as SHA-384. It is a MAP-defined profile rather than a stock Noise protocol because the Noise framework defines only Curve25519 and Curve448 key agreement, and Montgomery-curve ECDH (X25519) is not an approved key-establishment scheme under {{SP800-56A}}. Every cryptographic primitive is FIPS-approved for use in approved mode: P-384 ECDH ({{SP800-56A}}), AES-256-GCM ({{SP800-38D}}), SHA-384 ({{FIPS180-4}}), and ECDSA P-384 or Ed25519 signatures ({{FIPS186-5}}), so a deployment can operate inside a FIPS 140-3 cryptographic boundary. Two functions sit outside that boundary by design and are not relied on for approved-mode security: the Argon2id {{RFC9106}} anti-abuse proof-of-work (which a FIPS deployment MAY omit in favor of receiver-issued tokens, Section 11.2) and the BLAKE3 {{BLAKE3}} `msg_id`, which is a content identifier rather than a security mechanism (Section 9.2).

**MAP-SUITE-PQ (hybrid post-quantum profile):**

| Role | Algorithm |
|------|-----------|
| MAP profile identifier | `MAP_PQ1_IK_25519+MLKEM768_AESGCM_SHA256` |
| Key agreement | Hybrid X25519 + ML-KEM-768 {{FIPS203}} |
| AEAD cipher | AES-256-GCM |
| Hash / KDF | SHA-256 / HKDF-SHA-256 |
| Envelope, DSN, and hop signatures | ML-DSA-65 {{FIPS204}}, optionally hybridized with Ed25519 |
| Proof-of-work | Argon2id |

The construction of the post-quantum handshake is described in Section 6.2.2. SLH-DSA {{FIPS205}} MAY be used in place of ML-DSA where a hash-based signature is preferred, at a significant size cost.

### Suite Selection and Downgrade Resistance

MAP does not negotiate cipher suites inside the handshake. Instead, a recipient domain advertises the suites it supports, strongest first, in its MAP-STS `suites` field and per key in the MAPKEY `suite` parameter (Section 4). Because that advertisement is delivered under the recipient's trust anchor (DNSSEC-validated, transparency-log-proven, or bootstrap-signed), an attacker cannot forge or reorder it. A MAP-CLT MUST select the strongest suite that it supports and that appears in the recipient's advertised list, and initiate the handshake for that suite directly.

Downgrade resistance does not depend on a MAP-SRV guessing the initiator's capabilities. It comes from binding the recipient's advertised suite list and the selected suite identifier into the Noise handshake prologue (Section 6.4): if an on-path attacker strips or reorders the advertised suites, the two endpoints compute different prologues and the handshake fails at the Noise layer. The mandatory-to-implement suite `MAP-SUITE-1` is always an acceptable selection; a MAP-SRV MUST NOT reject a session merely because the initiator chose a weaker mutually-supported suite than the server's most preferred. A MAP-SRV that receives a handshake for a suite it does not support MUST abort as described in Section 5.4, recording `SUITE_UNSUPPORTED` locally.

A prologue mismatch is not distinguishable by cause. It surfaces to the responder as an AEAD authentication failure on the first Noise message, from which the responder cannot tell whether the divergence lay in the selected suite, the advertised list, the trust anchor, or the responder MAPKEY. An implementation MAY record `DOWNGRADE_DETECTED` in preference to `BINDING_FAILURE` when independent evidence points at a suite-related cause, but the two are not reliably separable and no normative requirement depends on telling them apart.

### Post-Quantum Handshake Construction

The Noise IK pattern is defined over a Diffie-Hellman key agreement, whereas ML-KEM is a key-encapsulation mechanism and is not a drop-in replacement for a DH operation. `MAP-SUITE-PQ` therefore uses a hybrid, KEM-augmented handshake rather than substituting ML-KEM for X25519 in place.

Both a classical X25519 exchange and an ML-KEM-768 encapsulation are performed. The two resulting shared secrets are combined and mixed into the Noise handshake state (via an additional `MixKey`/PSK input) so that the session key depends on both. This follows the established approach for post-quantum Noise {{PQNOISE}} and mirrors the hybrid key-exchange design used in TLS {{HYBRIDKEM}}. The security property is that the session remains secure as long as **either** X25519 **or** ML-KEM-768 remains unbroken, which protects against both a future cryptanalytic break of the classical primitive (including harvest-now-decrypt-later capture) and an as-yet-undiscovered weakness in the post-quantum primitive.

Signatures in `MAP-SUITE-PQ` use ML-DSA-65. Because signatures do not carry the retroactive exposure that key agreement does, dual (hybrid) signing with Ed25519 is OPTIONAL; deployments sensitive to envelope and hop-chain size MAY use ML-DSA alone. Implementers should account for the larger handshake and signature sizes: an ML-KEM-768 ciphertext is 1088 octets, an ML-KEM-768 encapsulation key is 1184 octets, and an ML-DSA-65 signature is 3309 octets, which interacts with both the envelope size limit and the hop limit (Section 7.3).

### Unfinished Suite Constructions

`MAP-SUITE-FIPS` and `MAP-SUITE-PQ` are recorded here as design intent. Neither is interoperably implementable from this revision, and the gaps are structural rather than editorial. They are listed concretely so that a subsequent revision has a checklist and so that no implementer mistakes the tables above for a specification.

For `MAP-SUITE-FIPS`:

- Noise writes a public key as DHLEN octets wherever an `e` or `s` token appears, and relies on the key-agreement output and the public-key encoding being the same length, which holds for Curve25519 and Curve448 but not for P-384: a P-384 ECDH output is 48 octets while a P-384 public key is 49 octets compressed or 97 uncompressed. The profile MUST define a separate public-key length and point encoding, and specify which of the compressed and uncompressed forms is on the wire.
- HASHLEN is 48 for SHA-384, outside the 32 and 64 that the Noise framework defines. The handling of the chaining key, the HKDF outputs, and the derivation of a 32-octet AES-256 key from a 48-octet output all require rules that Noise does not supply.
- The ECDH function itself needs pinning: whether the shared secret is the raw x-coordinate per the ECC CDH primitive of {{SP800-56A}} with no subsequent KDF, and what public-key validation and cofactor handling are required.

For `MAP-SUITE-PQ`:

- The position of the ML-KEM encapsulation in the message flow is not stated: which handshake message carries the encapsulation key, which carries the ciphertext, and whether the encapsulation key is the static key published in MAPKEY or a per-handshake ephemeral.
- The combination of the X25519 and ML-KEM shared secrets is not stated: whether they are concatenated and supplied as a single `MixKey` input, supplied as two successive `MixKey` inputs, or mixed as a PSK, and in which order. Different choices yield different keys from the same inputs.
- The encoding of a hybrid key in a single MAPKEY `pk` and `alg` pair is not defined. A hybrid `server` key must convey both an X25519 public key and an ML-KEM-768 encapsulation key; base64url of the latter alone is roughly 1.6 kilooctets, so such a record necessarily spans several TXT character-strings (Section 4.2.3) and its RRset with RRSIG will exceed common UDP response limits and require TCP.
- {{PQNOISE}} defines handshake patterns that address the first two points. A future revision should adopt one by reference rather than describe a construction informally.

## Sender Static Key Validation

When a MAP-SRV completes the Noise IK handshake, it learns the initiator's static public key. Before accepting any frames, the MAP-SRV MUST:

1. Read the sender domain from CLIENT_HELLO (Section 8.1).
2. Resolve the sender domain's MAPKEY records with `usage=client`.
3. Validate the response under the **sender domain's** trust mode, as declared in the sender domain's MAP-STS (`trust=dnssec`, `transparency`, or `bootstrap`), not the recipient's. Each domain's own MAP-STS governs how its keys are proven, so a `trust=dnssec` recipient can still validate a `trust=transparency` sender.
4. Verify that the initiator's static public key appears in the validated MAPKEY set.

If validation fails, the MAP-SRV MUST issue a CLOSE frame with error code `SENDER_KEY_UNAUTHORIZED` and terminate the connection. A MAP-SRV MUST NOT accept envelopes from an unauthenticated sender domain.

## Channel Binding via the Noise Prologue

To prevent a substitution attacker from swapping MAPKEY values, and to prevent suite downgrade, both endpoints bind the trust anchor and the selected cryptographic parameters into the Noise handshake **prologue**. The prologue is mixed into the handshake hash before any keys are derived, so any disagreement causes the handshake to fail at the Noise layer rather than being detected after the responder has committed state.

Both endpoints independently compute the prologue as the MDE encoding of:

```
prologue = [
  "MAP/1",
  selected_suite_id,      ; e.g. "MAP-SUITE-1"
  advertised_suites,      ; the recipient's ordered suites list
  trust_mode,             ; "dnssec" / "transparency" / "bootstrap"
  trust_anchor_digest,    ; see below
  mapkey_digest           ; canonicalized responder server MAPKEY; see below
]
```

`selected_suite_id` is a text string carrying the registered identifier of the suite in use, and `advertised_suites` is an array of text strings carrying the identifiers from the recipient's MAP-STS `suites` field in the order published, each exactly as registered (Section 6.2). Elements the initiator did not recognize are retained in place rather than dropped, so that an initiator and a responder with different registry vintages still agree on the encoding.

The hash referred to below is that of the selected suite (BLAKE2s for `MAP-SUITE-1`, SHA-384 for `MAP-SUITE-FIPS`, SHA-256 for `MAP-SUITE-PQ`). `trust_anchor_digest` is:

- `trust=dnssec` with `dnssec=strict`: the selected-suite hash over the MDE encoding of the recipient zone's DS RRset. A DS RRset commonly holds more than one record, so the whole RRset rather than any single record is the anchor: each DS is encoded as the array `[key_tag, algorithm, digest_type, digest]` from its RDATA, and the arrays are sorted ascending by their MDE encodings compared as octet strings before being placed in an outer array. Hashing the RRset rather than one member removes any need for a selection rule and matches what a validator actually relies on. The relevant zone is the closest enclosing zone cut at or above the name from which the responder `server` MAPKEY was retrieved; when that name lies in the same zone as the recipient domain, this is the recipient domain's own delegation. This pins the DNSSEC trust path and is stable across routine re-signing and ZSK rollover, unlike an individual RRSIG. MAP does not reconstruct the full DS chain, which a validating resolver does not expose. Locating the zone cut is an unsolved part of this mechanism: a validating stub resolver is not generally able to determine where a zone cut lies, because the information a validator uses to find it is not exposed through the stub interface, so an implementation must either run a full validating resolver or probe for DS records along the name and infer the cut from the responses. Two implementations that infer differently compute different anchors and fail to interoperate; Section 17 records this alongside the other prologue-derivation problems.
- `trust=dnssec` with `dnssec=none`: the empty byte string. There is no anchor to bind, and the mode accordingly provides no protection against resolver substitution. This is why Section 4.4 marks it NOT RECOMMENDED.
- `trust=transparency`: the hash of the signed log checkpoint (signed tree head) whose inclusion proof covers the MAPKEY binding (Section 4.5).
- `trust=bootstrap`: the hash of the verified bootstrap document (Section 4.4).

`mapkey_digest` is the selected-suite hash over the canonical encoding of the responder's `server` MAPKEY chosen for this handshake. To keep it reproducible independent of DNS presentation, the canonical encoding is the MDE encoding of the array `[pk, alg, keyid, usage]` taken from the parsed field values, not the raw TXT RDATA (whose split into character-strings is publisher-dependent). `pk` is the decoded public key as an octet string, not its base64url form. Both endpoints compute it over the same responder MAPKEY.

If the initiator's and responder's views differ in any prologue element the Noise handshake fails. The responder observes only an AEAD authentication failure and cannot attribute it to a particular element; it records `BINDING_FAILURE` and aborts per Section 5.4. No separate on-the-wire binding frame is used.

Every element of the prologue other than `selected_suite_id` is derived from published records that an initiator may hold in cache. The responder computes the prologue from its own current view, and no field of the preamble tells it which view the initiator used, so a change to the recipient's MAP-STS `suites` field, to its DS RRset, or to the responder MAPKEY will fail handshakes from initiators whose caches predate the change. Operators MUST treat any edit to these records as a change requiring a transition window: publish with a short `max_age` and short record TTLs before making the change, and where a MAPKEY is being replaced rather than added, keep the retired record published for at least the previous `max_age`. This is a known weakness of the present design rather than a satisfactory mechanism; see Section 17.

## Session Resumption

To avoid repeated full handshakes between high-volume MTA pairs, MAP supports PSK-based session resumption.

The mechanism described in this section does not work as specified, for two independent reasons noted in Section 17. First, a ticket delivers the pre-shared key encrypted under a server-internal key, which leaves the MAP-CLT unable to recover the key it is then required to supply as the `psk2` input. Second, resumption changes the Noise protocol name from `Noise_IK_*` to `Noise_IKpsk2_*`, and the protocol name is mixed into the handshake hash before the first message, so the responder must know which of the two is in use before it can process that message: the preamble of Section 5.3 carries no resumption indicator, and the `resumption` field of CLIENT_HELLO (Section 8.1) arrives only after the handshake has completed. There is no point at which the responder can learn what it needs to know in time. This section is retained to record the intent and the constraints that a replacement must satisfy. Implementations of this revision SHOULD NOT offer or accept resumption tickets.

After a successful handshake, a MAP-SRV MAY issue one or more resumption tickets to the MAP-CLT in a SERVER_POLICY frame:

```cddl
Ticket = {
  ticket_id:       bstr,     ; opaque to the client
  encrypted_psk:   bstr,     ; PSK sealed under a server-internal key
  expires_at:      uint,     ; UNIX time, seconds
  transcript_hash: bstr      ; handshake hash of the issuing session
}
```

The `transcript_hash` scopes the ticket to the session that issued it; a MAP-SRV MUST NOT honor a ticket whose recorded transcript hash does not match a handshake it performed.

To resume, the MAP-CLT initiates a Noise IK handshake using the `psk2` variant of the selected suite's Noise pattern (for `MAP-SUITE-1`, `Noise_IKpsk2_25519_ChaChaPoly_BLAKE2s`), with the ticket's PSK as the psk2 input. The MAP-CLT presents the ticket identifier in its first handshake message. If the MAP-SRV cannot decrypt or validate the ticket, it aborts per Section 5.4, recording `TICKET_INVALID`, and the MAP-CLT MUST fall back to a full IK handshake. On resumption both endpoints recompute the prologue (Section 6.4) from the currently valid trust anchor and the selected suite and use it for the `IKpsk2` handshake; because the prologue binds the stable DS/KSK anchor rather than an ephemeral signature, routine re-signing between the original session and the resumption does not invalidate the ticket.

Tickets MUST have a maximum lifetime of 24 hours. Server-internal ticket-encryption keys SHOULD be rotated daily. Tickets MUST be invalidated when the static key they were issued under is rotated or revoked: a MAP-SRV MUST reject a resumption whose underlying MAPKEY is no longer current, so pulling a compromised key from DNS also disables outstanding tickets rather than leaving them usable for the full 24-hour lifetime.

# Framing Layer

After the Noise handshake completes, both endpoints exchange MAP frames. Each frame is encrypted with the Noise transport keys.

## Frame Format

Every MAP frame is a CBOR map with the following structure, encoded using MDE:

```cddl
Frame = {
  type:     uint,            ; frame type, see registry
  seq:      uint,            ; per-direction sequence number
  ? credit: uint,            ; flow-control credit grant (optional)
  payload:  bstr             ; frame-specific payload, also CBOR
}
```

The `type` field carries a value from the MAP Frame Types registry (Section 16.5) and MUST be in the range 0 to 255 inclusive; a receiver MUST treat a frame whose `type` lies outside that range, or whose `type` it does not recognize, as a protocol error and MUST trigger CLOSE with `FRAMING_ERROR`. The `credit` field MAY be present on any frame in either direction and carries a flow-control increment (Section 7.2); it is independent of the frame's `type`.

The `seq` field begins at 0 in each direction and increments by exactly 1 for each frame sent. Receivers MUST verify that each incoming frame's `seq` is exactly one greater than that of the previous frame in the same direction; any other value, whether a gap or a repeat, is a protocol error and MUST trigger CLOSE with `FRAMING_ERROR`. Over the Noise-encrypted stream `seq` is redundant with Noise's own per-message nonce; it is retained for application-layer diagnostics and to keep the framing self-describing for potential future non-Noise transports (Section 5.2), and implementations MAY rely on the Noise nonce for transport-layer replay protection.

## Flow Control

Flow control is credit-based and per-direction.

- Credit is an **increment**: a `credit` value authorizes that many additional bytes of envelope and payload data, cumulative with any credit already outstanding (as in HTTP/2 flow control, not an absolute window).
- After the handshake, the MAP-SRV grants the MAP-CLT an initial budget in the first SERVER_POLICY frame (`initial_credit`).
- The MAP-CLT MUST NOT send more cumulative octets of envelope and payload data than the cumulative credit it has been granted. Credit is consumed by sending, not released by any acknowledgement; DELIVERY_RESULT reports a delivery outcome and does not return credit.
- Credit increments are carried in the `credit` field of any frame the MAP-SRV sends (Section 7.1). A MAP-SRV MAY therefore grant credit on a PING, a DELIVERY_RESULT, or any other frame it has occasion to send, and need not invent a frame to carry a grant.
- As it processes payload, the MAP-SRV MUST proactively issue further `credit` increments so that a message larger than the initial grant can complete; it MUST NOT withhold credit until the final chunk arrives. A MAP-SRV unwilling to grant enough credit for an in-progress message MUST CLOSE with `QUOTA_EXCEEDED` rather than stall.
- The reverse direction (server-to-client) is small and not credit-controlled in v1.

## Payload Chunking

Envelopes are small (MDE-encoded envelopes MUST NOT exceed 65000 octets) and are carried in a single ENVELOPE_SUBMIT frame. Payloads can be arbitrarily large and are carried in one or more PAYLOAD_CHUNK frames.

65000 octets is an absolute ceiling that applies to every MAP session. The `max_envelope_size` a MAP-SRV advertises in SERVER_POLICY (Section 8.2) is a further per-server restriction and MUST NOT exceed it; a MAP-CLT MUST observe the smaller of the two, and MUST treat an advertised value above 65000 as if it were 65000 rather than as an error.

The ceiling follows from the frame limit of Section 5.3 rather than from any property of envelopes. An ENVELOPE_SUBMIT frame carries the envelope in its `payload` field, and the frame's own `type`, `seq`, and optional `credit` fields, its map and key encodings, and the byte-string header on `payload` together occupy fewer than 64 octets, so a 65000-octet envelope always leaves a frame comfortably inside the 65519-octet limit that {{NOISE}} imposes on a transport message. A ceiling of 65535 would not: the frame carrying it would exceed the Noise limit and could not be sent at all.

The ceiling also bounds the hop chain, because each hop carries a signature. Under `MAP-SUITE-1` a 30-hop chain (Section 9.5) occupies roughly 3 kilooctets and the limits do not interact. Under a suite with large signatures they do: 30 ML-DSA-65 signatures alone are 99270 octets, so the envelope ceiling, not the hop limit, is what a long chain reaches first. A relay MUST NOT add a hop that would carry the MDE-encoded envelope past the applicable size limit, and MUST instead reject the envelope with `HOP_LIMIT_EXCEEDED`, which is the same forwarding-loop outcome the hop count produces.

The payload chunking rules:

- The MAP-CLT computes `msg_id` over the canonicalized payload before chunking (Section 9.2).
- Chunks are at most 16384 octets each.
- Chunks for a single `msg_id` MUST be sent in order. Interleaving chunks of different `msg_id` values within one session is permitted; they are distinguished by the `msg_id` field in each chunk.
- A payload is transferred at most once per session. Because `msg_id` addresses payload content, two envelopes submitted on one session MAY share a `msg_id` (blind-carbon-copy fan-out to different recipient sets does exactly this; see Section 10.4). The second and subsequent such envelopes MUST NOT retransmit the payload, and the MAP-SRV MUST associate them with the payload it has already received and verified under that `msg_id`. This is also why a delivery outcome is reported against `envelope_id` and not `msg_id` (Section 8.5).
- The MAP-SRV reassembles chunks by `msg_id`. After receiving the final chunk (signaled by `final: true`), the MAP-SRV canonicalizes the reassembled payload per Section 9.2 and verifies that its BLAKE3 matches the `msg_id`. The comparison is against the canonicalized form, not the received octets, so it detects corruption of the canonical content and does not fire on benign reformatting; Section 9.2 states the scope of that check and what it does not cover. Mismatch MUST result in DELIVERY_RESULT with outcome `integrity_failure` and the partial payload MUST be discarded.

# Control Frames

## CLIENT_HELLO (type 0x01)

Sent by the MAP-CLT immediately after the Noise handshake completes.

```cddl
ClientHello = {
  sender_domain: tstr,
  client_keyid:  tstr,
  ? features:    [ * tstr ],     ; optional capability hints; unknown values ignored
  ? resumption:  {
      ticket_id: bstr
  }
}
```

The `client_keyid` references the MAPKEY record from which the initiator static key was published. The MAP-SRV uses this to optimize MAPKEY lookup.

## SERVER_POLICY (type 0x02)

Sent by the MAP-SRV in response to CLIENT_HELLO.

```cddl
ServerPolicy = {
  policy_keyid:  tstr,
  pow_required:  bool,
  ? pow_params:  PowChallenge,
  token_required: bool,
  initial_credit: uint,
  max_envelope_size: uint,
  ? resumption_tickets: [ * Ticket ]
}
```

`pow_params` carries the parameters and the challenge but no digest, since only the MAP-CLT computes one. The shared parameter group is defined once and used in both directions (Section 11.1): `PowChallenge` is what a MAP-SRV sends, and `Pow` is what a MAP-CLT returns in the envelope.

`max_envelope_size` is subject to the absolute ceiling in Section 7.3.

## ENVELOPE_SUBMIT (type 0x03)

Carries a single MAP Envelope. The frame's `payload` field is the MDE encoding of an `Envelope` (Section 9.1) and nothing else. The receiver responds with one DELIVERY_RESULT after all corresponding PAYLOAD_CHUNK frames have been received and verified, or immediately if the envelope's `msg_id` names a payload already received and verified on this session (Section 7.3).

## PAYLOAD_CHUNK (type 0x04)

```cddl
PayloadChunk = {
  msg_id:      bstr .size 32,
  chunk_index: uint,
  final:       bool,
  data:        bstr
}
```

## DELIVERY_RESULT (type 0x05)

Per-envelope delivery outcome.

```cddl
DeliveryResult = {
  envelope_id: bstr .size 32,
  ? msg_id:    bstr,
  outcome:    "accept" / "defer" / "reject" / "integrity_failure",
  ? reason:   tstr,
  ? recipients: [ * RecipientResult ]
}

RecipientResult = {
  rcpt:    tstr,
  outcome: "accept" / "defer" / "reject",
  ? reason: tstr
}
```

A delivery outcome is reported against `envelope_id` (Section 10.4), which identifies the envelope, rather than against `msg_id`, which identifies only its payload and may be shared by several envelopes on the same session (Section 7.3). `msg_id` MAY be echoed for correlation and diagnostics but is not the key. A MAP-SRV MUST emit exactly one DELIVERY_RESULT for every ENVELOPE_SUBMIT it processes, whatever the outcome, so that a rejected or deferred envelope is reported as explicitly as an accepted one and a MAP-CLT never waits on a result that will not come. A MAP-CLT MUST match each result to its submission by `envelope_id`.

## PING (0x06) and PONG (0x07)

Liveness frames. Either party MAY issue PING; the receiver MUST respond with PONG echoing the PING's payload. A PING payload MUST NOT exceed 64 octets, and a receiver MUST respond to an oversized PING with CLOSE and `FRAMING_ERROR` rather than echo it, so that the echo cannot be used to amplify traffic within an established session.

## CLOSE (0x08)

Terminates the session.

```cddl
Close = {
  code:    uint,
  ? reason: tstr
}
```

Defined codes are listed in Section 16.

# Envelope and Payload

## Envelope

The MAP Envelope is a CBOR map encoded under MDE.

```cddl
envelope-signed-fields = (
  version:        1,
  from:           tstr,             ; canonicalized sender address
  sender_domain:  tstr,
  to:             [ +tstr ],        ; canonicalized, sorted, unique; Section 9.1
  msg_id:         bstr .size 32,             ; BLAKE3 of canonical payload
  payload_size:   uint,             ; octets, pre-chunking
  ttl:            uint,             ; seconds from `created_at`
  created_at:     uint,             ; UNIX time, seconds
  policies:       Policies
)

Envelope = {
  envelope-signed-fields,
  anti_abuse:     AntiAbuse,        ; per-connection, unsigned
  hops:           [ +Hop ],         ; at least one entry: the origin MTA
  sig:            Sig
}

SignedEnvelope = { envelope-signed-fields }
```

The fields covered by the origin signature are factored into a group, because the same set defines the signature input (Section 9.6) and `envelope_id` (Section 10.4), and the three must not drift apart. `anti_abuse` and `hops` sit outside it because they change per connection and in transit respectively. Field order above is presentational: MDE sorts map keys, so it does not affect the encoded octets.

All timestamps are unsigned integer UNIX seconds.

The `from` and `to` fields carry addresses in a canonical form, since they are compared for equality during recipient matching and are covered by `envelope_id` (Section 10.4), where an unstated normalization would make two encodings of one address into two distinct envelopes. An address is canonicalized as follows:

1. It is an `addr-spec` as defined in {{RFC5322}}, Section 3.4.1, carrying no display name, comments, or folding whitespace. Where the local part or domain requires non-ASCII characters the address is an internationalized `addr-spec` per {{RFC6532}}, Section 3.2.
2. The domain part is canonicalized label by label, in this order and no other. Each label that is an A-label, or that contains any non-ASCII character, is converted to its U-label per IDNA {{RFC5890}} {{RFC5891}}; a U-label is by construction already in Unicode Normalization Form C and already lowercase, since IDNA2008 disallows uppercase characters, so no further mapping is applied to it. Each label that is entirely ASCII is lowercased by mapping the characters A-Z to a-z and leaving every other octet unchanged. No other case mapping, case folding, or normalization is applied at any point. Specifying the operations this precisely matters because the result is hashed into `envelope_id`: a general "lowercase the domain" instruction would be locale-dependent and would let two implementations derive two identifiers for one address.
3. The local part is left exactly as the originator supplied it. Local-part case and any internal structure are significant to the receiving domain and MUST NOT be altered by MAP, by any relay, or by a gateway.
4. The result is encoded as a CBOR text string, and is therefore UTF-8.

The `to` array MUST be sorted in ascending bytewise order of the UTF-8 encodings of its elements, and MUST NOT contain a duplicate element. A receiver MUST reject an envelope whose `to` array is unsorted or contains a duplicate, with `PROTOCOL_ERROR`. Because `to` is covered by `envelope_id` (Section 10.4), an unordered array would give one logical envelope as many identifiers as there are permutations of its recipients, and a sender could defeat the deduplication of Section 10.4 and the replay protection of Section 14.7 by reordering a recipient list it had already sent.

`sender_domain` is canonicalized as in step 2 and carries no local part.

A MAP-SRV MUST reject an envelope whose `sender_domain` differs from the sender domain authenticated for the session in Section 6.3, with `SENDER_DOMAIN_MISMATCH`. Without this check, a domain holding valid keys of its own could submit envelopes attributed to any other domain, and the only thing standing in the way would be the receiver's choice of which domain to resolve the signing key from. That choice is fixed in Section 9.6. Constraining the relationship between these fields and the payload `From:` header is a separate and still-open question; see Section 17.

## msg_id Computation

The `msg_id` is computed as follows:

1. Take the payload as a MIME entity per {{RFC2045}}.
2. Select a fixed header set, in order: `Date`, `From`, `Sender`, `Reply-To`, `To`, `Cc`, `Subject`, `Message-ID`, `MIME-Version`, `Content-Type`, `Content-Transfer-Encoding`; absent headers are skipped. Canonicalize each using the DKIM "relaxed" header canonicalization from {{RFC6376}}, Section 3.4.2. Unlike DKIM, the header set is fixed by this specification (there is no `h=` equivalent), so every implementation selects and orders the same headers.
3. Canonicalize the body using the DKIM "simple" body canonicalization algorithm from {{RFC6376}}, Section 3.4.3. That algorithm is defined over CRLF-delimited lines; a payload using bare LF line endings is converted to CRLF before canonicalization, and a MAP-CLT SHOULD transmit CRLF-delimited payloads so that senders and receivers derive the same value without relying on that conversion.
4. Compute `BLAKE3(canonicalized-MIME)`, taking the first 32 octets of output.

The result is the 32-octet `msg_id`. Because the header set and order are fixed, two implementations processing the same message produce identical `msg_id` values.

The header set determines what the origin envelope signature protects about the payload, because the signature covers `msg_id` and no other function of the payload (Section 9.6). It therefore includes the MIME framing headers — `MIME-Version`, `Content-Type`, and `Content-Transfer-Encoding` — and the alternative-identity headers `Sender` and `Reply-To`, all of which change how a recipient interprets or replies to a message and none of which a relay should be able to alter undetectably. {{RFC6376}} makes the same recommendation for DKIM signers.

Note the scope of what remains outside. `msg_id` covers only the enumerated headers and the canonicalized body form, not the exact wire bytes, so header case, whitespace, and folding are normalized away, and any header not enumerated above — including `List-*` headers, `In-Reply-To`, `References`, and any extension header — is not integrity-protected by `msg_id` and not covered by the origin signature. The reassembly check of Section 7.3 accordingly detects corruption of the canonical content, not benign in-transit reformatting. The `msg_id` is always BLAKE3 and independent of the selected cipher suite, so that content addressing, deduplication, and gateway correlation stay interoperable across suites; it is a content identifier first, and the integrity it provides for the payload extends exactly as far as the list above.

## Payload Canonicalization

Payloads are MIME entities. Beyond the canonicalization required for `msg_id` computation, payloads are transferred byte-for-byte as the sender provides them. The receiver does not re-canonicalize payloads in transit.

## End-to-End Protection

Payloads MAY be end-to-end encrypted independently of the MAP transport. Two mechanisms are recognized:

- HPKE {{RFC9180}} for single-recipient encryption. The encapsulated key and ciphertext replace the original MIME body; outer headers indicate `Content-Type: application/hpke-envelope`.
- MLS {{RFC9420}} for group conversations. The MLS application message replaces the body; outer headers indicate `Content-Type: application/mls-message`.

A MAP-SRV MUST treat encrypted payloads as opaque. Server-side content filtering of encrypted payloads is impossible by construction; recipient domains that require content filtering MAY publish a MAP-STS field rejecting encrypted payloads (out of scope for v1).

## Hop Chain

The `hops` array replaces the plaintext `Received:` headers used in SMTP. Each entry is signed by the relay that added it.

```cddl
hop-signed-fields = (
  domain:    tstr,        ; domain of the relay
  t:         uint,        ; UNIX time received
  keyref:    tstr,        ; MAPKEY keyid used to sign
  ? flags:   [ * tstr ]   ; e.g., ["smtp-gateway"]
)

Hop = {
  hop-signed-fields,
  sig:       bstr         ; over HopSigInput, below
}

SignedHop = { hop-signed-fields }
```

The first hop is the origin MAP-CLT's domain. Each downstream MTA appends its own hop entry, signed by that relay's `signing` key, before forwarding, so that `hops[0]` is the origin and index increases with distance from it. IP addresses are not included; only the relaying domain is recorded. Because the hop chain is mutable in transit, it is excluded from the origin envelope signature (Section 9.6).

Chain integrity is provided by the hop signatures themselves. The signature in `hops[i]` is computed over the MDE encoding of:

```cddl
HopSigInput = [
  "MAP/1 hop",              ; context label, see Section 9.7
  SignedHop,                ; hops[i] with `sig` omitted
  bstr,                     ; envelope_id, Section 10.4
  bstr                      ; preceding_digest, see below
]
```

`SignedHop` is the hop's own map with the `sig` key omitted and all other keys, `flags` included when present, retained; it is embedded as a map, per Section 9.7. `preceding_digest` is `BLAKE3` over the MDE encoding of the array `hops[0..i-1]`, each element complete with its own `sig`, truncated to 32 octets; for `hops[0]` it is `BLAKE3` over the MDE encoding of the empty array. Encoding the signed input as a single MDE array rather than concatenating the parts means the boundaries between them are unambiguous and no length-prefixing convention has to be agreed separately.

This binds every hop to its position, to the specific envelope, and to the chain before it, so a relay cannot reorder, strip, or splice hops without invalidating a signature. A receiver MUST verify each hop signature in ascending index order, recomputing the preceding-chain digest as it proceeds, and MUST resolve each hop's verification key from the `signing` MAPKEY records of that hop's own `domain` under that domain's trust mode. An envelope MUST NOT carry more than 30 hops; a MAP-SRV receiving one that exceeds this limit MUST reject it with `HOP_LIMIT_EXCEEDED`, bounding forwarding loops. The envelope size ceiling can bind before the hop count does; see Section 7.3.

Privacy goal: the hop chain provides accountability (a forensic trail of relays) without exposing IP-level metadata to the recipient or downstream observers.

## Envelope Signature

The `sig` field is a signature over the MDE encoding of the array:

```cddl
EnvelopeSigInput = [
  "MAP/1 envelope",         ; context label, see Section 9.7
  SignedEnvelope            ; the envelope with `sig`, `hops`,
                            ; and `anti_abuse` omitted
]
```

Those three fields are excluded because they change in transit or per connection: `hops` grows at each relay (Section 9.5) and `anti_abuse` carries the per-connection proof-of-work (Section 11.1). Signing over the remaining fields lets the origin signature survive forwarding and deferred retries.

The signature algorithm is that of the signing key's suite (Ed25519 for `MAP-SUITE-1`; ECDSA P-384 or Ed25519 for `MAP-SUITE-FIPS`; ML-DSA-65 for `MAP-SUITE-PQ`). The `keyref` identifies which key was used, and its MAPKEY `alg` determines the verification algorithm. A receiver MUST resolve `keyref` against the `signing` MAPKEY records of the domain named in the envelope's own `sender_domain` field, validated under that domain's trust mode, and MUST NOT substitute the domain authenticated for the session or any domain appearing in the hop chain. Section 9.1 requires those two domains to be equal in any case; naming the source explicitly removes the ambiguity in which of them a verifier should use, and keeps the rule correct for an envelope verified after forwarding, when there is no session to appeal to.

```cddl
Sig = {
  alg:    tstr,          ; "ed25519" / "ecdsa-p384" / "ml-dsa-65" (per the signing key's suite)
  keyref: tstr,
  value:  bstr
}
```

Receivers MUST verify the envelope signature before accepting an envelope. The `Sig.alg` field is advisory only: a receiver MUST confirm it equals the `alg` of the referenced MAPKEY and reject the envelope with `SIG_ALG_INVALID` if they differ, so `alg` cannot become an attacker-controlled second source of truth.

A signing key's suite is independent of the session's transport suite, so an envelope signed under one suite can arrive over a session established under another. Every receiver MUST be able to verify Ed25519 signatures, since `MAP-SUITE-1` is mandatory to implement; verifying ECDSA P-384 or ML-DSA-65 signatures is REQUIRED only of receivers that implement the corresponding suite. A receiver that cannot verify an envelope's signature algorithm MUST reject it with `SIG_ALG_INVALID` rather than accept it unverified. Senders that need to reach arbitrary receivers SHOULD therefore sign with Ed25519, optionally in addition to a suite-specific signature.

## Signature Context Labels

A domain uses one `usage=signing` key for every signature MAP defines: the origin envelope signature, each hop signature, and each DSN signature. Without separation, an octet string signed as one kind of object could be presented as another, so each signed input is an MDE array whose first element is a context label unique to the object being signed. A verifier MUST reconstruct the expected input, label included, and MUST NOT verify a signature over an input it did not itself construct.

In each case the structure being signed is embedded in the array directly, as a CBOR map, and is not wrapped in a byte string: there is no second layer of encoding. The whole array is then encoded once under MDE and that encoding is the input to the signature algorithm. Because MDE fixes map key ordering, the field order in which a structure is presented in this document has no bearing on the octets signed.

| Label | Signed object | Reference |
|-------|---------------|-----------|
| `"MAP/1 envelope"` | Origin envelope signature | Section 9.6 |
| `"MAP/1 hop"` | Hop chain entry | Section 9.5 |
| `"MAP/1 dsn"` | Delivery status notification | Section 10.2 |

Labels are text strings compared as octet strings. A future revision defining a new signed object MUST allocate it a new label rather than reuse one of these.

# Delivery Semantics

## Store-and-Forward

MAP preserves SMTP-style asynchronous delivery semantics. A MAP-SRV that accepts an envelope assumes responsibility for delivery to its local recipients. Inter-MTA forwarding for forwarders, mailing lists, and similar use cases is supported by adding hop entries.

## Delivery Status Notifications

DSNs are generated for delivery failures and, when requested in the envelope policies, for successful delivery. DSNs are CBOR maps signed by the originating domain. The optional `rfc3463_code` field carries an Enhanced Mail System Status Code {{RFC3463}}, so a MAP DSN can convey the same status detail as an SMTP DSN and a gateway can translate between them without loss.

```cddl
dsn-signed-fields = (
  version:     1,
  msg_id:      bstr .size 32,
  domain:      tstr,           ; reporting domain
  recipients:  [ +DSNRecipient ],
  ? remote:    tstr,           ; if forwarded
  generated_at: uint,
  keyref:      tstr            ; signing MAPKEY of `domain`
)

DSN = {
  dsn-signed-fields,
  sig:         bstr
}

SignedDSN = { dsn-signed-fields }

DSNRecipient = {
  rcpt:    tstr,
  status:  "delivered" / "deferred" / "failed",
  ? reason: tstr,
  ? rfc3463_code: tstr
}
```

The DSN `sig` is computed over the MDE encoding of the array:

```cddl
DSNSigInput = [
  "MAP/1 dsn",              ; context label, see Section 9.7
  SignedDSN                 ; the DSN with `sig` omitted
]
```

`keyref` identifies a `signing` MAPKEY of the reporting `domain`, and a receiver MUST resolve it against that domain's records under that domain's trust mode.

DSNs are themselves delivered as MAP messages, which means a DSN travels as the payload of an ordinary envelope and must therefore be a MIME entity like any other payload (Section 9.3). The MDE-encoded DSN is carried as the body of a MIME entity with `Content-Type: application/map-dsn+cbor` (Section 16.9) and `Content-Transfer-Encoding: binary`; both headers are inside the fixed `msg_id` header set of Section 9.2, so the framing that identifies the body as a DSN is covered by the enclosing envelope's origin signature. The enclosing envelope is signed by the reporting domain in the ordinary way, so a DSN carries two signatures: the envelope signature over the message that transports it, and the DSN signature over the report itself, which survives if the report is later forwarded or archived apart from its envelope.

A DSN's `From:` is the reporting domain's bounce address (canonically `mailer-daemon@<domain>`). A message that is itself a DSN (equivalently, one whose envelope `from` is a domain's `mailer-daemon` bounce address) MUST NOT generate a DSN when it fails; it is silently discarded, preventing bounce loops.

## Retry Schedule

The default retry schedule for `defer` outcomes is:

```
15 minutes, 1 hour, 4 hours, 16 hours, then daily until TTL expires.
```

Two distinct defaults apply and are easily confused. A sender that does not set `ttl` explicitly SHOULD use 5 days, which is the value this document recommends for ordinary mail. A receiver independently caps whatever `ttl` it is given at a local maximum, for which this document recommends 7 days; the receiver's cap is deliberately the looser of the two, so that the recommended sender default is never clamped and a sender with a legitimate reason to ask for longer has some room before it is.

Because `ttl` and `created_at` are sender-supplied, receivers MUST clamp them, bounding retry and queue occupancy. A receiver MUST reject an envelope whose `created_at` is more than 300 seconds in the future relative to its own clock, which accommodates ordinary clock skew between well-run MTAs without allowing a sender to extend its own queue lifetime, and MUST cap `ttl` at its local maximum. A receiver MAY additionally reject an envelope whose `created_at` is older than its `ttl` allows, since such an envelope has already expired.

## Idempotence

Senders MUST be idempotent: re-submitting the same envelope MUST be safe. Deduplication is keyed on envelope identity, not payload identity: an `envelope_id` is the BLAKE3 hash of the MDE encoding of the envelope with the `sig`, `hops`, and `anti_abuse` fields omitted, i.e. the same bytes covered by the origin signature (Section 9.6); like `msg_id`, it is BLAKE3 regardless of the selected suite, so a retry over a different suite still deduplicates (Section 9.2). Two envelopes carrying an identical payload to different recipient sets (for example, blind-carbon-copy fan-out) therefore have distinct `envelope_id` values and are not conflated. Receivers MUST maintain a dedupe cache keyed by `(sender_domain, envelope_id)` for at least the envelope's TTL plus 24 hours. A cached DELIVERY_RESULT is replayed for a duplicate only when every recipient outcome in it is final (`accept` or `reject`); if any recipient `defer`red, the receiver MUST NOT short-circuit a resubmission of the same `envelope_id` but re-processes it so the deferred recipients can advance. A sender retrying a partially-deferred envelope SHOULD carry only the still-unresolved recipients in `to`, which produces a distinct `envelope_id` and is handled as a fresh envelope.

# Anti-Abuse and Admission Control

A MAP-SRV MUST require an authenticated session. There is no anonymous submission path. A MAP-SRV MAY additionally require proof-of-work and/or receiver-issued tokens as declared in MAP-STS.

## Memory-Hard Proof-of-Work

This mechanism is defective in a way that a subsequent revision must correct, and the defect is in the design rather than the wording. Verification costs a MAP-SRV precisely the same memory-hard computation that production cost the MAP-CLT, so the mechanism imposes cost symmetrically instead of asymmetrically, and there is no difficulty parameter or search nonce, so nothing is actually searched for: the "work" is one deterministic function evaluation whose result either matches or does not. Section 17 records this. The parameters and encoding below are nevertheless specified completely, so that an implementation of this revision interoperates and so that the replacement has a concrete starting point. A MAP-SRV SHOULD prefer receiver-issued tokens (Section 11.2) to proof-of-work until the replacement is defined.

When required, the sender computes an Argon2id {{RFC9106}} digest and includes the result in the envelope's `anti_abuse.pow` field. Binding the digest to `envelope_id` makes the work per-message: one computation authorizes exactly one envelope, not every envelope on the session. Because `anti_abuse` is excluded from the origin signature (Section 9.6), the envelope can still be signed before the challenge is known, and a deferred retry recomputes only the Argon2id digest against the new challenge, never the signature.

```cddl
PowParams = (
  alg:        "argon2id",
  mem_kib:    uint .ge 65536,   ; memory cost, in kibibytes
  iters:      uint .ge 3,       ; iteration count
  lanes:      uint .ge 4,       ; parallelism
  challenge:  bstr              ; from SERVER_POLICY, freshness-bound
)

PowChallenge = { PowParams }    ; MAP-SRV to MAP-CLT, in SERVER_POLICY
Pow = { PowParams, digest: bstr .size 32 }   ; MAP-CLT to MAP-SRV, in the envelope
```

The Argon2id invocation is fully determined by the following, since RFC 9106 takes a password, a salt, and several parameters that a bare expression of the form `Argon2id(x)` leaves unstated:

| Argon2 input | Value |
|--------------|-------|
| Version | 0x13 (Argon2 version 1.3) |
| Type | Argon2id |
| Password `P` | `envelope_id` (32 octets, Section 10.4) |
| Salt `S` | `challenge`, which MUST be at least 16 octets |
| Secret `K` | empty |
| Associated data `X` | empty |
| Memory `m` | `mem_kib` |
| Iterations `t` | `iters` |
| Parallelism `p` | `lanes` |
| Tag length | 32 octets |

`digest` is the 32-octet tag. A MAP-SRV MUST verify it by recomputing the tag from the challenge it issued and the `envelope_id` it derived from the received envelope, and comparing in constant time; it MUST NOT take any parameter from the received `Pow` in place of the value it issued, since a sender that could lower `mem_kib` or `iters` could satisfy the check at negligible cost.

The challenge MUST include a server-bound timestamp and a per-session nonce so PoW results cannot be precomputed or replayed. PoW parameters MUST be at least 65536 kibibytes of memory, 3 iterations, and 4 lanes, which is exactly the second of the two parameter sets recommended in {{RFC9106}}, Section 4; the earlier revision of this document omitted the lane count, which is part of that recommendation and not a free parameter. Lanes are logical and an implementation MAY evaluate them on a single thread. At these parameters a single evaluation costs on the order of 50 to 150 milliseconds of one contemporary x86_64 core, and both endpoints pay it. That figure, not a smaller one, is what the capacity estimate in Section 15.5 has to accommodate.

## Receiver-Issued Tokens

A recipient domain MAY issue capability tokens to known-good senders out-of-band. Tokens are opaque to MAP and treated as bearer credentials carried in `anti_abuse.token`. When MAP-STS declares `token=required`, the MAP-SRV MUST reject envelopes without a valid token.

Token issuance, validation, and revocation are deployment-defined.

## DoS Mitigation

Beyond PoW and tokens, MAP-SRV implementations SHOULD:

- Rate-limit new TCP connections per source IP.
- Rate-limit new Noise handshakes per source IP and per sender domain.
- Track and limit concurrent sessions per sender domain.
- Limit total session lifetime (default 1 hour, configurable).
- Apply backpressure via the credit-based flow control rather than dropping connections, where possible.

# Transition and Coexistence

The viability of MAP depends on a clear coexistence strategy with SMTP during the indefinite period in which both protocols are operational.

## Capability Discovery

A MAP-CLT discovers whether a recipient domain supports MAP by:

1. Querying `_map.<domain>` SVCB and `_map._tcp.<domain>` SRV records.
2. Querying `_map-sts.<domain>` TXT.
3. Falling back to SMTP MX records if neither MAP record is present.

The MAP-CLT SHOULD cache positive and negative discovery results respecting the DNS TTLs, with a minimum cache lifetime of 5 minutes for negative results to limit query load.

## Policy Modes

MAP-STS declares the recipient's enforcement posture:

- `mode=enforce`: The recipient requires MAP for all incoming mail. Senders that cannot establish a MAP session MUST NOT fall back to SMTP. Mail from non-MAP senders is rejected at the SMTP layer.
- `mode=testing`: The recipient prefers MAP but tolerates SMTP fallback. Failed MAP sessions are logged via SMTP TLS Reporting {{RFC8460}} or an equivalent MAP-RPT mechanism (out of scope for v1) and may be retried via SMTP.
- `mode=none`: MAP is offered but the recipient publishes the policy as informational only.

The default behavior when MAP-STS is absent is `mode=none; smtp_fallback=yes` for the sender's perspective.

## MAP-to-SMTP Gateway Behavior

A gateway that accepts MAP envelopes and forwards them to SMTP downstream, or vice versa, MUST:

1. Preserve sender attribution. A MAP envelope arriving with a verified hop chain MUST generate equivalent `Received:` headers on the SMTP side with a clear indication of the cryptographic origin.
2. Add itself to the hop chain (MAP side) or `Received:` chain (SMTP side).
3. Mark cross-protocol hops explicitly in the hop entry's optional `flags` field (`["smtp-gateway"]`) so downstream verifiers can reason about the cryptographic boundary.
4. MUST NOT re-sign the envelope on behalf of the originating domain. Gateway signatures MUST be distinct from origin signatures.

## Hybrid Delivery Strategy

During the transition, an MTA SHOULD attempt delivery in the following order, falling back on each failure category:

1. MAP to the recipient domain's authoritative MAP-SRV.
2. SMTP with MTA-STS {{RFC8461}} enforcement, if the recipient publishes such a policy.
3. Opportunistic SMTP with STARTTLS.

A sender SHOULD record the actual delivery channel in its outgoing logs for forensic and policy analysis. A receiver MAY indicate via its DELIVERY_RESULT that future deliveries from this sender should prefer MAP.

# Privacy Considerations

MAP reduces several SMTP metadata exposures.

- **IP address leakage.** Plaintext `Received:` headers in SMTP expose every relay's IP address to the recipient and to any party with access to the mailbox. MAP's hop chain records only domains, not IPs.
- **Recipient enumeration via VRFY/EXPN.** MAP does not specify recipient verification probes; recipient validity is established only by attempted submission and is not separately queryable.
- **Network-level eavesdropping.** All MAP transport is encrypted by Noise. Opportunistic downgrade is not available.

Residual exposures:

- **DNS query observation.** A passive observer on the path between a MAP-CLT and its resolver can learn the recipient domains being looked up. Encrypted DNS (DoT, DoH, DoQ) mitigates this.
- **Traffic analysis.** Packet timing and size patterns leak information about messages even when payloads are encrypted. Implementations MAY apply size padding and timing jitter; the protocol does not mandate these.
- **End-to-end encrypted content.** When payloads are HPKE- or MLS-encrypted, MAP servers cannot scan content for abuse. This is a deliberate property. A recipient domain that requires content scanning has no in-protocol way to decline encrypted payloads in this revision: the MAP-STS field for that purpose is not specified here (Section 9.4), so such a recipient must reject encrypted payloads by local policy after acceptance, which costs it the transfer. A revision defining the field is needed before the preference can be expressed to a sender.

Oblivious relay overlays are deferred to future work.

# Security Considerations

## Threat Model

MAP is designed against the following adversaries:

- **Active network adversary** with the ability to inject, modify, or drop packets between MAP-CLT and MAP-SRV, including TCP connection hijacking. Mitigated by Noise authentication and integrity.
- **Resolver substitution adversary** with the ability to return crafted DNS responses for the recipient domain's records. Mitigated by the trust anchor plus the Noise prologue binding (Section 6.4).
- **Spoofing adversary** attempting to send mail as a domain it does not control. Mitigated by mandatory sender static key validation (Section 6.3).
- **Replay adversary** capturing valid envelopes for later replay. Mitigated by per-session Noise replay protection and application-level `envelope_id` deduplication.
- **Sybil adversary** generating large numbers of cheap identities. Mitigated by PoW, receiver-issued tokens, and the cost of obtaining DNSSEC-signed delegations.
- **Compromised intermediate relay** participating in legitimate handoff. Detectable via hop chain analysis; an attacker who compromises a relay can still alter messages in transit, but the alteration is provably attributable.
- **Resource-exhaustion adversary** attempting to consume server CPU, memory, or state. Mitigated by the bounded preamble of Section 5.3, which lets a responder reject an unusable connection before allocating handshake state, together with flow-control credits and the rate limits of Section 11.3. Proof-of-work does not currently contribute here, for the reason given in Section 11.1.

MAP does not defend against:

- **Compromise of a domain's private keys.** Recovery requires key rotation via DNS update and revocation list propagation (out of scope for v1).
- **Compromise of the DNSSEC trust chain.** When `trust=dnssec`, MAP inherits the trust assumptions of DNSSEC.
- **Undetected transparency-log equivocation.** When `trust=transparency`, a log presenting a consistent split view to both a victim and all of the victim's monitors can bind an unauthorized key; MAP detects rather than prevents this (see Transparency-Log Trust Mode below).
- **Endpoint compromise.** A compromised MTA can sign whatever its operator chooses.
- **Enforcement-induced mail loss.** Under `mode=enforce`, an on-path attacker who blocks the MAP port converts a network-layer denial into mail loss rather than fallback. MAP accepts this tradeoff as MTA-STS {{RFC8461}} does for its strict mode; operators enabling `enforce` should weigh it.

## DNSSEC Compromise

If a domain's DNSSEC trust anchor is compromised, an attacker can swap that domain's MAPKEY records and impersonate it. The Noise prologue binding (Section 6.4) does not prevent this, and it should not be read as doing so. An attacker holding the zone's signing key substitutes both the service binding and the MAPKEY, so it is the responder the initiator reaches; the parent's DS RRset is unchanged and hashes identically on both sides, and the attacker's endpoint holds the substituted key, so both endpoints compute the same `trust_anchor_digest` and the same `mapkey_digest`, the prologues agree, and the handshake succeeds. When `trust=dnssec`, MAP inherits the trust assumptions of DNSSEC without qualification, and strict DNSSEC validation is REQUIRED.

What the prologue does provide against a weaker adversary is worth stating precisely, because it is easy to overclaim. An adversary who can substitute DNS responses but cannot forge DNSSEC signatures fails at validation, before the prologue is reached. An adversary who substitutes the MAPKEY without also controlling the endpoint the initiator connects to causes a handshake failure, but Noise IK already fails in that case, since the initiator's `es` and `ss` operations are performed against a static key the real responder does not hold; `mapkey_digest` is largely redundant with that property. The prologue elements that are not redundant are `advertised_suites`, `trust_mode`, and `trust_anchor_digest`, which bind parameters Noise itself knows nothing about and which an attacker could otherwise strip or alter without touching any key. Downgrade resistance rests on those three (Section 6.2.1), not on the MAPKEY digest.

## Transparency-Log Trust Mode

When `trust=transparency` is used (Section 4.5), the security of key binding rests on the properties of the log rather than on DNSSEC. The relevant adversary is a log operator, or a party colluding with one, that attempts to present a victim with a fabricated key binding (a split view or equivocation). Two mechanisms bound this attack. First, consistency proofs prevent a log from silently rewriting history, so a fabricated binding must be permanently and publicly recorded to be usable. Second, independent monitoring of the log for a given domain detects an unauthorized binding after the fact; a domain SHOULD monitor the log(s) that anchor its own keys. The transparency-log mode therefore provides detection and accountability rather than prevention, the same posture Certificate Transparency {{RFC9162}} takes for the Web PKI. Deployments that require prevention rather than detection SHOULD combine transparency with DNSSEC rather than replacing it.

## Cryptographic Agility and Downgrade Resistance

MAP provides algorithm agility through named suites (Section 6.2) rather than in-handshake negotiation. This is deliberate: in-band negotiation is the historical source of downgrade attacks. Because suites are advertised out of band and the selected suite identifier and the recipient's full advertised list are bound into the handshake transcript (Section 6.4), an active attacker cannot induce a pair of endpoints to use a suite weaker than the strongest they mutually support: an attempt to do so makes the two prologues diverge and the handshake fails at the Noise layer.

The failure is not reported and is not attributable. The responder observes an AEAD authentication failure on the first Noise message and cannot tell a suite downgrade from any other prologue divergence, and no frame exists in which to say so before transport keys are established (Sections 5.4 and 6.2.1). `DOWNGRADE_DETECTED` is a local diagnostic recorded at the discretion of the implementation, never a code sent to a peer, and an initiator MUST NOT weaken its suite selection in response to a handshake failure. Downgrade resistance here means the weaker session cannot be established, not that either party learns why.

The hybrid construction of `MAP-SUITE-PQ` (Section 6.2.2) is intended to ensure the confidentiality of a session survives compromise of either the classical or the post-quantum key-agreement primitive, which in particular would defend captured ciphertext against future quantum cryptanalysis. That property is a design goal of a suite this revision does not specify completely and registers Provisional (Sections 6.2.3 and 16.7); no deployment obtains it today. A deployment concerned with harvest-now-decrypt-later capture should note further that the optional end-to-end payload protection of Section 9.4 is independent of the transport suite and, as instantiated by HPKE {{RFC9180}} over a classical KEM, offers no post-quantum protection of content either.

## Sender-Side Trust Binding (Open)

Two related weaknesses in the sender-authentication path are acknowledged and targeted for a future revision. They are the two entries in Section 17 with security rather than interoperability consequences, and they are restated here because a reader of the Security Considerations should not have to reach Section 17 to find them.

- The Noise prologue (Section 6.4) binds the recipient's key material (the responder MAPKEY and the recipient's trust anchor) but not the receiver's lookup of the sender's MAPKEY set in Section 6.3. A resolver-substitution adversary positioned against the receiver's view of the sender domain's keys could present a sender key of its choosing, which is precisely the impersonation MAP exists to prevent. The sender-side lookup is validated (Section 6.3) but is not yet cryptographically bound into the handshake. A future revision will extend the binding to the sender side, for example by having the initiator commit to a digest of its own MAPKEY set and trust anchor and mixing it into the transcript.
- The Section 6.3 sender-key lookup is reachable before the sender is authenticated and is keyed on the attacker-chosen `sender_domain`. Under `trust=transparency` this can drive an outbound inclusion-proof fetch per attacker-named domain, an amplification vector that per-sender-domain rate limits (Section 11.3) cannot bound because the name is free-form at that point. Mitigations under consideration include caching lookups aggressively, bounding concurrent outbound proof fetches, and deferring the lookup until after proof-of-work.

## Key Rotation

Keys SHOULD be rotated every 30 to 90 days. Overlap windows are achieved by publishing multiple MAPKEY records with distinct `keyid` values during a rotation period. A retired `keyid` MUST NOT be reused for new traffic but MAY continue to verify signatures on envelopes received before the rotation.

## Replay

Within a session, Noise transport encryption provides per-packet replay protection. Across sessions, application-layer `envelope_id` deduplication prevents an attacker from re-submitting captured envelopes. Receivers MUST maintain the dedupe cache for the envelope TTL plus 24 hours.

## DoS

MAP aims for cost asymmetries that favor the receiver. Where the current design achieves that:

- Connection establishment up to and including TCP SYN-ACK is stateless on the receiver where SYN cookies are enabled, which is the operating-system default on common platforms but is not a property MAP itself provides.
- Preamble processing is bounded to a fixed buffer per connection and lets a responder discard an unusable connection before any key-agreement operation (Section 5.3).

Where it does not yet:

- Processing Noise IK message 1 commits a handshake state and two key-agreement operations per connection, so it is not stateless. The preamble narrows which connections reach that point but does not make reaching it free.
- Proof-of-work imposes the same cost on the receiver as on the sender and so does not currently shift cost to the sender at all (Section 11.1).
- Resumption tickets are intended to shift state to the client but do not work as specified (Sections 6.5 and 17).

A future revision MAY introduce stateless retry tokens analogous to QUIC's Retry mechanism, which would address the first of these.

## Side Channels

Implementations SHOULD use constant-time primitives for cryptographic operations. Timing variation in CBOR parsing, signature verification, and key lookup can expose sensitive information; implementations SHOULD use formally verified or audited libraries for these operations where available.

# Operational Considerations

## Key Management

Domains operating MAP-SRV at scale SHOULD store static keys in HSMs or kernel keyrings. Multiple endpoints behind a load balancer MAY share a static key (with appropriate access controls) or each endpoint MAY publish its own MAPKEY record (with corresponding SVCB advertisements).

## Anycast and Load Balancing

Anycast deployments are supported. Two strategies:

1. **Shared key**: All anycast nodes hold the same static private key. Simpler operationally but increases key-compromise blast radius.
2. **Per-node key**: Each node has a distinct key. The MAP-CLT picks an endpoint via SVCB; once connected, the session is sticky for its lifetime. Requires careful coordination of session state and resumption tickets if the load balancer rebalances.

Either strategy is conformant.

## Observability

Implementations SHOULD log:

- Envelope `msg_id`, sender domain, recipient count, outcome.
- Handshake outcomes including DNSSEC validation results.
- PoW verification time and acceptance rate.
- Resumption ticket usage rates.

Implementations MUST NOT log payload contents by default. Operators MAY enable content logging only under explicit policy with legal authorization.

## Implementation Language

The transport, parsing, and cryptographic code paths in a MAP implementation handle untrusted, network-supplied input. Implementations SHOULD be written in memory-safe languages, or use memory-safe abstractions over those code paths, to reduce the attack surface against malformed inputs.

## Capacity Planning

No MAP implementation exists to measure, so this section gives the shape of the cost rather than a throughput figure.

The dominant per-connection costs are, in order: proof-of-work verification when it is required, DNSSEC validation of the sender domain's records, and the handshake's key-agreement operations. The first dominates by a wide margin and sets the ceiling. At the minimum parameters of Section 11.1 a verification occupies one core for on the order of 50 to 150 milliseconds, so a 16-core server that verifies proof-of-work on every envelope sustains on the order of 100 to 300 envelopes per second and no more, whatever else it does. This is a consequence of the symmetric-cost defect in Section 11.1, and it is the reason a MAP-SRV expecting volume should require receiver-issued tokens (Section 11.2) rather than proof-of-work.

With proof-of-work disabled, the per-connection cost is a DNS lookup that is cacheable and two key-agreement operations that are not, and throughput becomes a function of DNS cache behaviour rather than of cryptography. Cache DNSSEC validations aggressively: a validated MAPKEY RRset is reusable for its TTL across every sender in that domain. Amortizing a handshake across many envelopes on one session is the largest available saving and is available today; session resumption is not (Section 6.5).

# IANA Considerations

This document requests the following IANA actions.

## Service Name and Port

| Service Name | Transport | Port | Description |
|--------------|-----------|------|-------------|
| `map` | tcp | TBD | Modern Asynchronous Mail Protocol |

The suggested port is in the user range; selection is deferred to IANA assignment.

## SVCB Service Parameters

MAP runs Noise directly over TCP and does not use the TLS `alpn` SvcParamKey. This document registers two SvcParamKeys for MAP SVCB records: `mapver` (the MAP protocol version) and `keyid` (the expected MAPKEY record version at the target). Each takes a character-string value in presentation format, carried as a single length-prefixed octet string in wire format, and neither is a mandatory key in the sense of {{RFC9460}}, Section 8. Until allocation, deployments use the generic `keyNNNNN` form from the private-use range (Section 4.1).

## DNS RRTYPE

A new DNS RRTYPE, `MAPKEY`, is requested for binding domain identities to static public keys. Until allocation, MAPKEY is published as a TXT record on the `_mapkey.<endpoint>` label.

## Underscore Labels

The following underscore-labeled names are reserved for MAP use:

- `_map` (SVCB service discovery)
- `_map._tcp` (SRV service discovery)
- `_mapkey` (MAPKEY records, TXT bootstrap)
- `_map-sts` (MAP-STS policy records)

## MAP Frame Types Registry

A new "MAP Frame Types" registry is established with initial entries:

| Code | Name | Reference |
|------|------|-----------|
| 0x01 | CLIENT_HELLO | This document |
| 0x02 | SERVER_POLICY | This document |
| 0x03 | ENVELOPE_SUBMIT | This document |
| 0x04 | PAYLOAD_CHUNK | This document |
| 0x05 | DELIVERY_RESULT | This document |
| 0x06 | PING | This document |
| 0x07 | PONG | This document |
| 0x08 | CLOSE | This document |

Codes 0x00 and 0x09 through 0xFF are reserved for future allocation under IETF Review.

## MAP Error Codes Registry

A new "MAP Error Codes" registry is established with initial entries:

| Code | Name | Description |
|------|------|-------------|
| 1 | PROTOCOL_ERROR | Generic protocol violation |
| 2 | FRAMING_ERROR | Frame structure or sequence error |
| 3 | BINDING_FAILURE | Prologue binding mismatch |
| 4 | SENDER_KEY_UNAUTHORIZED | Initiator static key not in sender MAPKEY set |
| 5 | DNSSEC_FAILURE | DNSSEC validation failed |
| 6 | POLICY_FAILURE | MAP-STS policy not satisfied |
| 7 | POW_INSUFFICIENT | Proof-of-work failed or absent |
| 8 | TOKEN_INVALID | Required token missing or invalid |
| 9 | INTEGRITY_FAILURE | Payload hash mismatch |
| 10 | QUOTA_EXCEEDED | Sender exceeded receiver quota |
| 11 | TICKET_INVALID | Resumption ticket unrecognized or expired |
| 12 | INTERNAL_ERROR | Server-side error |
| 13 | SUITE_UNSUPPORTED | Requested cipher suite not supported |
| 14 | DOWNGRADE_DETECTED | Suite or binding downgrade detected |
| 15 | TRANSPARENCY_PROOF_FAILURE | Transparency-log inclusion or consistency proof failed |
| 16 | HOP_LIMIT_EXCEEDED | Envelope exceeded the maximum hop count or size |
| 17 | SIG_ALG_INVALID | Signature algorithm mismatched with MAPKEY or unsupported |
| 18 | SENDER_DOMAIN_MISMATCH | Envelope `sender_domain` differs from the authenticated session identity |

Codes in this registry serve two distinct purposes. A code reported in a CLOSE frame or a DELIVERY_RESULT is transmitted to the peer. A code naming a condition that arises before transport keys exist is recorded locally only and is never transmitted, for the reason given in Section 5.4; `BINDING_FAILURE`, `SUITE_UNSUPPORTED`, `DOWNGRADE_DETECTED`, `TICKET_INVALID`, and `TRANSPARENCY_PROOF_FAILURE` fall in this second group. Registrations SHOULD state which applies.

## MAP Cipher Suites Registry

A new "MAP Cipher Suites" registry is established. Each entry defines a complete, non-negotiable set of primitives (Section 6.2). New entries are added under IETF Review. Identifiers are case-sensitive octet strings and appear verbatim in MAP-STS, MAPKEY, the preamble, and the Noise prologue.

| Identifier | Status | Reference |
|------------|--------|-----------|
| MAP-SUITE-1 | Mandatory-to-implement | This document |
| MAP-SUITE-FIPS | Provisional | This document |
| MAP-SUITE-PQ | Provisional | This document |

Status values are `Mandatory-to-implement`, `Optional`, `Provisional`, and `Deprecated`. `Provisional` marks an identifier that is reserved and whose primitive choices are recorded, but whose construction is not yet specified in sufficient detail to implement interoperably; a Provisional suite MUST NOT be advertised in a MAP-STS `suites` field (Sections 6.2 and 6.2.3).

## MAP Trust Modes Registry

A new "MAP Trust Modes" registry is established for values of the MAP-STS `trust` field (Section 4). New entries are added under Specification Required.

| Value | Description | Reference |
|-------|-------------|-----------|
| dnssec | Key binding via DNSSEC | This document |
| transparency | Key binding via a public transparency log | This document |
| bootstrap | Key binding via the HTTPS/JWS bootstrap channel | This document |

## Media Type

This document requests registration of one media type in the "Media Types" registry, for carrying a MAP delivery status notification as a MIME payload (Section 10.2).

| Field | Value |
|-------|-------|
| Type name | `application` |
| Subtype name | `map-dsn+cbor` |
| Required parameters | None |
| Optional parameters | None |
| Encoding considerations | binary |
| Security considerations | Section 14 of this document |
| Interoperability considerations | The body is a CBOR `DSN` structure (Section 10.2) encoded under MDE. |
| Published specification | This document |
| Applications that use this media type | MAP implementations |
| Fragment identifier considerations | None |
| Deprecated alias names | None |
| Magic number(s) | None |
| File extension(s) | None |
| Macintosh file type code(s) | None |
| Person and email address to contact | The author of this document |
| Intended usage | COMMON |
| Restrictions on usage | None |
| Author / Change controller | IETF |

# Open Issues

This section records defects and unfinished work known at the time of publication. It exists so that a reviewer or implementer is not left to rediscover them, and it is to be removed before publication as an RFC.

## Interoperability

- **`MAP-SUITE-FIPS` and `MAP-SUITE-PQ` are not implementable.** Section 6.2.3 enumerates what each omits. Both are registered Provisional and MUST NOT be advertised until a revision completes them, which leaves `MAP-SUITE-1` as the only suite in practice and, for now, makes the suite-agility machinery of Sections 6.2 and 6.2.1 untested by a second suite.
- **Prologue inputs cannot be reconciled across caches.** Every prologue element except the selected suite is derived from published records that an initiator may hold in cache for as long as `max_age`, and nothing on the wire tells the responder which version the initiator used, so any change to the recipient's `suites` field, DS RRset, or responder MAPKEY fails handshakes until caches drain. Section 6.4 gives operators a transition procedure, but a procedure is not a mechanism. The candidate fix is to carry the initiator's view, or a digest of it, in the preamble so the responder can select a matching prologue; this has to be done without letting an attacker steer the responder toward a stale anchor.
- **Transparency-mode checkpoint agreement is unspecified.** A particular case of the previous item, and the one that blocks `trust=transparency` outright: both endpoints must hash the same signed log checkpoint, and log checkpoints advance continuously, so a responder cannot know which one an initiator verified against. Treat `trust=transparency` as provisional until this is resolved.
- **Transparency mode proves only key bindings.** Inclusion proofs cover MAPKEY records. Nothing proves the MAP-STS policy itself, and since `trust=transparency` is discovered from MAP-STS, an attacker who strips the record drops a client to the Section 4.4 default, where a domain without a signed delegation fails MAP closed and `smtp_fallback=yes` permits SMTP instead. This is a downgrade to SMTP rather than a break of MAP, but it undercuts the claim in Section 6.2.1 that the advertisement cannot be forged.
- **The DNSSEC trust anchor is brittle by construction.** Section 6.4 now defines it unambiguously as a hash over the DS RRset, but binding it at all means a KSK rollover invalidates cached anchors, which is the general problem above in its sharpest form.
- **The zone cut the DNSSEC anchor is taken at cannot be located through a stub resolver.** Section 6.4 defines the anchor over the DS RRset of the closest enclosing zone cut, and a validating stub cannot in general discover where that cut is. An implementation must run a full validating resolver or probe for DS records and infer the cut, and two implementations that infer differently compute different anchors and fail to interoperate. A revision should either pin the anchor to a name that requires no inference, such as the recipient domain itself, or specify the probing procedure exactly.
- **`MAP-SUITE-1` fixes the hash for the prologue but not for a cross-suite verifier.** `trust_anchor_digest` and `mapkey_digest` use the selected suite's hash (Section 6.4), so the same published records yield different digests under different suites. This is harmless while one suite exists and becomes a source of duplicated work when a second is completed; a revision should consider fixing these two digests to BLAKE3, as `msg_id` and `envelope_id` already are.

## Security

- **Sender-side trust binding is incomplete**, and **the sender-key lookup is an amplification vector**. Both are described in Section 14.5.
- **No From-header alignment rule.** MAP authenticates the sending domain, and Section 9.1 now requires the envelope's `sender_domain` to equal the authenticated session identity, but nothing constrains the relationship between those and the payload's `From:` header. A domain with valid keys can still assert an unrelated `From:`, which is the abuse DMARC alignment exists to prevent. A revision needs to define an alignment rule and a policy field governing strictness.
- **Proof-of-work imposes cost symmetrically.** It does cost a sender, but it costs the receiver the same, so it produces none of the asymmetry that makes proof-of-work worth doing, and it caps receiver throughput at the rate the receiver can verify (Sections 11.1 and 15.5). Having no difficulty target or search nonce, it is also not a search: the sender evaluates one deterministic function rather than looking for a solution, so the cost cannot be tuned to a sender's reputation. The mechanism needs replacing rather than reparameterizing, most likely with a puzzle whose verification is cheap relative to its solution.

## Incomplete Mechanisms

- **Session resumption does not work,** for three independent reasons. The ticket carries the pre-shared key sealed under a server-internal key, so the MAP-CLT cannot recover the key it must supply as the `psk2` input. The responder cannot learn in time that resumption is being attempted: the Noise protocol name differs between `IK` and `IKpsk2` and is mixed into the handshake hash before the first message, but the preamble carries no resumption indicator and CLIENT_HELLO arrives only after the handshake (Sections 5.3, 6.5, 8.1). And `IKpsk2` costs the same round trips and key-agreement operations as plain `IK`, so even a corrected version would save less than Section 6.5 implies; the real saving available is amortizing one handshake across many envelopes, which needs no tickets. Being reworked or removed. If a replacement is defined, the resumption indicator belongs in the preamble, where it can steer the responder's choice of protocol name without carrying any authorization of its own.
- **Key revocation is out of scope**, so recovery from a compromised key is bounded below by DNS TTLs and by `max_age` (Section 14.1).
- **No MAP-RPT reporting mechanism**, so `mode=testing` has nowhere to send failure reports except SMTP TLS Reporting (Section 12.2).
- **No test vectors.** The four constructions most likely to diverge between implementations are `msg_id` canonicalization (Section 9.2), address canonicalization for internationalized domains (Section 9.1), the prologue encoding (Section 6.4), and the hop signature input (Section 9.5). A revision should carry vectors for each.
- **No policy field for declining encrypted payloads.** A recipient that requires content scanning cannot say so to a sender (Sections 9.4 and 13), so it must accept the transfer and then reject the message locally. The field is straightforward to define and was deferred only for scope.
- **The abbreviation MDE is a placeholder.** Section 2 defines MAP's deterministic encoding locally, against {{RFC8949}}, Section 4.2.1, because the CBOR Common Deterministic Encoding profile (draft-ietf-cbor-cde) that would otherwise be the natural normative reference is not yet published. The two are intended to coincide, and a revision should replace MDE with a reference to CDE once it can.

--- back

# State Machine (Informative)

```
CLIENT                                         SERVER
  | discover SVCB / MAPKEY (trust anchor valid)  |
  |--------------------------------------------->|
  |    TCP SYN / SYN-ACK / ACK                   |
  |<-------------------------------------------->|
  | preamble (version, suite, responder keyid)   |
  |--------------------------------------------->|
  |    Noise IK message 1 (-> e, es, s, ss)      |
  |--------------------------------------------->|
  |    Noise IK message 2 (<- e, ee, se)         |
  |<---------------------------------------------|
  | (prologue: suite + trust anchor, pre-msg1)  |
  |    CLIENT_HELLO                              |
  |--------------------------------------------->|
  |    SERVER_POLICY  (credit grant, tickets)    |
  |<---------------------------------------------|
  |    ENVELOPE_SUBMIT                           |
  |--------------------------------------------->|
  |    PAYLOAD_CHUNK [chunk_index 0..n, final]   |
  |--------------------------------------------->|
  |    DELIVERY_RESULT                           |
  |<---------------------------------------------|
  |    (loop: more ENVELOPE_SUBMIT)              |
  |    ...                                       |
  |    CLOSE                                     |
  |--------------------------------------------->|
```

# CDDL for MAP Envelope (v1)

The signed fields are factored into a group so that the envelope, the
signature input, and `envelope_id` cannot drift apart. Field order is
immaterial, since MDE sorts map keys.

```cddl
envelope-signed-fields = (
  version:        1,
  from:           tstr,            ; canonicalized, Section 9.1
  sender_domain:  tstr,
  to:             [ +tstr ],       ; sorted, unique; Section 9.1
  msg_id:         bstr .size 32,   ; 32 octets, BLAKE3
  payload_size:   uint,
  ttl:            uint,
  created_at:     uint,
  policies:       Policies
)

Envelope = {
  envelope-signed-fields,
  anti_abuse:     AntiAbuse,
  hops:           [ +Hop ],
  sig:            Sig
}

; envelope_id is BLAKE3 over the MDE encoding of this (Section 10.4),
; and this is the second element of EnvelopeSigInput.
SignedEnvelope = { envelope-signed-fields }

AntiAbuse = {
  ? pow:   Pow,
  ? token: bstr
}

PowParams = (
  alg:        "argon2id",
  mem_kib:    uint .ge 65536,
  iters:      uint .ge 3,
  lanes:      uint .ge 4,
  challenge:  bstr             ; server-supplied, freshness-bound
)

PowChallenge = { PowParams }         ; in SERVER_POLICY; no digest
Pow = { PowParams, digest: bstr .size 32 }    ; in the envelope; see Section 11.1

Policies = {
  ? dsn:          bool,
  ? disposition:  bool,
  ? sensitivity:  tstr,
  ? require_mta_attestation: bool
}

hop-signed-fields = (
  domain:   tstr,
  t:        uint,
  keyref:   tstr,
  ? flags:  [ * tstr ]
)

Hop = {
  hop-signed-fields,
  sig:      bstr               ; over HopSigInput, Section 9.5
}

SignedHop = { hop-signed-fields }

Sig = {
  alg:    tstr,          ; "ed25519" / "ecdsa-p384" / "ml-dsa-65" (per the signing key's suite)
  keyref: tstr,          ; resolved against the envelope's own sender_domain
  value:  bstr           ; over EnvelopeSigInput, Section 9.6
}
```

The signed inputs are MDE arrays whose first element is a context label (Section 9.7). The structure being signed is embedded directly as a map, not wrapped in a byte string:

```cddl
EnvelopeSigInput = [ "MAP/1 envelope", SignedEnvelope ]

HopSigInput = [
  "MAP/1 hop",
  SignedHop,
  bstr,                  ; envelope_id, 32 octets
  bstr                   ; BLAKE3 over MDE of hops[0..i-1], 32 octets
]

DSNSigInput = [ "MAP/1 dsn", SignedDSN ]
```

# Example Zone Records

These records load without error in a conventional authoritative server. The SVCB
parameters use the generic private-use form described in Section 4.1, since
`mapver` and `keyid` are not yet allocated; each TXT value is a single
character-string per Section 4.2.3.

```
; SVCB service discovery.
; key65280 = mapver, key65281 = keyid, pending IANA allocation.
_map.example.com.         3600 IN SVCB 1 map1.example.com. (
                                  port=7654
                                  key65280="1"
                                  key65281="2025-10-srv" )

; SRV fallback
_map._tcp.example.com.    3600 IN SRV  1 1 7654 map1.example.com.

; Server static key (X25519, for Noise transport)
_mapkey.map1.example.com.  300 IN TXT "v=1; pk=BASE64URL...; alg=x25519; keyid=2025-10-srv; usage=server"

; Client static key (X25519, for outbound Noise)
_mapkey.example.com.       300 IN TXT "v=1; pk=BASE64URL...; alg=x25519; keyid=2025-10-clt; usage=client"

; Envelope and DSN signing key (Ed25519)
_mapkey.example.com.       300 IN TXT "v=1; pk=BASE64URL...; alg=ed25519; keyid=2025-10-sig; usage=signing"

; Policy. `suites` carries registered identifiers verbatim (Section 6.2);
; MAP-SUITE-1 is the only suite this revision specifies completely.
_map-sts.example.com.      300 IN TXT "v=MAP-STS; mode=enforce; endpoint=map1.example.com; trust=dnssec; dnssec=strict; suites=MAP-SUITE-1; pow=argon2id:mem=65536:iters=3:lanes=4; token=optional; max_age=604800; smtp_fallback=no"
```

# Changes Since draft-meyer-map-00

- Introduced named cipher suites (Section 6.2): `MAP-SUITE-1` (classical, mandatory-to-implement, stock Noise `Noise_IK_25519_ChaChaPoly_BLAKE2s`), `MAP-SUITE-FIPS` (a MAP-defined profile using P-384 ECDH, AES-256-GCM, and SHA-384), and `MAP-SUITE-PQ` (a MAP-defined hybrid post-quantum profile). `MAP-SUITE-FIPS` and `MAP-SUITE-PQ` are MAP-defined profiles because Noise's standard key agreement is only Curve25519 or Curve448. Suites are advertised under the recipient's trust anchor and selected out of band; there is no in-band negotiation.
- Added the post-quantum handshake construction (Section 6.2.2): a hybrid X25519 + ML-KEM-768 key agreement mixed into the Noise handshake, with ML-DSA-65 signatures.
- Moved channel binding into the Noise handshake prologue (Section 6.4), so a substituted key or a stripped or reordered suite list fails the handshake itself rather than being caught after the fact. Replaced the unimplementable DS-chain digest with a binding over the stable DNSSEC anchor (the DS/KSK that validates the MAPKEY RRset).
- Added a transparency-log trust mode (Section 4.5) as an alternative to DNSSEC for key binding, with Key Transparency and Sigstore as reference instantiations, and consolidated trust selection into a single MAP-STS `trust` field (`dnssec` / `transparency` / `bootstrap`). Added MAPKEY `suite` and `log` parameters and the MAP-STS `suites` field.
- Made the envelope, DSN, and hop signature algorithm suite-dependent (Section 9.6), and excluded the mutable `hops` chain and per-connection `anti_abuse` data from the origin signature so forwarding and deferred retries no longer invalidate it.
- Keyed delivery deduplication on a new `envelope_id` (Section 10.4) rather than the payload `msg_id`, so distinct envelopes sharing a payload (for example, BCC fan-out) are no longer conflated; fixed `msg_id` as suite-invariant BLAKE3 (Section 9.2).
- Added a hop-count limit with the `HOP_LIMIT_EXCEEDED` error, registered the `mapver` and `keyid` SVCB SvcParamKeys (MAP does not use the TLS `alpn` key), and added error codes `SUITE_UNSUPPORTED`, `DOWNGRADE_DETECTED`, and `TRANSPARENCY_PROOF_FAILURE`, plus IANA registries for MAP Cipher Suites and MAP Trust Modes.
- Expanded the Security Considerations to cover transparency-log equivocation and cryptographic-agility downgrade resistance.
- Specified TXT character-string concatenation and field parsing for MAPKEY and MAP-STS (Section 4.2.3), which was previously left implicit, and corrected the example records throughout so they load in a conventional authoritative server: each TXT value is a single character-string, and SVCB examples use the generic private-use `keyNNNNN` form until `mapver` and `keyid` are allocated (Sections 4.1 and 16.2).
- Added a subsection explaining why MAPKEY is not expressed as a DANE TLSA record (Section 4.2.4).
- Fixed the suite identifier namespace: MAP-STS `suites` and the MAPKEY `suite` parameter now carry registered identifiers verbatim and case-sensitively, rather than abbreviated forms that could not be reconciled with the `advertised_suites` prologue element (Sections 4.3, 6.2, 6.4, 16.7).
- Defined the signature inputs. Each is now an MDE array led by a context label, so the envelope, hop, and DSN signatures made by one `signing` key cannot be confused with one another, and the hop input's field boundaries are unambiguous (Sections 9.5, 9.6, 9.7, 10.2). The DSN signature input was previously undefined. Corrected the hop chain to append rather than prepend, which the preceding-chain digest already assumed.
- Keyed DELIVERY_RESULT on `envelope_id` rather than `msg_id`, which was ambiguous once dedup moved to `envelope_id`, since blind-carbon-copy fan-out gives two envelopes one `msg_id`; specified that a payload is transferred at most once per session (Sections 7.3, 8.5).
- Required the envelope's `sender_domain` to equal the session's authenticated sender domain, with the new `SENDER_DOMAIN_MISMATCH` code, and fixed the signing key's resolution to the envelope's own `sender_domain` (Sections 9.1, 9.6, 16.6).
- Added `MIME-Version`, `Content-Type`, `Content-Transfer-Encoding`, `Sender`, and `Reply-To` to the fixed `msg_id` header set. Since the origin signature covers no other function of the payload, their omission left a relay able to alter a signed message's MIME framing and reply identity undetectably. This changes `msg_id` values relative to -00 (Section 9.2).
- Defined address canonicalization, which was referred to but never specified although recipient matching and `envelope_id` depend on it, and cited {{RFC6532}} for internationalized addresses in place of {{RFC5322}}, which is ASCII-only (Section 9.1).
- Specified the Argon2id invocation completely: version, password, salt, tag length, and the requirement that a verifier use its own issued parameters. `Argon2id(challenge || envelope_id)` left the RFC 9106 inputs unstated. Split `Pow` into `PowParams`, `PowChallenge`, and `Pow`, since SERVER_POLICY reused a structure whose `digest` field a server cannot populate (Sections 8.2, 11.1).
- Stated how handshake-phase failures are reported: they are not, because every frame including CLOSE is a Noise transport message. Removed the requirement to distinguish `BINDING_FAILURE` from `DOWNGRADE_DETECTED`, which a responder observing an AEAD failure cannot do (Sections 5.4, 6.2.1, 6.4, 16.6).
- Defined `trust_anchor_digest` for `trust=dnssec` as a hash over the whole DS RRset, canonically ordered, rather than over "the DS record", which had no selection rule for the multi-record RRsets that occur in practice; defined the `dnssec=none` case; and documented the cache-divergence problem the prologue design creates (Section 6.4).
- Specified the MAPKEY query names, which were previously shown only in the appendix examples, and made the DNSSEC validation requirement in Section 4.1 conditional on the trust mode, since it contradicted `trust=transparency` and `trust=bootstrap`.
- Defined the `Ticket` structure, referenced by SERVER_POLICY but never declared, and gave the CBOR DSN a MIME framing (`application/map-dsn+cbor`, registered in Section 16.9), without which a DSN could not travel as a MAP payload.
- Reconciled the envelope size ceiling with the hop limit and with `max_envelope_size`, bounded the preamble and the PING echo, fixed the reassembly check to compare against the canonicalized payload rather than the received octets, and gave `created_at` a numeric skew bound (Sections 5.3, 7.3, 8.6, 10.3).
- Anchored `trust=bootstrap` on the recipient domain rather than the service endpoint (Section 4.4). The bootstrap document is now fetched from the recipient domain and its certificate must authenticate the recipient domain, and the JWS payload must name the recipient domain as its subject. Anchoring on the endpoint was unsound: in bootstrap mode the endpoint is learned from unsigned DNS, so an attacker who substituted it could serve a document from a host for which it legitimately held a Web PKI certificate and install MAPKEYs of its choosing while passing every check.
- Required the transparency-mode log identity to come from local configuration rather than from the record under validation, and required the inclusion proof to bind the recipient domain, the `keyid`, and the public key (Section 4.5). Previously the `log` parameter was attacker-suppliable and the proof was required only to show that a binding was present in some log, not that it was a binding for the recipient domain.
- Required receivers to reject CBOR that is not deterministically encoded, and to reject maps carrying a duplicate key (Section 2). Every hash, signature, and equality comparison in MAP is defined over a deterministic encoding, and without this rule two encodings of one envelope could yield two `envelope_id` values and defeat the deduplication that Sections 10.4 and 14.7 rely on.
- Renamed the deterministic-encoding abbreviation from CDE to MDE (Section 2). CDE is the established name of the CBOR Common Deterministic Encoding profile (draft-ietf-cbor-cde), a separate and still unpublished document, and reusing it for a locally defined profile invited confusion.
- Fixed the frame size limit, which was unsatisfiable. {{NOISE}}, Section 3, caps a Noise message at 65535 octets and a transport message spends 16 on the authentication tag, so a frame carrying a 65535-octet envelope could not be sent. Section 5.3 now states that one frame is one Noise transport message, that transport messages carry the same two-octet length prefix as the handshake messages, and that a frame's encoding must not exceed 65519 octets; the envelope ceiling is 65000 octets accordingly (Section 7.3).
- Required `to` to be sorted bytewise and free of duplicates, and rejected envelopes that violate this (Section 9.1). Since `to` is covered by `envelope_id`, an unordered array gave one logical envelope as many identifiers as permutations of its recipients.
- Pinned the order of operations in domain canonicalization and removed the locale-dependent "lowercased" instruction (Section 9.1), since the result is hashed into `envelope_id`.
- Corrected two overclaims in the Security Considerations. Section 14.2 previously said the prologue binding limits a DNSSEC trust-anchor compromise to colluding resolvers; it does not, because an attacker holding the zone's key substitutes the endpoint as well and both endpoints then compute identical prologues. Section 14.4 previously said a detected downgrade aborts the session with `DOWNGRADE_DETECTED`, which Sections 5.4 and 6.2.1 had already established no responder can determine or transmit. Both sections now also state that `mapkey_digest` is largely redundant with Noise IK's own responder-key authentication, and that the load-bearing prologue elements are the advertised suite list, the trust mode, and the trust anchor.
- Added the third reason session resumption does not work: the responder cannot learn that `IKpsk2` rather than `IK` is in use before it must process the first handshake message, because the protocol name is mixed into the handshake hash and no resumption indicator reaches it in time (Sections 6.5, 17.3).
- Completed the Argon2id parameter set with the 4-lane count that {{RFC9106}}, Section 4, includes in the recommendation this document cites, and corrected "kibioctets" to the kibibytes that RFC 9106 actually specifies (Section 11.1).
- Defined the internal syntax of the MAP-STS `pow` value, stated that it is advisory and that the parameters a MAP-SRV verifies against are the ones it issues, and specified multi-record handling at `_map-sts.<domain>` following MTA-STS (Section 4.3).
- Specified the `type` range and the placement of `credit` increments, and replaced the flow-control reference to "unacknowledged" bytes, which contradicted the cumulative-increment semantics defined two bullets above it (Sections 7.1, 7.2).
- Required a DELIVERY_RESULT for every ENVELOPE_SUBMIT processed rather than only for accepted ones (Section 8.5), separated the sender's recommended `ttl` default from the receiver's cap (Section 10.3), replaced the unsatisfiable privacy requirement to decline encrypted payloads with a statement of the gap (Section 13), and replaced "negotiated" with "selected" throughout, since nothing in MAP is negotiated.
- Removed the `Appendix N:` prefixes from the back-matter headings, which the renderer supplies, and the bold markup from the BCP 14 keywords, which is not how RFC keywords are expressed and rendered as `*MUST*` in the text output.
- Added Section 17 entries for the zone cut the DNSSEC anchor is taken at, which a validating stub cannot locate; the suite-dependence of the prologue digests; the missing policy field for declining encrypted payloads; and the MDE placeholder.
- Marked `MAP-SUITE-FIPS` and `MAP-SUITE-PQ` Provisional and added Section 6.2.3 enumerating what each omits: for the FIPS profile, the P-384 public-key length and encoding that Noise's DHLEN assumption does not accommodate and the handling of a 48-octet HASHLEN that Noise does not define; for the PQ profile, where the ML-KEM encapsulation sits in the message flow, how the two shared secrets combine, and how a hybrid key is encoded in one MAPKEY.
- Added Section 17 collecting all known defects and unfinished work, and corrected the claims that conflicted with them: the proof-of-work cost figure in Section 11.1, the throughput estimate in Section 15.5, and the cost-asymmetry and stateless-handshake claims in Sections 14.1 and 14.8.
- Added the missing normative references for base64url ({{RFC4648}}), Web PKI certificate path validation in bootstrap mode ({{RFC5280}}), and internationalized email addresses ({{RFC6532}}). Removed the `workgroup` header, since DISPATCH is not a working group and this is an individual submission.
- Corrected reference classification and completeness: the Noise Protocol Framework, RFC 5322, RFC 2782, and RFC 6376 are normative rather than informative, since the handshake, address canonicalization, SRV fallback, and `msg_id` canonicalization depend on them; MLS is normative alongside HPKE. Added the previously missing references for Argon2id (RFC 9106), BLAKE2s (RFC 7693), BLAKE3, JWS (RFC 7515), well-known URIs (RFC 8615), Enhanced Mail System Status Codes (RFC 3463), IDNA (RFC 5890, RFC 5891), MIME (RFC 2045, RFC 2046), and the FIPS and NIST SP documents underpinning `MAP-SUITE-FIPS`. Cited the DNSSEC RFCs and the DANE RFCs, which were listed but unreferenced.

# Acknowledgments

Initial design work on this protocol began in October 2025; the -00 revision was the first public draft.

The cryptographic design of MAP draws on the Noise Protocol Framework by Trevor Perrin and the operational lessons of WireGuard by Jason A. Donenfeld. Authentication and policy mechanisms build on the foundation laid by SPF, DKIM, DMARC, MTA-STS, and SMTP TLS Reporting working groups over more than two decades.
