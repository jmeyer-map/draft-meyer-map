---
title: "MAP: A Modern Asynchronous Mail Protocol"
abbrev: MAP
docname: draft-meyer-map-00
category: std
ipr: trust200902
area: ART
workgroup: DISPATCH
keyword:
  - email
  - mail
  - MTA
  - SMTP
  - Noise
  - DNSSEC
  - authentication
  - MAP

author:
  - ins: J. Meyer
    name: John Meyer
    email: jmeyer@sagosec.com

date: 2026-05-13

normative:
  RFC2119:
  RFC8174:
  RFC4033:
  RFC4034:
  RFC4035:
  RFC8949:
  RFC9460:
  RFC9180:

informative:
  RFC2782:
  RFC5321:
  RFC5322:
  RFC6376:
  RFC6409:
  RFC6698:
  RFC7208:
  RFC7489:
  RFC7671:
  RFC8460:
  RFC8461:
  RFC9000:
  RFC9420:
  NOISE:
    target: https://noiseprotocol.org/noise.html
    title: The Noise Protocol Framework
    author:
      - ins: T. Perrin
    date: 2018-07-11
  WIREGUARD:
    target: https://www.wireguard.com/papers/wireguard.pdf
    title: "WireGuard: Next Generation Kernel Network Tunnel"
    author:
      - ins: J. A. Donenfeld
    date: 2017
---

# Abstract

This document specifies MAP, the Modern Asynchronous Mail Protocol, a federated store-and-forward message transfer protocol intended to coexist with, and over time replace, the Simple Mail Transfer Protocol (SMTP). MAP provides mandatory mutual authentication between Mail Transfer Agents (MTAs), uses the Domain Name System Security Extensions (DNSSEC) for authenticated service discovery and key binding, and runs a Noise IK cryptographic handshake to establish confidential, integrity-protected, replay-resistant sessions. The design preserves email's federation and store-and-forward properties while integrating anti-abuse primitives, metadata minimization, and optional end-to-end content protection into the protocol itself rather than as bolt-on layers.

# Status of This Memo

This Internet-Draft is submitted in full conformance with the provisions of BCP 78 and BCP 79.

Internet-Drafts are working documents of the Internet Engineering Task Force (IETF). Note that other groups may also distribute working documents as Internet-Drafts. The list of current Internet-Drafts is at https://datatracker.ietf.org/drafts/current/.

Internet-Drafts are draft documents valid for a maximum of six months and may be updated, replaced, or obsoleted by other documents at any time. It is inappropriate to use Internet-Drafts as reference material or to cite them other than as "work in progress."

# Copyright Notice

Copyright (c) 2025 IETF Trust and the persons identified as the document authors. All rights reserved.

This document is subject to BCP 78 and the IETF Trust's Legal Provisions Relating to IETF Documents (https://trustee.ietf.org/license-info) in effect on the date of publication of this document. Please review these documents carefully, as they describe your rights and restrictions with respect to this document.

---

# Introduction

The Simple Mail Transfer Protocol (SMTP) {{RFC5321}} was designed for a cooperative internet. It assumes that any host claiming to send mail for a domain is acting in good faith. Decades of bolt-on mechanisms (SPF {{RFC7208}}, DKIM {{RFC6376}}, DMARC {{RFC7489}}, STARTTLS, MTA-STS {{RFC8461}}, SMTP TLS Reporting {{RFC8460}}) have improved this baseline, but each addresses a specific symptom of the same structural condition: SMTP has no mandatory cryptographic authentication of the transport peer.

MAP takes a different approach. Instead of layering authentication above an unauthenticated transport, MAP makes mutual authentication a property of the transport itself. A MAP session cannot be established without both endpoints proving control of DNSSEC-bound static keys for their respective domains. There is no opportunistic mode, no downgrade path, and no anonymous submission. A receiver that completes a MAP handshake has a cryptographic guarantee about the identity of the sending domain.

MAP draws its cryptographic design from the Noise Protocol Framework {{NOISE}} and the operational lessons of WireGuard {{WIREGUARD}}: a small, fixed set of cryptographic primitives; static keys bound to identities and distributed out-of-band; mutual authentication that is impossible to disable; and a clear separation between the cryptographic core and the application framing built on top.

MAP preserves the properties of SMTP that make email durable infrastructure: federation across administrative boundaries, store-and-forward delivery with delayed retries, asynchronous delivery status notifications, and interoperability across heterogeneous implementations. It changes only what must change to make the transport itself trustworthy.

## Scope and Non-Goals

This document specifies the MTA-to-MTA transfer protocol. Submission by user agents (currently SMTP Submission {{RFC6409}}, JMAP, and similar) and retrieval by user agents (IMAP, POP3, JMAP) are out of scope for this document. Future specifications may define MAP profiles for those roles. Existing submission and retrieval protocols continue to function unchanged.

MAP is an inter-domain protocol. Intra-domain mail handling (queue management, local delivery, content filtering) is implementation-defined and out of scope.

# Conventions and Terminology

