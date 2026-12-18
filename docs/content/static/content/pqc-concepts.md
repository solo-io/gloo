## About post-quantum cryptography

A large enough quantum computer can break the public-key algorithms that TLS uses today, such as RSA, elliptic-curve Diffie-Hellman (ECDHE), and ECDSA. Post-quantum cryptography (PQC) uses algorithms that resist attacks from both classical computers and quantum computers. No quantum computer that can break these algorithms exists today. This guide shows which post-quantum features your gateway supports, and how to turn them on.

PQC affects the parts of TLS in different ways, and with different urgency.

| Part of TLS | What it does | Quantum risk | Urgency |
| --- | --- | --- | --- |
| Key exchange | The client and the server agree on a shared secret for the connection. | An attacker can record encrypted traffic today and decrypt it later, when a quantum computer exists. This attack is called "harvest now, decrypt later". | **High.** Traffic that you send today is already at risk. |
| Certificates and signatures | The server, and the client in mutual TLS (mTLS), prove their identity. JSON Web Tokens (JWTs) are also signed. | An attacker with a quantum computer can forge a signature in the future. An attacker cannot forge a signature in the past, so recorded traffic is not at risk. | **Medium.** Plan the change. |
| Symmetric encryption and hashes | Protect the data in the connection after the handshake, such as AES-GCM and SHA-2. | A quantum computer weakens these algorithms only a little. | **Low.** AES-256 and SHA-384 or stronger are sufficient. |

## Key exchange

**ML-KEM** (FIPS 203) is the NIST-standardized post-quantum key encapsulation mechanism. It has three parameter sets. ML-KEM-768 and ML-KEM-1024 are the parameter sets that TLS uses.

**Hybrid key exchange** combines a classical algorithm and ML-KEM in one TLS key exchange group. The connection stays secure if at least one of the two algorithms holds. The hybrid group that browsers, operating systems, and most TLS libraries support is **`X25519MLKEM768`**: X25519 plus ML-KEM-768. Hybrid key exchange is the recommended first step for most organizations.

Keep the following points in mind:

- Hybrid key exchange works only with TLS 1.3. A TLS 1.2 connection always uses a classical group.
- The client and the server must both support the hybrid group. When one side does not support the hybrid group, the two sides negotiate a classical group, such as X25519 or P-256, unless you configure the server to require the hybrid group.
- The hybrid key share is about 1.2 KB larger than a classical key share. Some old middleboxes and proxies fail on the larger TLS ClientHello message.
- **Pure ML-KEM** uses ML-KEM without a classical algorithm, such as the `MLKEM1024` group. Pure ML-KEM is required for some government systems, such as systems that must follow CNSA 2.0. Fewer clients support pure ML-KEM than the hybrid group.

## Certificates and signatures

**ML-DSA** (FIPS 204) is the NIST-standardized post-quantum signature algorithm. RFC 9881 defines how to use ML-DSA in X.509 certificates, and RFC 9964 defines how to use ML-DSA in JSON Object Signing and Encryption (JOSE), such as JWTs and JSON Web Key Sets (JWKS).

