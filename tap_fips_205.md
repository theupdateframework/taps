* TAP: TBD  
* Title: SLH-DSA signing scheme for TUF metadata  
* Version: 1  
* Last-Modified: 2026-12-14  
* Author: Marco De Vincenzi (NYU), Fredrik Skogman (GitHub)  
* Type: Standardization  
* Status: Draft  
* Content-Type: text/markdown  
* Created: 2026-12-05

# Abstract

This TAP adds SLH-DSA (FIPS 205\) as a signing scheme for TUF metadata. SLH-DSA is a stateless hash-based signature scheme, its security relies on cryptographic hash-function assumptions. The TAP reuses the pre-signing byte string defined in TAP 21 for ML-DSA, so both post-quantum schemes follow the same rule. SLH-DSA signatures are large, so the scheme is intended mainly, but not only, for the **root role**.

# Motivation

TAP 21 introduces ML-DSA as TUF's first standardized post-quantum signature scheme. ML-DSA is based on lattice problems. If those problems turn out to be weaker than expected, a repository that relies only on ML-DSA has no post-quantum alternative to move to.

SLH-DSA is one of the first two post-quantum digital signature standards published by NIST (ML-DSA FIPS 204 and SLH-DSA FIPS 205, while FIPS 203 specifies ML-KEM, a post-quantum key encapsulation mechanism). It relies only on the security of hash functions, which are well understood and already used throughout TUF.

The root role is the trust anchor of a TUF repository and signs relatively rarely. A repository can add SLH-DSA root keys next to its other root keys. If the root signature threshold requires signatures from independent cryptographic families, compromising one family alone is insufficient to authorize malicious root metadata. Provided the repository can satisfy both the existing and replacement root signature thresholds, it can publish a new root that removes the affected keys.

# Specification

The key words "MUST", "MUST NOT", "SHOULD" and "MAY" in this document are to be interpreted as described in RFC 2119 and RFC 8174 when, and only when, they appear in all capitals.

Conventions used:

* `0x__`: a raw byte value, specified as a hexadecimal number  
* `||`: byte concatenation

Implementations MUST sign the pre-signing byte string defined below instead of signing the canonicalized metadata directly. The same pre-signing byte string as in TAP 21 is used:

```
0x74 || 0x75 || 0x66 || <version> || H(MSG)
```

&nbsp;

where MSG is the byte representation of the metadata object's signed field, encoded using the canonical JSON format specified by TUF. The outer signatures field MUST NOT be included.

The first three bytes are the ASCII codes for `tuf`. The version is a single byte. `0x01` is currently the only defined version.

Pure SLH-DSA (FIPS 205, Algorithms 22 `slh_sign` and 24 `slh_verify`) MUST be used with an **empty context**. Signing MAY be hedged or deterministic. Verification is the same for both.

When using a cryptographic interface that performs FIPS 205 message encoding internally, implementations MUST NOT add the domain-separation and context-length bytes themselves.

## TUF metadata parameters

* `keytype`: `slh-dsa`  
* `scheme`: `slh-dsa-<parameter set>/<version>`, where version is encoded as a decimal number without leading zeros  
  * `slh-dsa-sha2-128s/<version>`  
  * `slh-dsa-sha2-192s/<version>`  
  * `slh-dsa-sha2-256s/<version>`  
* `keyval.public`: PEM encoding of the DER-encoded `SubjectPublicKeyInfo` structure as defined for SLH-DSA in RFC 9909  
* `signature.sig`: hex-encoded signature byte string as per FIPS 205

The public key's algorithm identifier MUST correspond to the pure SLH-DSA parameter set specified in scheme. The AlgorithmIdentifier parameters field MUST be absent, as specified in RFC 9909\.

Example key:

```json
{
  "keytype": "slh-dsa",
  "scheme": "slh-dsa-sha2-128s/1",
  "keyval": {
    "public": "-----BEGIN PUBLIC KEY-----\nMDAwCwYJYIZIAWUDBAMUAyEAICEiIyQlJicoKSorLC0uL5kM5imHkrEohGqOSjpo\nlUw=\n-----END PUBLIC KEY-----\n"
  }
}
```