The key words "**MUST**", "**MUST NOT**", "**REQUIRED**", "**SHALL**", "**SHALL NOT**", "**SHOULD**", "**SHOULD NOT**", "**RECOMMENDED**", "**NOT RECOMMENDED**", "**MAY**", and "**OPTIONAL**" in this document are to be interpreted as described in BCP 14 {{RFC2119}} {{RFC8174}} when, and only when, they appear in all capitals.

**MAP-SRV (MAP Server)**: An MTA accepting inbound MAP sessions for one or more domains.

**MAP-CLT (MAP Client)**: An MTA initiating outbound MAP sessions on behalf of a sender domain.

**Sender Domain**: The domain on whose behalf a MAP-CLT initiates a session. Identified in CLIENT_HELLO and in envelope attribution.

**Recipient Domain**: The domain serviced by a MAP-SRV.

**MAP Envelope**: A CBOR-encoded structure carrying per-message routing, attribution, anti-abuse proofs, policy hints, hop chain, and signature.

**MAP Payload**: A MIME entity {{RFC5322}}, optionally end-to-end protected, referenced by a `msg_id`.

**MAPKEY**: A DNS record binding a static public key to a domain endpoint, identified by a key identifier and a usage scope.

**MAP-STS**: A DNS-published policy record describing service requirements, anti-abuse parameters, and enforcement mode for a recipient domain.

**msg_id**: A content-addressed identifier computed as `BLAKE3(canonical-payload)`. See Section 9.2.

**CDE**: CBOR Deterministic Encoding as defined in {{RFC8949}}, Section 4.2.1.

# Protocol Overview

A MAP session proceeds in five phases.

1. **Discovery.** The MAP-CLT resolves SVCB or SRV records for the recipient domain to locate a MAP service endpoint, and resolves MAPKEY records to obtain the static public key for that endpoint. All records are validated under DNSSEC.

2. **Transport.** The MAP-CLT opens a TCP connection to the discovered endpoint on the negotiated port.

3. **Handshake.** A Noise IK handshake is performed over the TCP connection. The MAP-CLT's static public key is delivered to the MAP-SRV during the handshake. The MAP-SRV validates this key against MAPKEY records published by the sender domain. The handshake transcript is bound to a digest of the DNSSEC-validated MAPKEY RRset to prevent resolver substitution attacks.

4. **Framing.** Both endpoints exchange MAP control frames over the encrypted Noise channel. The MAP-CLT submits one or more MAP Envelopes. For each envelope, the MAP-SRV either accepts, defers, or rejects per recipient, returning DELIVERY_RESULT frames.

5. **Termination or Reuse.** The session may carry multiple envelope submissions. Either endpoint may issue CLOSE. Servers MAY issue session resumption tickets so subsequent deliveries from the same MAP-CLT skip the full handshake.

# Discovery and DNS Records

## Service Binding

A recipient domain publishes one or more service binding records to advertise MAP availability. SVCB {{RFC9460}} is preferred; SRV {{RFC2782}} is supported for legacy resolvers.

```
_map.example.com. 3600 IN SVCB 1 map1.example.com. (
    alpn="map1"
    port="7654"
    keyid="2025-10"
)
```

If SVCB is unavailable:

```
_map._tcp.example.com. 3600 IN SRV 1 1 7654 map1.example.com.
```

The MAP-CLT **MUST** validate the SVCB or SRV response under DNSSEC. An unsigned or bogus response **MUST** be treated per the recipient domain's MAP-STS policy (Section 4.4).

The `keyid` SVCB parameter, when present, identifies the MAPKEY record version expected at the target.

## MAPKEY Records

MAPKEY binds a static public key to a domain for use in Noise IK handshakes. Until a dedicated RRTYPE is allocated by IANA, MAPKEY is published as a TXT record on a labeled name:

```
_mapkey.map1.example.com. 300 IN TXT
    "v=1; pk=BASE64URL(...); alg=ed25519; keyid=2025-10; usage=server"
```

After RRTYPE allocation, MAPKEY records will be published as:

```
_mapkey.map1.example.com. 300 IN MAPKEY
    v=1 pk=... alg=ed25519 keyid=2025-10 usage=server
```

### MAPKEY Fields

| Field | Description |
|-------|-------------|
| `v` | Version. **MUST** be `1` for this specification. |
| `pk` | Base64url-encoded static public key. |
| `alg` | Key algorithm. `ed25519` for envelope/hop signatures, `x25519` for Noise transport. **MUST** be one of these. |
| `keyid` | Opaque identifier, unique per `(domain, usage)` pair, used to reference the key in transcripts and signatures. |
| `usage` | One of `server`, `client`, `signing`, or `both`. See Section 4.2.2. |

### MAPKEY Usage Scopes

A domain publishes distinct MAPKEY records for distinct uses:

- `server`: X25519 static keys used by a MAP-SRV in the responder role of a Noise IK handshake.
- `client`: X25519 static keys used by a MAP-CLT in the initiator role of a Noise IK handshake. **A recipient domain MUST validate the MAP-CLT's initiator static key against the sender domain's `client` or `both` MAPKEY records.**
- `signing`: Ed25519 keys used for MAP Envelope signatures and DSN signatures.
- `both`: Domains MAY publish a single key valid for both `server` and `client` roles when operating combined inbound and outbound MTAs.