Public certificate authorities (CAs) do not issue ML-DSA certificates for websites. For public certificates, Chrome plans to use Merkle Tree Certificates instead of ML-DSA certificates. For private CAs, Chrome 150 and later accept ML-DSA certificates in TLS 1.3. Private CAs and mTLS can adopt ML-DSA now, when every client and server in the connection supports it. For the current status, see the [Chrome Root Program](https://googlechrome.github.io/chromerootprogram/).

Where you cannot use ML-DSA, use larger classical keys as a **stopgap**:

- Use **P-384** (ECDSA) or **RSA-3072** or larger keys for CA certificates and for server and client certificates.
- Prefer P-384 over P-256 for CA keys in particular. [Google Chrome announced](https://blog.google/security/keeping-https-connections-safe-in-chrome/) that, as of March 15, 2027, Chrome intends to stop trusting CA keys that use ECDSA P-256, in certificate chains to a root in the Chrome Root Store. The change does not apply to private CAs that you add to the client yourself.

A stopgap is not post-quantum. A larger classical key makes classical attacks more expensive, but a quantum computer can still break it.

## Symmetric encryption and hashes

AES-GCM and the SHA-2 hash functions stay secure against quantum computers, with larger sizes. NIST still approves AES-128, also for FIPS 140-3. Use **AES-256** and **SHA-384** or stronger where your requirements ask for the highest level, such as the NSA's CNSA 2.0.

## Standards and timelines

| Standard | What it says |
| --- | --- |
| FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) | The NIST post-quantum algorithms for key exchange and signatures. |
| NIST IR 8547 | The NIST transition plan. Quantum-vulnerable public-key algorithms, such as RSA and elliptic-curve algorithms, are deprecated after 2030 and disallowed after 2035. |
| CNSA 2.0 | The NSA algorithm suite for US National Security Systems: ML-KEM-1024, ML-DSA-87, AES-256, and SHA-384 or SHA-512. CNSA 2.0 does not include the hybrid `X25519MLKEM768` group. |

There is no single "PQC compliance" standard. When a requirement asks for PQC, find out which of the following it means: hybrid key exchange, required post-quantum key exchange, post-quantum certificates, CNSA 2.0, or a FIPS 140-3 validated implementation of these algorithms.

## FIPS 140-3 and PQC

FIPS 140-3 validates a **cryptographic module**, not a product. A product meets a FIPS requirement when its cryptography runs inside a module that has an active certificate from the NIST Cryptographic Module Validation Program (CMVP), and when the product uses only the approved services of that module.

FIPS and PQC are separate requirements:

- An algorithm can be standardized, such as ML-KEM in FIPS 203, but still be missing from the validated module that a product uses. In that case, the product can use the algorithm, but that use is **outside the validated boundary** of the module.
- A hybrid group, such as X25519MLKEM768, combines a shared secret from ML-KEM with a shared secret from a classical algorithm. The result can count as FIPS-approved when the validated module performs the whole hybrid key exchange: the ML-KEM part, and the combination of the two secrets in the TLS 1.3 key derivation. The classical part, such as X25519, does not need to be FIPS-approved.

The gateway proxy in the FIPS images uses a validated module that does not include ML-KEM. If you must meet a FIPS requirement and a PQC requirement at the same time, see [FIPS](#use-fips-images) for which of the two the gateway can meet today.

## Compliance policies and TLS profiles

A TLS library can group the allowed TLS versions, key exchange groups, cipher suites, and signature algorithms into a named policy. For example, BoringSSL defines policies for FIPS (`FIPS_202205`) and for CNSA. A policy makes sure that a connection uses only the allowed algorithms, even if another setting lists more. The following sections describe which settings and policies the gateway supports.

The gateway proxy supports three TLS 1.3 cipher suites: AES-128-GCM, AES-256-GCM, and ChaCha20-Poly1305. The FIPS images support only the two AES-GCM suites. All of these suites use strong authenticated encryption, so you do not need to configure them. The cipher suite setting applies only to TLS 1.2 and earlier.

## PQC readiness levels

This documentation uses the following levels to describe how much post-quantum protection a setup provides. Use the levels to compare your requirements with what you can configure.

| Level | Name | What it means |
| --- | --- | --- |
| **L1** | Post-quantum key exchange where offered | The gateway allows the hybrid group and negotiates it with a client or backend when both sides support it and their TLS settings are compatible, for example both allow TLS 1.3. Clients and backends without support still connect with a classical group. |
| **L2** | Post-quantum key exchange required | The gateway refuses connections that cannot use a post-quantum group. Clients and backends without support cannot connect. |
| **L3** | Post-quantum authentication | Certificates and tokens use ML-DSA signatures. |
| **Stopgap** | Larger classical keys | Where L1 to L3 are not possible, use P-384 key exchange and P-384 or RSA-3072 certificates. Not post-quantum. |

The levels apply to each connection, also called a hop. For example, the connection from the client to the gateway can reach L2, while the connection from the gateway to a backend stays at L1.