## Protocol versions

### v1

* Version byte: `0x01`  
* Hash algorithm: SHA-512  
* Implementations MUST support (respectively NIST security Category 1, 3, and 5\)  
  * `SLH-DSA-SHA2-128s` (`scheme: slh-dsa-sha2-128s/1`)  
  * `SLH-DSA-SHA2-192s` (`scheme: slh-dsa-sha2-192s/1`)  
  * `SLH-DSA-SHA2-256s` (`scheme: slh-dsa-sha2-256s/1`)  
* Other FIPS 205 parameter sets are not defined in this version  
* Metadata canonicalization scheme: "canonical JSON" as described in the TUF specification  
* `H(MSG)` is the raw 64-byte SHA-512 digest of `MSG`, not its hexadecimal or Base64 representation. The resulting pre-signing byte string is exactly 68 bytes long

## Signature generation

1. Load the signing key and its corresponding TUF public key metadata  
2. Parse the parameter set and version from the key's `scheme`  
3. Compute the canonicalized metadata representation `MSG`  
4. Create the pre-signing byte string:

```
0x74 || 0x75 || 0x66 || version || H(MSG)
```

5. Sign the pre-signing byte string with pure SLH-DSA and an empty context

## Verification

1. Compute the canonical metadata representation `MSG`  
2. Load the trusted public key for verification  
3. Parse `scheme` into parameter set and version  
   * Reject if the version or parameter set is not supported  
   * Reject if `keytype` is not `slh-dsa` or if `scheme` does not conform to the specified format  
   * Reject if the public key's algorithm identifier does not match the parameter set specified in `scheme`  
   * Reject if the public key encoding does not conform to RFC 9909  
   * Reject if the signature is not a valid hexadecimal string or its decoded length does not match the parameter set  
   * Implementations MUST NOT infer the parameter set or the version from the signature bytes  
4. Rebuild the pre-signing byte string. The version MUST be taken from the `scheme` of the trusted key  
5. Verify the signature over the pre-signing byte string with pure SLH-DSA (FIPS 205, Algorithm 24 `slh_verify`) and an empty context  
6. Implementations MUST NOT fall back to another interpretation of the signature, such as HashSLH-DSA

A signature that fails any of the checks defined in this section MUST NOT count toward the signature threshold. Metadata acceptance remains governed by the existing TUF verification and threshold rules.&nbsp;

## Usage guidance

This section is not normative.

* SLH-DSA keys fit roles that sign rarely and are fetched rarely. The root role is the main case.  
* Currently, SLH-DSA keys are a less good fit for timestamp and snapshot. Clients fetch these files often, and each signature increases metadata size and bandwidth requirements.  
* A repository can combine SLH-DSA and ML-DSA root keys and choose the root threshold so that a valid root always needs signatures from both families.

For example, a repository with two ML-DSA root keys, two SLH-DSA root keys, and a threshold of three requires signatures from both algorithm families. Neither family alone can satisfy the threshold. Such configurations trade availability for resistance to the compromise of an entire signature family.

TUF clients may limit the maximum size of metadata downloads.<!-- gdoc_comment_begin: c1 --> Due to the size of SLH-DSA signatures, metadata may exceed these limits, especially during root rotation, when signatures from both old and new keys may be required.<!-- gdoc_comment_end: c1 -->

<!-- gdoc_comment_begin: c2 -->python-tuf, go-tuf and tuf-js default to 16384 bytes for timestamp and 512000 bytes for root.<!-- gdoc_comment_end: c2 --> A single hex-encoded SLH-DSA-SHA2-192s or SLH-DSA-SHA2-256s signature exceeds the default timestamp limit, while a single SLH-DSA-SHA2-128s signature leaves only 672 bytes for the rest of the metadata. During root rotation, signatures from both the previous and the replacement keys may be required: ten SLH-DSA-SHA2-256s signatures take 595840 bytes, which exceeds the default root limit. Repository operators should ensure that client metadata download limits are sufficient before deploying SLH-DSA keys.