A domain **MUST** publish at least one `signing` key and at least one `server` key to participate in MAP. A domain that sends mail **MUST** also publish at least one `client` key. Multiple keys per usage are permitted to support rotation and load balancing.

## MAP-STS Policy

A recipient domain publishes a MAP-STS record to declare enforcement mode and anti-abuse parameters:

```
_map-sts.example.com. 300 IN TXT
    "v=MAP-STS; mode=enforce; endpoint=map1.example.com;
     pow=argon2id:mem=65536:iters=3:lanes=1;
     token=optional; max_age=604800;
     dnssec=strict; smtp_fallback=no"
```

| Field | Description |
|-------|-------------|
| `v` | Version. **MUST** be `MAP-STS`. |
| `mode` | One of `enforce`, `testing`, `none`. See Section 12.2. |
| `endpoint` | Authoritative MAP-SRV hostname. |
| `pow` | Required proof-of-work parameters. See Section 11.1. |
| `token` | Token requirement: `none`, `optional`, `required`. |
| `max_age` | Policy cache lifetime in seconds. |
| `dnssec` | One of `strict`, `bootstrap`, `none`. See Section 4.4. |
| `smtp_fallback` | One of `yes`, `no`. Whether senders **MAY** fall back to SMTP for this domain. See Section 12. |

## DNSSEC Requirements and Bootstrap

MAP relies on DNSSEC for authenticated discovery and key binding. The dependency is addressed in three modes:

- `dnssec=strict`: All MAP records for this domain **MUST** be DNSSEC-signed. A MAP-CLT that cannot obtain a DNSSEC-validated chain **MUST NOT** establish a session. Implementations **MUST** treat bogus or insecure responses as failure.

- `dnssec=bootstrap`: The recipient domain is not DNSSEC-signed at the zone level, but exposes a signed bootstrap channel over HTTPS at the well-known URL `https://<endpoint>/.well-known/map-bootstrap`. The bootstrap document is a JSON Web Signature (JWS) signed by a key whose certificate chain anchors to the Web PKI. MAP-STS, MAPKEY, and SVCB equivalents are conveyed in the JWS payload. The MAP-CLT **MUST** verify the certificate chain, the JWS signature, and the freshness of the document before using the contained records.

- `dnssec=none`: Discouraged. Only permitted when the recipient explicitly opts out and the MAP-CLT accepts the resulting weaker authentication guarantees. **NOT RECOMMENDED** for production use.

A MAP-CLT **MUST** treat the absence of MAP-STS as `dnssec=strict; smtp_fallback=yes`.

# Transport

## TCP as Mandatory-to-Implement

The mandatory-to-implement transport for MAP is TCP. TCP provides reliable, ordered byte-stream delivery, traverses firewall and NAT configurations universally, and is the natural fit for bulk message transfer. MAP-CLT and MAP-SRV implementations **MUST** support TCP as the transport.

The default TCP port for MAP is TBD (to be assigned by IANA; see Section 16). For development, port 7654 is suggested.

## Future Transports

QUIC {{RFC9000}} and UDP-based transports are out of scope for this version. A future specification **MAY** define MAP over QUIC for environments where 0-RTT resumption and connection migration provide operational benefits. Such bindings would reuse the Noise IK handshake and MAP framing layer unchanged; only the underlying transport differs.

## Noise Channel over TCP

After TCP connection establishment, the MAP-CLT initiates a Noise IK handshake (Section 6) directly over the TCP byte stream. The handshake messages are length-prefixed using two-octet network-order length fields. Once the handshake completes, all subsequent traffic is framed Noise transport messages (Section 7).

# Cryptographic Handshake

## Noise IK Pattern

MAP uses the Noise IK handshake pattern as defined in the Noise Protocol Framework {{NOISE}}. In IK, the initiator (MAP-CLT) knows the responder's (MAP-SRV's) static public key in advance, obtained from DNSSEC-validated MAPKEY records. The initiator's static public key is transmitted to the responder during the handshake.

The full Noise protocol identifier is:

```
Noise_IK_25519_ChaChaPoly_BLAKE2s
```

Implementations **MUST** support this identifier. Other Noise patterns are not used by MAP v1.

## Cryptographic Choices (Mandatory-to-Implement)

| Role | Algorithm |
|------|-----------|
| Diffie-Hellman | X25519 |
| AEAD cipher | ChaCha20-Poly1305 |
| Hash | BLAKE2s |
| Key derivation | HKDF as specified by the Noise framework |
| Envelope and DSN signatures | Ed25519 |
| Payload hash for `msg_id` | BLAKE3 |
| Optional payload encryption | HPKE {{RFC9180}} or MLS {{RFC9420}} |
| Proof-of-work | Argon2id |

Algorithm agility is intentionally limited. A future revision **MAY** introduce new identifiers; mixed-suite negotiation within a single handshake is not supported.

## Sender Static Key Validation

When a MAP-SRV completes the Noise IK handshake, it learns the initiator's static public key. Before accepting any frames, the MAP-SRV **MUST**:

1. Read the sender domain from CLIENT_HELLO (Section 8.1).
2. Resolve the sender domain's MAPKEY records with `usage=client` or `usage=both`.
3. Validate the response under DNSSEC (or accept a bootstrap response per Section 4.4).
4. Verify that the initiator's static public key appears in the validated MAPKEY set.

