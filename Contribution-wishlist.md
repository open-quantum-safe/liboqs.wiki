_Updated September 14, 205_

This page highlights our "wishlist" for substantial contributions to liboqs. While issues exist for most or all of these desired improvements, it can be difficult to get the big picture from a long list of issues, so this document supplements the issue list with a big picture. Contributors interested in taking leadership on one of these issues would be very welcome, and are encouraged to discuss the topic on the relevant issues to get advice on getting started.

## Update algorithm versions

**[Update FrodoKEM to ISO spec](https://github.com/open-quantum-safe/liboqs/issues/2192)**. The current implementation of liboqs in FrodoKEM is based on the NIST Round 3 version. Since then, FrodoKEM has been revised to include a new variant ("salted FrodoKEM"). The updated implementation is available in the [upstream repository](https://github.com/microsoft/PQCrypto-LWEKE). Note that FrodoKEM is imported manually into liboqs, rather than using the copy-from-upstream mechanism.

**[Update Falcon once FIPS IPD comes out](https://github.com/open-quantum-safe/liboqs/issues/2271)**. Once the FIPS initial public draft for Falcon/FN-DSA is available, liboqs should be updated to implement that.

**[Update HQC once FIPS IPD comes out](https://github.com/open-quantum-safe/liboqs/issues/2270)**. Once the FIPS initial public draft for HQC is available, liboqs should be updated to implement that.

## Add new schemes 

**[Solicit more schemes from NIST signature on-ramp round 2](https://github.com/open-quantum-safe/liboqs/issues/2098)**. 

- In progress:
  - [SQIsign](https://github.com/open-quantum-safe/liboqs/pull/2174)
- Issue opened:
  - [FAEST](https://github.com/open-quantum-safe/liboqs/issues/2101)
- Known interest:
  - SDitH (by @pablo-gf)
- To be addressed:
  - LESS, HAWK, Mirath, MQOM, PERK, RYDE, and QR-UOV (not to be confused with UOV)

## Improve standards-track implementations

**Improve support and flexibility for FIPS-required key validation in ML-KEM.** See [https://github.com/open-quantum-safe/liboqs/issues/2060](#2060) and [https://github.com/open-quantum-safe/liboqs/issues/2088](#2088).

**[Integrate ML-DSA from pq-code-package once available](https://github.com/open-quantum-safe/liboqs/issues/2272)**. Once the PQ Code Package's [mldsa-native](https://github.com/pq-code-package/mldsa-native) implementation is ready, replace our ML-DSA implementation with that. A preliminary test of this was done in [https://github.com/open-quantum-safe/liboqs/pull/2222](#2222). 

**[Support additional ML-DSA options from FIPS 204 (externalMu, prehash, deterministic)](https://github.com/open-quantum-safe/liboqs/issues/2254)**.

## Improved testing

**Improve constant-time code and detection tooling**. Multiple angles to this:
- [Extend constant-time testing to cover more configurations](https://github.com/open-quantum-safe/liboqs/issues/1807)
- Enable data-independent timing features on available on platforms, such as in [Apple Silicon](https://github.com/open-quantum-safe/liboqs/issues/1788). 
- Some of this work is the focus of a [Linux Foundation mentorship in the Open Quantum Safe project](https://mentorship.lfx.linuxfoundation.org/project/aad7822e-9ae8-402d-aeb0-2663a6bd8039).

## Better development workflow

- Rework code import scripts to avoid duplication when handling multiple variants.