Using SLH-DSA only for the root role strengthens the repository's trust anchor but does not provide post-quantum protection for metadata authenticated exclusively by quantum-vulnerable signature schemes.

# Rationale

<!-- gdoc_comment_begin: c3 -->Why reuse the TAP 21 pre-signing byte string? It gives one rule for both post-quantum schemes. It also keeps the input to an HSM or KMS small and bounded, which is the same need that motivated TAP 21<!-- gdoc_comment_end: c3 -->.

Why only the "s" parameter sets? The "s" (small) sets produce signatures about half the size of the "f" (fast) sets. TUF metadata is verified far more often than it is signed, <!-- gdoc_comment_begin: c4 -->so size matters more than signing speed<!-- gdoc_comment_end: c4 -->.

<!-- gdoc_comment_begin: c5 -->Why SHA2 and not SHAKE<!-- gdoc_comment_end: c5 -->? The SHA2 sets have wider support today. For example, SLH-DSA-SHA2-128s is the set offered by Google Cloud KMS. SHAKE-based parameter sets could be added in the future if needed.

Why are all three parameter sets required? FIPS 205 defines 12 parameter sets, and this TAP uses three of them. Once a library supports SLH-DSA, supporting one more parameter set costs a client very little, and TAP 21 requires all three ML-DSA parameter sets in the same way. Clients often implement only what is required, so an optional parameter set may not be usable in practice for a long time. Requiring all three lets a repository choose its security category without waiting for clients.&nbsp;

What about higher security levels? SLH-DSA-SHA2-128s is NIST security category 1, SLH-DSA-SHA2-192s is category 3 and SLH-DSA-SHA2-256s is category 5\. Repositories that need a higher category can use SLH-DSA-SHA2-192s or SLH-DSA-SHA2-256s. NSA's CNSA 2.0 suite does not include SLH-DSA at any security level, so this TAP does not help systems that must comply with CNSA 2.0.&nbsp;

Why not HashSLH-DSA? Pure SLH-DSA over an application-defined digest follows the approach already adopted by TAP 21\. FIPS 205 explicitly discusses application-level hashing and generally prefers pure signing. Using the pure variant also improves compatibility with cryptographic providers that do not expose a native HashSLH-DSA interface.

Why not the limited-signature parameter sets? NIST draft SP 800-230 proposes additional SLH-DSA parameter sets with smaller signatures and a limit of 2^24 signatures per key. A root key signs far fewer times than that, so these sets would suit TUF. They are not included because SP 800-230 is still a draft. A future version of this TAP can add them.

# Security Analysis

1. Hash-based security: SLH-DSA relies only on properties of its hash function. It does not depend on lattice or number-theoretic assumptions.  
2. Application-level hashing: hashing the metadata before signing introduces an additional dependency on the collision and second-preimage resistance of the hash function. SHA-512 meets the classical security strength requirements specified in FIPS 205, Section 10.2, for all three parameter sets. A future protocol version can change the hash function if necessary.  
3. Domain separation: as in TAP 21, the `tuf` prefix and version byte distinguish the signing input from unprefixed digests and signing inputs defined by other protocol versions. Protection against replay, rollback and freeze attacks remains the responsibility of TUF's existing verification mechanisms.  
4. Stateless: unlike LMS and XMSS, SLH-DSA keeps no signing state. A key can be backed up and restored without the risk of reusing a one-time key.  
5. Shared hash dependency: Although ML-DSA and SLH-DSA rely on different underlying signature assumptions, both schemes use SHA-512 for application-level hashing in protocol version 1\. A practical attack against this hashing step could affect both schemes. Combining them provides signature algorithm diversity, but not complete cryptographic independence.

# Backwards Compatibility

This TAP is backwards compatible for repositories that do not use the `slh-dsa` keytype. Existing clients that do not support this TAP can continue to validate metadata signed with currently supported keytypes.

Repositories that use `slh-dsa` signatures require clients that support this TAP to validate those signatures.

Some clients reject metadata that lists a key with an unknown keytype, even when that key is not needed to meet a threshold. Such clients cannot read a root that contains `slh-dsa` keys until they are updated.