If validation fails, the MAP-SRV **MUST** issue a CLOSE frame with error code `SENDER_KEY_UNAUTHORIZED` and terminate the connection. A MAP-SRV **MUST NOT** accept envelopes from an unauthenticated sender domain.

## Channel Binding to DNSSEC

To prevent a resolver-substitution attacker from swapping MAPKEY values between the MAP-CLT's resolution and the MAP-SRV's view of its own published records, both endpoints incorporate the DNSSEC chain into the handshake transcript.

The MAP-CLT **MUST** compute:

```
binding = BLAKE2s( DS-chain-digest || MAPKEY-RRset-digest )
```

where `DS-chain-digest` is the BLAKE2s hash of the canonical, concatenated DS records from the root through the recipient's parent zone, and `MAPKEY-RRset-digest` is the BLAKE2s hash of the canonical MAPKEY RRset.

This `binding` value **MUST** be included in the first encrypted payload sent by the initiator after the handshake completes. The MAP-SRV **MUST** independently compute the same value from its own published records and verify equality. Mismatch **MUST** result in CLOSE with `BINDING_FAILURE`.

## Session Resumption

To avoid repeated full handshakes between high-volume MTA pairs, MAP supports PSK-based session resumption.

After a successful handshake, a MAP-SRV **MAY** issue one or more resumption tickets to the MAP-CLT in a SERVER_POLICY frame. Each ticket contains:

- A ticket identifier (opaque to the client).
- A pre-shared key, encrypted under a server-internal ticket-encryption key.
- An expiration timestamp.
- A binding to the original handshake transcript hash.

To resume, the MAP-CLT initiates a Noise IK handshake using the `Noise_IKpsk2_25519_ChaChaPoly_BLAKE2s` pattern, with the ticket's PSK as the psk2 input. The MAP-CLT presents the ticket identifier in its first handshake message. If the MAP-SRV cannot decrypt or validate the ticket, it **MUST** abort and the MAP-CLT **MUST** fall back to a full IK handshake.

Tickets **MUST** have a maximum lifetime of 24 hours. Server-internal ticket-encryption keys **SHOULD** be rotated daily.

# Framing Layer

After the Noise handshake completes, both endpoints exchange MAP frames. Each frame is encrypted with the Noise transport keys.

## Frame Format

Every MAP frame is a CBOR map with the following structure, encoded using CDE:

```cddl
Frame = {
  type:     uint,            ; frame type, see registry
  seq:      uint,            ; per-direction sequence number
  ? credit: uint,            ; flow-control credit grant (optional)
  payload:  bstr             ; frame-specific payload, also CBOR
}
```

The `seq` field begins at 0 in each direction and increments by 1 for each frame sent. Receivers **MUST** verify that incoming frames have monotonically increasing sequence numbers; gaps or repeats indicate protocol error and **MUST** trigger CLOSE with `FRAMING_ERROR`.

## Flow Control

Flow control is credit-based and per-direction.

- After the handshake, the MAP-SRV grants the MAP-CLT an initial credit budget in the first SERVER_POLICY frame, expressed as a maximum number of in-flight bytes of envelope and payload combined.
- The MAP-CLT **MUST NOT** send more bytes of payload data than the available credit.
- The MAP-SRV grants additional credit by including a `credit` field in any frame it sends.
- The reverse direction (server-to-client) is small and not credit-controlled in v1.

## Payload Chunking

Envelopes are small (CDE-encoded envelopes **MUST NOT** exceed 65535 octets) and are carried in a single ENVELOPE_SUBMIT frame. Payloads can be arbitrarily large and are carried in one or more PAYLOAD_CHUNK frames.

The payload chunking rules:

- The MAP-CLT computes `msg_id = BLAKE3(canonical-payload)` over the entire payload before chunking (Section 9.2).
- Chunks are at most 16384 octets each.
- Chunks for a single `msg_id` **MUST** be sent in order. Interleaving chunks of different `msg_id` values within one session is permitted; they are distinguished by the `msg_id` field in each chunk.
- The MAP-SRV reassembles chunks by `msg_id`. After receiving the final chunk (signaled by `final: true`), the MAP-SRV verifies the BLAKE3 of the reassembled payload matches the `msg_id`. Mismatch **MUST** result in DELIVERY_RESULT with `INTEGRITY_FAILURE` and the partial payload **MUST** be discarded.

# Control Frames

## CLIENT_HELLO (type 0x01)

Sent by the MAP-CLT immediately after the Noise handshake completes.

```cddl
ClientHello = {
  sender_domain: tstr,
  client_keyid:  tstr,
  features:      [ * tstr ],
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
  ? pow_params:  Pow,
  token_required: bool,
  initial_credit: uint,
  max_envelope_size: uint,
  ? resumption_tickets: [ * Ticket ]
}
```

## ENVELOPE_SUBMIT (type 0x03)

Carries a single MAP Envelope. The receiver responds with one DELIVERY_RESULT after all corresponding PAYLOAD_CHUNK frames have been received and verified.

## PAYLOAD_CHUNK (type 0x04)

```cddl
PayloadChunk = {
  msg_id:      bstr,
  chunk_index: uint,
  final:       bool,
  data:        bstr
}
```

## DELIVERY_RESULT (type 0x05)

Per-message delivery outcome.

```cddl
DeliveryResult = {
  msg_id:     bstr,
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

## PING (0x06) and PONG (0x07)

Liveness frames. Either party MAY issue PING; the receiver **MUST** respond with PONG echoing the PING's payload.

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

The MAP Envelope is a CBOR map encoded under CDE.

```cddl
Envelope = {
  version:        1,
  from:           tstr,             ; canonicalized sender address
  sender_domain:  tstr,
  to:             [ +tstr ],        ; canonicalized recipient addresses
  msg_id:         bstr,             ; BLAKE3 of canonical payload
  payload_size:   uint,             ; octets, pre-chunking
  ttl:            uint,             ; seconds from `created_at`
  created_at:     uint,             ; UNIX time, seconds
  anti_abuse:     AntiAbuse,
  policies:       Policies,
  hops:           [ +Hop ],         ; at least one entry: the origin MTA
  sig:            Sig
}
```

All timestamps are unsigned integer UNIX seconds. Addresses are encoded in their canonical UTF-8 form per {{RFC5322}} and IDNA where applicable.

## msg_id Computation

The `msg_id` is computed as follows:

1. Take the payload as a MIME entity per {{RFC5322}}.
2. Canonicalize headers using the DKIM "relaxed" header canonicalization algorithm from {{RFC6376}}, Section 3.4.2.
3. Canonicalize the body using the DKIM "simple" body canonicalization algorithm from {{RFC6376}}, Section 3.4.3.
4. Compute `BLAKE3(canonicalized-MIME)`.

The result is the 32-octet `msg_id`. Implementations **MUST** use this canonicalization. Two implementations processing the same logical message **MUST** produce identical `msg_id` values.

## Payload Canonicalization

Payloads are MIME entities. Beyond the canonicalization required for `msg_id` computation, payloads are transferred byte-for-byte as the sender provides them. The receiver does not re-canonicalize payloads in transit.

## End-to-End Protection

Payloads **MAY** be end-to-end encrypted independently of the MAP transport. Two mechanisms are recognized:

- HPKE {{RFC9180}} for single-recipient encryption. The encapsulated key and ciphertext replace the original MIME body; outer headers indicate `Content-Type: application/hpke-envelope`.
- MLS {{RFC9420}} for group conversations. The MLS application message replaces the body; outer headers indicate `Content-Type: application/mls-message`.

A MAP-SRV **MUST** treat encrypted payloads as opaque. Server-side content filtering of encrypted payloads is impossible by construction; recipient domains that require content filtering **MAY** publish a MAP-STS field rejecting encrypted payloads (out of scope for v1).

## Hop Chain

The `hops` array replaces the plaintext `Received:` headers used in SMTP. Each entry is signed by the relay that added it.

```cddl
Hop = {
  domain:    tstr,        ; domain of the relay
  t:         uint,        ; UNIX time received
  keyref:    tstr,        ; MAPKEY keyid used to sign
  sig:       bstr,        ; Ed25519 signature over canonical hop body
  ? flags:   [ * tstr ]   ; e.g., ["smtp-gateway"]
}
```

The first hop is the origin MAP-CLT's domain. Each downstream MTA prepends its own hop entry before forwarding. IP addresses are not included; only the relaying domain is recorded.

Privacy goal: the hop chain provides accountability (a forensic trail of relays) without exposing IP-level metadata to the recipient or downstream observers.

## Envelope Signature

The `sig` field is an Ed25519 signature over the CDE encoding of the envelope with the `sig` field omitted. The signing key **MUST** be one of the sender domain's MAPKEY records with `usage=signing`. The `keyref` in the `sig` structure identifies which key was used.

```cddl
Sig = {
  alg:    "ed25519",
  keyref: tstr,
  value:  bstr
}
```

Receivers **MUST** verify the envelope signature before accepting an envelope.

# Delivery Semantics

## Store-and-Forward

MAP preserves SMTP-style asynchronous delivery semantics. A MAP-SRV that accepts an envelope assumes responsibility for delivery to its local recipients. Inter-MTA forwarding for forwarders, mailing lists, and similar use cases is supported by adding hop entries.

## Delivery Status Notifications

DSNs are generated for delivery failures and, when requested in the envelope policies, for successful delivery. DSNs are CBOR maps signed by the originating domain.

```cddl
DSN = {
  version:     1,
  msg_id:      bstr,
  domain:      tstr,           ; reporting domain
  recipients:  [ +DSNRecipient ],
  ? remote:    tstr,           ; if forwarded
  generated_at: uint,
  keyref:      tstr,
  sig:         bstr
}