# Augmented Reference Implementation

A standalone prototype was implemented using PyCryptodome 4.7.0 for SLH-DSA and securesystemslib 1.5.1 for TUF metadata canonicalization.

The prototype implements key generation, RFC 9909 public key encoding, the pre-signing byte string defined in this TAP, signature generation and verification for all three supported parameter sets.

Both deterministic and hedged signing were tested. Positive and negative verification tests passed for all three parameter sets.

Signatures generated by PyCryptodome were also successfully verified using OpenSSL 3.5.9 for all three parameter sets.

Deterministic test vectors were generated using fixed test-only seeds. Repeating the experiment produced identical public keys, canonicalized metadata, pre-signing byte strings and signatures.

Integration into securesystemslib's signing and verification interfaces and end-to-end TUF client testing remain future work.

# Appendix

## Size

Sizes are measured as encoded in TUF metadata, using hexadecimal encoding for signatures and PEM encoding for public keys, counted the same way as in TAP 21\. Public key sizes include JSON escaping of PEM newline characters and exclude the surrounding quotation marks.

| Type | Public key bytes | Signature bytes |
| :---- | :---- | :---- |
| ECDSA | 182 (1.0x) | 144 (1.0x) |
| ML-DSA-65 | 2770 (15.2x) | 6618 (46.0x) |
| SLH-DSA-SHA2-128s | 126 (0.7x) | 15712 (109.1x) |
| SLH-DSA-SHA2-192s | 146 (0.8x) | 32448 (225.3x) |
| SLH-DSA-SHA2-256s | 170 (0.9x) | 59584 (413.8x) |

&nbsp;

The ECDSA and ML-DSA-65 values are taken from TAP 21\. The SLH-DSA values were measured using the prototype implementation.

The raw public key and signature sizes are:

| Parameter set | Raw public key bytes | Raw signature bytes |
| :---- | :---- | :---- |
| SLH-DSA-SHA2-128s | 32 | 7856 |
| SLH-DSA-SHA2-192s | 48 | 16224 |
| SLH-DSA-SHA2-256s | 64 | 29792 |

&nbsp;

For the example root in TAP 21 (6 keys, 5 signatures), the combined size of the encoded public keys and signatures is:

| Type | Combined size (bytes) |
| :---- | :---- |
| ECDSA | 1812 |
| ML-DSA-65 | 49710 |
| SLH-DSA-SHA2-128s | 79316 |
| SLH-DSA-SHA2-192s | 163116 |
| SLH-DSA-SHA2-256s | 298940 |

&nbsp;

These values exclude the remaining metadata fields and JSON structural overhead.

## Performance

Measurements were performed on a VMware virtual machine with 8 virtual CPUs, reporting an Intel Xeon Gold 6330 CPU at 2.00 GHz, running Red Hat Enterprise Linux 10.3 (x86\_64), Python 3.12.16, PyCryptodome 4.7.0 and securesystemslib 1.5.1.

The experiments were conducted with the operating system's FIPS mode disabled. They evaluate functional correctness, interoperability and performance, rather than FIPS 140 validation.

Signing used the hedged variant of pure SLH-DSA with an empty context and a single thread. Verification used deterministic signatures generated over the same 68-byte pre-signing byte string.

For each parameter set, 100 signing operations and 1000 verification operations were measured following a warm-up. Execution times were measured using Python's `time.perf_counter_ns()`.

Key generation, metadata canonicalization, application-level hashing, key serialization and disk I/O were excluded from the timed operations.

| Parameter set | Median signing (ms) | Median verification (ms) |
| :---- | :---- | :---- |
| SLH-DSA-SHA2-128s | 208.743 | 1.754 |
| SLH-DSA-SHA2-192s | 492.580 | 2.902 |
| SLH-DSA-SHA2-256s | 485.360 | 3.724 |

&nbsp;

Although signing takes approximately 0.21 to 0.49 seconds, verification takes approximately 1.75 to 3.72 milliseconds in this environment. This is consistent with the intended use of SLH-DSA for roles that sign infrequently, particularly the root role.