DSNRecipient = {
  rcpt:    tstr,
  status:  "delivered" / "deferred" / "failed",
  ? reason: tstr,
  ? rfc3463_code: tstr
}
```

DSNs are themselves delivered as MAP messages. A DSN's `From:` is the reporting domain's bounce address (canonically `mailer-daemon@<domain>`).

## Retry Schedule

The default retry schedule for `defer` outcomes is:

```
15 minutes, 1 hour, 4 hours, 16 hours, then daily until TTL expires.
```

TTL defaults to 5 days unless explicitly set in the envelope.

## Idempotence

Senders **MUST** be idempotent: re-submitting an envelope with the same `msg_id` **MUST** be safe. Receivers **MUST** maintain a dedupe cache keyed by `(sender_domain, msg_id)` for at least the envelope's TTL plus 24 hours, returning the cached DELIVERY_RESULT for duplicates without re-processing the payload.

# Anti-Abuse and Admission Control

A MAP-SRV **MUST** require an authenticated session. There is no anonymous submission path. A MAP-SRV **MAY** additionally require proof-of-work and/or receiver-issued tokens as declared in MAP-STS.

## Memory-Hard Proof-of-Work

When required, the sender computes an Argon2id digest over a server-supplied challenge and includes the result in the envelope's `anti_abuse.pow` field.

```cddl
Pow = {
  alg:        "argon2id",
  mem_kib:    uint,             ; memory cost
  iters:      uint,             ; iteration count
  lanes:      uint,             ; parallelism
  challenge:  bstr,             ; from SERVER_POLICY, freshness-bound
  digest:     bstr              ; Argon2id output
}
```

The challenge **MUST** include a server-bound timestamp and a per-session nonce so PoW results cannot be precomputed or replayed. PoW parameters **MUST** result in a per-message work factor of at least 64 MiB memory and 3 iterations to materially deter botnets, while remaining tolerable for legitimate high-volume senders (single-digit milliseconds on commodity hardware).

## Receiver-Issued Tokens

A recipient domain **MAY** issue capability tokens to known-good senders out-of-band. Tokens are opaque to MAP and treated as bearer credentials carried in `anti_abuse.token`. When MAP-STS declares `token=required`, the MAP-SRV **MUST** reject envelopes without a valid token.

Token issuance, validation, and revocation are deployment-defined.

## DoS Mitigation

Beyond PoW and tokens, MAP-SRV implementations **SHOULD**:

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

The MAP-CLT **SHOULD** cache positive and negative discovery results respecting the DNS TTLs, with a minimum cache lifetime of 5 minutes for negative results to limit query load.

## Policy Modes

MAP-STS declares the recipient's enforcement posture:

- `mode=enforce`: The recipient requires MAP for all incoming mail. Senders that cannot establish a MAP session **MUST NOT** fall back to SMTP. Mail from non-MAP senders is rejected at the SMTP layer.
- `mode=testing`: The recipient prefers MAP but tolerates SMTP fallback. Failed MAP sessions are logged via SMTP TLS Reporting {{RFC8460}} or an equivalent MAP-RPT mechanism (out of scope for v1) and may be retried via SMTP.
- `mode=none`: MAP is offered but the recipient publishes the policy as informational only.

The default behavior when MAP-STS is absent is `mode=none; smtp_fallback=yes` for the sender's perspective.

## MAP-to-SMTP Gateway Behavior

A gateway that accepts MAP envelopes and forwards them to SMTP downstream, or vice versa, **MUST**:

1. Preserve sender attribution. A MAP envelope arriving with a verified hop chain **MUST** generate equivalent `Received:` headers on the SMTP side with a clear indication of the cryptographic origin.
2. Add itself to the hop chain (MAP side) or `Received:` chain (SMTP side).
3. Mark cross-protocol hops explicitly in the hop entry's optional `flags` field (`["smtp-gateway"]`) so downstream verifiers can reason about the cryptographic boundary.
4. **MUST NOT** re-sign the envelope on behalf of the originating domain. Gateway signatures **MUST** be distinct from origin signatures.

## Hybrid Delivery Strategy

During the transition, an MTA **SHOULD** attempt delivery in the following order, falling back on each failure category:

1. MAP to the recipient domain's authoritative MAP-SRV.
2. SMTP with MTA-STS {{RFC8461}} enforcement, if the recipient publishes such a policy.
3. Opportunistic SMTP with STARTTLS.

A sender **SHOULD** record the actual delivery channel in its outgoing logs for forensic and policy analysis. A receiver **MAY** indicate via its DELIVERY_RESULT that future deliveries from this sender should prefer MAP.

# Privacy Considerations

MAP reduces several SMTP metadata exposures.

- **IP address leakage.** Plaintext `Received:` headers in SMTP expose every relay's IP address to the recipient and to any party with access to the mailbox. MAP's hop chain records only domains, not IPs.
- **Recipient enumeration via VRFY/EXPN.** MAP does not specify recipient verification probes; recipient validity is established only by attempted submission and is not separately queryable.
- **Network-level eavesdropping.** All MAP transport is encrypted by Noise. Opportunistic downgrade is not available.

Residual exposures:

- **DNS query observation.** A passive observer on the path between a MAP-CLT and its resolver can learn the recipient domains being looked up. Encrypted DNS (DoT, DoH, DoQ) mitigates this.
- **Traffic analysis.** Packet timing and size patterns leak information about messages even when payloads are encrypted. Implementations **MAY** apply size padding and timing jitter; the protocol does not mandate these.
- **End-to-end encrypted content.** When payloads are HPKE- or MLS-encrypted, MAP servers cannot scan content for abuse. This is a deliberate property; recipients who require content scanning **MUST** reject encrypted payloads at policy level.

Oblivious relay overlays are deferred to future work.

# Security Considerations

## Threat Model

MAP is designed against the following adversaries:

- **Active network adversary** with the ability to inject, modify, or drop packets between MAP-CLT and MAP-SRV, including TCP connection hijacking. Mitigated by Noise authentication and integrity.
- **Resolver substitution adversary** with the ability to return crafted DNS responses for the recipient domain's records. Mitigated by DNSSEC plus handshake transcript binding (Section 6.4).
- **Spoofing adversary** attempting to send mail as a domain it does not control. Mitigated by mandatory sender static key validation (Section 6.3).
- **Replay adversary** capturing valid envelopes for later replay. Mitigated by per-session Noise replay protection and application-level `msg_id` deduplication.
- **Sybil adversary** generating large numbers of cheap identities. Mitigated by PoW, receiver-issued tokens, and the cost of obtaining DNSSEC-signed delegations.
- **Compromised intermediate relay** participating in legitimate handoff. Detectable via hop chain analysis; an attacker who compromises a relay can still alter messages in transit, but the alteration is provably attributable.
- **Resource-exhaustion adversary** attempting to consume server CPU, memory, or state. Mitigated by stateless handshake validation, PoW escalation, and flow-control credits.

MAP does not defend against:

- **Compromise of a domain's private keys.** Recovery requires key rotation via DNS update and revocation list propagation (out of scope for v1).
- **Compromise of the DNSSEC trust chain.** MAP inherits the trust assumptions of DNSSEC.
- **Endpoint compromise.** A compromised MTA can sign whatever its operator chooses.

## DNSSEC Compromise

If a domain's DNSSEC chain is compromised, an attacker can swap that domain's MAPKEY records and impersonate it. The handshake transcript binding (Section 6.4) limits this attack to resolvers operated by or in collusion with the attacker; an off-path attacker observing the resolution cannot mount the swap. Strict DNSSEC validation with chain checks at the application layer is **REQUIRED**.

## Key Rotation

Keys **SHOULD** be rotated every 30 to 90 days. Overlap windows are achieved by publishing multiple MAPKEY records with distinct `keyid` values during a rotation period. A retired `keyid` **MUST NOT** be reused for new traffic but **MAY** continue to verify signatures on envelopes received before the rotation.

## Replay

Within a session, Noise transport encryption provides per-packet replay protection. Across sessions, application-layer `msg_id` deduplication prevents an attacker from re-submitting captured envelopes. Receivers **MUST** maintain the dedupe cache for the envelope TTL plus 24 hours.

## DoS

The cost asymmetries in MAP are designed to favor the receiver:

- Connection establishment up to and including TCP SYN-ACK is stateless on the receiver.
- Initial Noise handshake message processing does not commit server state beyond a short-lived buffer.
- PoW imposes cost on the sender before server state is materially allocated.
- Resumption tickets shift state to the client side.

A future revision **MAY** introduce stateless retry tokens analogous to QUIC's Retry mechanism for additional protection.

## Side Channels

Implementations **SHOULD** use constant-time primitives for cryptographic operations. Timing variation in CBOR parsing, signature verification, and key lookup can expose sensitive information; implementations **SHOULD** use formally verified or audited libraries for these operations where available.

# Operational Considerations

## Key Management

Domains operating MAP-SRV at scale **SHOULD** store static keys in HSMs or kernel keyrings. Multiple endpoints behind a load balancer **MAY** share a static key (with appropriate access controls) or each endpoint **MAY** publish its own MAPKEY record (with corresponding SVCB advertisements).

## Anycast and Load Balancing

Anycast deployments are supported. Two strategies:

1. **Shared key**: All anycast nodes hold the same static private key. Simpler operationally but increases key-compromise blast radius.
2. **Per-node key**: Each node has a distinct key. The MAP-CLT picks an endpoint via SVCB; once connected, the session is sticky for its lifetime. Requires careful coordination of session state and resumption tickets if the load balancer rebalances.

Either strategy is conformant.

## Observability

Implementations **SHOULD** log:

- Envelope `msg_id`, sender domain, recipient count, outcome.
- Handshake outcomes including DNSSEC validation results.
- PoW verification time and acceptance rate.
- Resumption ticket usage rates.

Implementations **MUST NOT** log payload contents by default. Operators **MAY** enable content logging only under explicit policy with legal authorization.

## Implementation Language

The transport, parsing, and cryptographic code paths in a MAP implementation handle untrusted, network-supplied input. Implementations **SHOULD** be written in memory-safe languages, or use memory-safe abstractions over those code paths, to reduce the attack surface against malformed inputs.

## Capacity Planning

A reference MAP-SRV implementation on commodity hardware (single x86_64 socket, 16 cores) should sustain on the order of 1000 new handshakes per second and tens of thousands of envelopes per second with session resumption. PoW parameters and DNSSEC validation are the dominant per-connection costs; cache DNSSEC validations aggressively.

# IANA Considerations

This document requests the following IANA actions.

## Service Name and Port

| Service Name | Transport | Port | Description |
|--------------|-----------|------|-------------|
| `map` | tcp | TBD | Modern Asynchronous Mail Protocol |

The suggested port is in the user range; selection is deferred to IANA assignment.

## SVCB ALPN

A new SVCB ALPN parameter value `map1` is registered for MAP version 1.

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
| 3 | BINDING_FAILURE | Handshake transcript binding mismatch |
| 4 | SENDER_KEY_UNAUTHORIZED | Initiator static key not in sender MAPKEY set |
| 5 | DNSSEC_FAILURE | DNSSEC validation failed |
| 6 | POLICY_FAILURE | MAP-STS policy not satisfied |
| 7 | POW_INSUFFICIENT | Proof-of-work failed or absent |
| 8 | TOKEN_INVALID | Required token missing or invalid |
| 9 | INTEGRITY_FAILURE | Payload hash mismatch |
| 10 | QUOTA_EXCEEDED | Sender exceeded receiver quota |
| 11 | TICKET_INVALID | Resumption ticket unrecognized or expired |
| 12 | INTERNAL_ERROR | Server-side error |

# References

## Normative References

{{RFC2119}}, {{RFC8174}}, {{RFC4033}}, {{RFC4034}}, {{RFC4035}}, {{RFC8949}}, {{RFC9460}}, {{RFC9180}}

## Informative References

{{RFC2782}}, {{RFC5321}}, {{RFC5322}}, {{RFC6376}}, {{RFC6409}}, {{RFC6698}}, {{RFC7208}}, {{RFC7489}}, {{RFC7671}}, {{RFC8460}}, {{RFC8461}}, {{RFC9000}}, {{RFC9420}}, {{NOISE}}, {{WIREGUARD}}

---

# Appendix A: State Machine (Informative)

```
CLIENT                                         SERVER
  | discover SVCB / MAPKEY (DNSSEC validated)    |
  |--------------------------------------------->|
  |    TCP SYN / SYN-ACK / ACK                   |
  |<-------------------------------------------->|
  |    Noise IK message 1 (-> e, es, s, ss)      |
  |--------------------------------------------->|
  |    Noise IK message 2 (<- e, ee, se)         |
  |<---------------------------------------------|
  |    transcript binding (in first encrypted)   |
  |--------------------------------------------->|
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

# Appendix B: CDDL for MAP Envelope (v1)

```cddl
Envelope = {
  version:        1,
  from:           tstr,
  sender_domain:  tstr,
  to:             [ +tstr ],
  msg_id:         bstr,            ; 32 octets, BLAKE3
  payload_size:   uint,
  ttl:            uint,
  created_at:     uint,
  anti_abuse:     AntiAbuse,
  policies:       Policies,
  hops:           [ +Hop ],
  sig:            Sig
}

AntiAbuse = {
  ? pow:   Pow,
  ? token: bstr
}

Pow = {
  alg:        "argon2id",
  mem_kib:    uint,
  iters:      uint,
  lanes:      uint,
  challenge:  bstr,
  digest:     bstr
}

Policies = {
  ? dsn:          bool,
  ? disposition:  bool,
  ? sensitivity:  tstr,
  ? require_mta_attestation: bool
}

Hop = {
  domain:   tstr,
  t:        uint,
  keyref:   tstr,
  sig:      bstr,
  ? flags:  [ * tstr ]
}

Sig = {
  alg:    "ed25519",
  keyref: tstr,
  value:  bstr
}
```

# Appendix C: Example Zone Records

```
; SVCB service discovery
_map.example.com.        3600 IN SVCB 1 map1.example.com. (
    alpn="map1"
    port="7654"
    keyid="2025-10"
)

; SRV fallback
_map._tcp.example.com.   3600 IN SRV  1 1 7654 map1.example.com.

; Server static key (X25519, for Noise transport)
_mapkey.map1.example.com. 300 IN TXT
    "v=1; pk=BASE64URL...; alg=x25519; keyid=2025-10-srv; usage=server"

; Client static key (X25519, for outbound Noise)
_mapkey.example.com.      300 IN TXT
    "v=1; pk=BASE64URL...; alg=x25519; keyid=2025-10-clt; usage=client"

; Envelope and DSN signing key (Ed25519)
_mapkey.example.com.      300 IN TXT
    "v=1; pk=BASE64...; alg=ed25519; keyid=2025-10-sig; usage=signing"

; Policy
_map-sts.example.com.     300 IN TXT
    "v=MAP-STS; mode=enforce; endpoint=map1.example.com;
     pow=argon2id:mem=65536:iters=3:lanes=1;
     token=optional; max_age=604800;
     dnssec=strict; smtp_fallback=no"
```

# Acknowledgments

Initial design work on this protocol began in October 2025; this document is the first public draft.

The cryptographic design of MAP draws on the Noise Protocol Framework by Trevor Perrin and the operational lessons of WireGuard by Jason A. Donenfeld. Authentication and policy mechanisms build on the foundation laid by SPF, DKIM, DMARC, MTA-STS, and SMTP TLS Reporting working groups over more than two decades.

# Authors' Addresses

```
John Meyer
Email: jmeyer@sagosec.com
```