These measurements represent the performance of the tested implementation and environment, rather than general performance guarantees for SLH-DSA.

## Correctness and interoperability

The prototype was tested with all three parameter sets defined in this TAP.

For each parameter set, valid deterministic and hedged signatures were successfully verified. The following negative tests were also performed:

* Modified metadata  
* Modified signature  
* Truncated signature  
* Invalid hexadecimal signature encoding  
* Unsupported protocol version (`/2`)  
* Non-canonical protocol version (`/01`)  
* Out-of-range protocol version (`/256`)  
* Incorrect public key algorithm identifier  
* Signature verification over raw canonicalized metadata  
* Incorrect domain-separation prefix  
* Incorrect binary version byte  
* Duplicate FIPS 205 message encoding  
* Non-empty SLH-DSA context  
* HashSLH-DSA interpretation of a pure SLH-DSA signature

All negative tests resulted in rejection for all three parameter sets.

Interoperability was tested by generating keys and deterministic signatures with PyCryptodome 4.7.0 and verifying them with OpenSSL 3.5.9. Verification succeeded for all three parameter sets.

Reproducibility was tested by repeating the experiment using fixed test-only key-generation seeds and deterministic signing. The generated public artifacts were identical across both runs.

The fixed test keys are intended exclusively for testing and MUST NOT be used in production repositories.

## Reproducing the experiments

Github repository with the code and the results: [GitHub repo](https://github.com/Marc-cn/slh-dsa-tuf)

The prototype requires Python 3.12 and the following dependencies:

```sh
python -m pip install pycryptodome==4.7.0 securesystemslib==1.5.1
```

To reproduce the performance measurements and correctness tests:

```sh
python slh_dsa_tuf_experiment.py \
    --sign-n 100 \
    --verify-n 1000 \
    --out results
```

The script produces individual timing samples, summary statistics, example root metadata, public keys, pre-signing byte strings and deterministic signatures.

With OpenSSL 3.5 or newer, the generated signatures can be independently verified:

```sh
for p in 128s 192s 256s; do
    openssl pkeyutl -verify -rawin \
        -pubin \
        -inkey "results/slh-dsa-sha2-$p/public.pem" \
        -in "results/slh-dsa-sha2-$p/pre-sign.bin" \
        -sigfile "results/slh-dsa-sha2-$p/signature.bin" \
        || exit 1
done
```

# References

* [FIPS 205](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf)  
* [RFC 9909](https://datatracker.ietf.org/doc/html/rfc9909)  
* [TAP 21](https://github.com/theupdateframework/taps/blob/master/tap21.md)  
* [PyCryptodome](https://github.com/Legrandin/pycryptodome)  
* [OpenSSL SLH-DSA documentation](https://docs.openssl.org/3.5/man7/EVP_SIGNATURE-SLH-DSA/)  
* [Securesystemslib](https://github.com/secure-systems-lab/securesystemslib)  
* [CNSA 2.0](https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0_FAQ_.PDF)  
* [TUF spec max length](https://github.com/theupdateframework/specification/blob/e2bc7d83d0740aaae8dd7133dd4f237ce3d86b16/tuf-spec.md#L1321-L1324)  
* [python-tuf max length](https://github.com/theupdateframework/python-tuf/blob/e7cfe1104beb45a385158b115347ca98133f7dbe/tuf/ngclient/config.py#L54-L55)  
* [go-tuf max length](https://github.com/theupdateframework/go-tuf/blob/af8c75e3665b1a00aa0c7022291cd2427facb9e5/metadata/config/config.go#L91-L92)  
* [tuf-js max length](https://github.com/theupdateframework/tuf-js/blob/main/packages/client/src/config.ts)  
* [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119)  
* [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)  
* [TUF Specification](https://theupdateframework.github.io/specification/latest/)  
* [Google Cloud KMS algorithms](https://docs.cloud.google.com/kms/docs/algorithms)  
* [NIST SP 800-230 (draft)](https://csrc.nist.gov/pubs/sp/800/230/ipd)  
* [NIST Security Categories](https://csrc.nist.gov/glossary/term/security_category)

# Copyright

This document has been placed in the public domain.