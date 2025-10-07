# Evaluated PQC Algorithms <!-- omit from toc -->

## Support Overview <!-- omit from toc -->
This document lists the Key Encapsulation Mechanisms (KEMs) and digital signature algorithms included in the Proof of Concept (PoC) evaluation, whose results are published in this repository. The PoC utilised all supported algorithms available in each dependency, enabling disabled schemes where necessary through the framework’s supported customisation flags.

The following sections detail the algorithms used across each supported testing category, noting any exclusions or exceptions based on the algorithms available from the pinned cryptographic dependencies included in version 0.4.0 of the PQC-LEO framework.

## Contents <!-- omit from toc -->
- [Dependency Usage by Testing Category](#dependency-usage-by-testing-category)
- [Evaluated Liboqs Algorithms](#evaluated-liboqs-algorithms)
  - [Algorithm Support Summary](#algorithm-support-summary)
  - [KEM Algorithms Evaluated](#kem-algorithms-evaluated)
  - [Digital Signature Algorithms Evaluated](#digital-signature-algorithms-evaluated)
- [Evaluated OpenSSL Algorithms](#evaluated-openssl-algorithms)
  - [Algorithm Support Summary](#algorithm-support-summary-1)
  - [KEM Algorithms Evaluated](#kem-algorithms-evaluated-1)
  - [Digital Signature Algorithms Evaluated](#digital-signature-algorithms-evaluated-1)
  - [Classical Algorithms Evaluated](#classical-algorithms-evaluated)
- [Evaluated OQS-Provider Algorithms](#evaluated-oqs-provider-algorithms)
  - [Algorithm Support Summary](#algorithm-support-summary-2)
  - [KEM Algorithms Evaluated](#kem-algorithms-evaluated-2)
  - [Digital Signature Algorithms Evaluated](#digital-signature-algorithms-evaluated-2)

## Dependency Usage by Testing Category
Each testing category in the Proof of Concept (PoC) evaluation utilised specific upstream cryptographic dependencies based on the functionality being tested. The table below summarises which libraries were used for each category of testing:

| **Testing Category**              | **Dependencies Used**       |
|-----------------------------------|-----------------------------|
| Computational Performance Testing | Liboqs                      |
| TLS Handshake Testing             | OpenSSL 3.5.0, OQS-Provider |
| OpenSSL speed Benchmarking        | OpenSSL 3.5.0, OQS-Provider |

Although the OQS-Provider depends on Liboqs for algorithm implementations, it exposes a different set of algorithms. As such, its supported algorithms are documented separately in this file.

## Evaluated Liboqs Algorithms

### Algorithm Support Summary
All Key Encapsulation Mechanisms (KEMs) and digital signature algorithms provided by Liboqs were included in the Proof of Concept (PoC) evaluation. The framework’s configuration flags were used to re-enable any algorithms disabled by default, ensuring full coverage across supported schemes.

Within version 0.4.0 of the PQC-LEO framework, the following limitations were present in the Liboqs library:

- **HQC** -  Is disabled by default in both Liboqs and the OQS-Provider due to their current implementations not conforming to the latest specification, which includes important security fixes. As a result, HQC algorithms are excluded from all performance benchmarking unless explicitly enabled by the user using dedicated flags during the setup process.

- **Falcon** digital signature variants are not compatible with **memory profiling on ARM systems** due to issues between the scheme and the Valgrind Massif tool. This does not affect general functional testing or result parsing, which remain fully supported across all platforms.

- **Stateful signature schemes (XMSS and LMS)** are currently excluded from this project. Although Liboqs supports them, they are disabled by default and require hazardous experimental build flags to enable key generation and signing. These schemes are not part of the NIST standardisation process, and Liboqs explicitly warns that support may be removed in future releases if misused. Their inclusion within this project may be reconsidered in a future release if justified.

During the PoC evaluation, the following steps were taken to ensure complete and consistent testing coverage across all supported algorithms:

- All KEMs and digital signature algorithms provided by Liboqs were included in CPU and memory benchmarking.

- HQC variants were explicitly enabled using the framework’s `--enable-all-hqc-algs` configuration flag to ensure full inclusion despite being disabled by default upstream.

- Falcon variants were fully benchmarked for both CPU and memory performance. However, due to the inability to gather memory metrics for all Falcon variants, Falcon was excluded from the top ten performers calculations in the ARM memory results.

### KEM Algorithms Evaluated

| **Algorithm Name**        | **NIST Security Level** | **Required Enabling (*)** |
|---------------------------|:-----------------------:|:-------------------------:|
| BIKE-L1                   |            1            |                           |
| BIKE-L3                   |            3            |                           |
| BIKE-L5                   |            5            |                           |
| Classic-McEliece-348864   |            1            |                           |
| Classic-McEliece-348864f  |            1            |                           |
| Classic-McEliece-460896   |            3            |                           |
| Classic-McEliece-460896f  |            3            |                           |
| Classic-McEliece-6688128  |            5            |                           |
| Classic-McEliece-6688128f |            5            |                           |
| Classic-McEliece-6960119  |            5            |                           |
| Classic-McEliece-6960119f |            5            |                           |
| Classic-McEliece-8192128  |            5            |                           |
| Classic-McEliece-8192128f |            5            |                           |
| Kyber512                  |            1            |                           |
| Kyber768                  |            3            |                           |
| Kyber1024                 |            5            |                           |
| ML-KEM-512                |            1            |                           |
| ML-KEM-768                |            3            |                           |
| ML-KEM-1024               |            5            |                           |
| sntrup761                 |            2            |                           |
| FrodoKEM-640-AES          |            1            |                           |
| FrodoKEM-640-SHAKE        |            1            |                           |
| FrodoKEM-976-AES          |            3            |                           |
| FrodoKEM-976-SHAKE        |            3            |                           |
| FrodoKEM-1344-AES         |            5            |                           |
| FrodoKEM-1344-SHAKE       |            5            |                           |
| HQC-128                   |            1            |             *             |
| HQC-192                   |            3            |             *             |
| HQC-256                   |            5            |             *             |

### Digital Signature Algorithms Evaluated

| **Algorithm Name**         | **NIST Security Level** | **Required Enabling (*)** |
|----------------------------|:-----------------------:|:-------------------------:|
| Dilithium2                 |            2            |                           |
| Dilithium3                 |            3            |                           |
| Dilithium5                 |            5            |                           |
| ML-DSA-44                  |            2            |                           |
| ML-DSA-65                  |            3            |                           |
| ML-DSA-87                  |            5            |                           |
| Falcon-512                 |            1            |                           |
| Falcon-1024                |            5            |                           |
| Falcon-padded-512          |            1            |                           |
| Falcon-padded-1024         |            5            |                           |
| SPHINCS+-SHA2-128f-simple  |            1            |                           |
| SPHINCS+-SHA2-128s-simple  |            1            |                           |
| SPHINCS+-SHA2-192f-simple  |            3            |                           |
| SPHINCS+-SHA2-192s-simple  |            3            |                           |
| SPHINCS+-SHA2-256f-simple  |            5            |                           |
| SPHINCS+-SHA2-256s-simple  |            5            |                           |
| SPHINCS+-SHAKE-128f-simple |            1            |                           |
| SPHINCS+-SHAKE-128s-simple |            1            |                           |
| SPHINCS+-SHAKE-192f-simple |            3            |                           |
| SPHINCS+-SHAKE-192s-simple |            3            |                           |
| SPHINCS+-SHAKE-256f-simple |            5            |                           |
| SPHINCS+-SHAKE-256s-simple |            5            |                           |
| MAYO-1                     |            1            |                           |
| MAYO-2                     |            1            |                           |
| MAYO-3                     |            3            |                           |
| MAYO-5                     |            5            |                           |
| cross-rsdp-128-balanced    |            1            |                           |
| cross-rsdp-128-fast        |            1            |                           |
| cross-rsdp-128-small       |            1            |                           |
| cross-rsdp-192-balanced    |            3            |                           |
| cross-rsdp-192-fast        |            3            |                           |
| cross-rsdp-192-small       |            3            |                           |
| cross-rsdp-256-balanced    |            5            |                           |
| cross-rsdp-256-fast        |            5            |                           |
| cross-rsdp-256-small       |            5            |                           |
| cross-rsdpg-128-balanced   |            1            |                           |
| cross-rsdpg-128-fast       |            1            |                           |
| cross-rsdpg-128-small      |            1            |                           |
| cross-rsdpg-192-balanced   |            3            |                           |
| cross-rsdpg-192-fast       |            3            |                           |
| cross-rsdpg-192-small      |            3            |                           |
| cross-rsdpg-256-balanced   |            5            |                           |
| cross-rsdpg-256-fast       |            5            |                           |
| cross-rsdpg-256-small      |            5            |                           |
| OV-Is                      |            1            |                           |
| OV-Ip                      |            1            |                           |
| OV-III                     |            3            |                           |
| OV-V                       |            5            |                           |
| OV-Is-pkc                  |            1            |                           |
| OV-Ip-pkc                  |            1            |                           |
| OV-III-pkc                 |            3            |                           |
| OV-V-pkc                   |            5            |                           |
| OV-Is-pkc-skc              |            1            |                           |
| OV-Ip-pkc-skc              |            1            |                           |
| OV-III-pkc-skc             |            3            |                           |
| OV-V-pkc-skc               |            5            |                           |
| SNOVA_24_5_4               |            1            |                           |
| SNOVA_24_5_4_SHAKE         |            1            |                           |
| SNOVA_24_5_4_esk           |            1            |                           |
| SNOVA_24_5_4_SHAKE_esk     |            1            |                           |
| SNOVA_37_17_2              |            1            |                           |
| SNOVA_25_8_3               |            1            |                           |
| SNOVA_56_25_2              |            3            |                           |
| SNOVA_49_11_3              |            3            |                           |
| SNOVA_37_8_4               |            3            |                           |
| SNOVA_24_5_5               |            3            |                           |
| SNOVA_60_10_4              |            5            |                           |
| SNOVA_29_6_5               |            5            |                           |

## Evaluated OpenSSL Algorithms

### Algorithm Support Summary
All supported OpenSSL PQC and Hybrid-PQC algorithms were included in the Proof of Concept (PoC) evaluation across both TLS handshake and TLS speed testing categories. To provide performance baselines for comparison, various classical algorithms are also included in TLS benchmarking.

However, despite the introduction of multiple PQC schemes within OpenSSL 3.5.0, several limitations existed that affected their use in testing:

- **ML-DSA** and **SLH-DSA** were not supported by the OpenSSL `speed` utility, preventing their inclusion in cryptographic performance benchmarking.

- **SLH-DSA** was supported at the provider level (e.g., for certificate generation) but was not yet integrated into the OpenSSL TLS stack (`s_client`, `s_server`, `speed`). Its inclusion in TLS 1.3 remains under consideration in the [IETF draft specification](https://datatracker.ietf.org/doc/html/draft-reddy-tls-slhdsa-01). For the PoC, **SPHINCS+** from the OQS-Provider was used as a placeholder for stateless hash-based signatures during TLS testing.

- The **X448MLKEM1024** hybrid KEM was supported by OpenSSL’s `speed` tool but was not registered as a TLS group and was therefore excluded from handshake testing.

During the PoC evaluation:
- All algorithms supported for each category of TLS performance testing were evaluated.

- Unsupported PQC algorithms were substituted with OQS-Provider equivalents to maintain consistency across both handshake and speed tests.

- As part of the framework’s standard functionality, algorithms that were only compatible with specific TLS testing types (e.g., handshake-only or speed-only) were automatically included or excluded as appropriate.  

### KEM Algorithms Evaluated

| **Algorithm Name** | **Hybrid Algorithm (*)** | **TLS Handshake Test Support (*)** | **OpenSSL Speed Test Support (*)** |
|--------------------|:------------------------:|:----------------------------------:|:----------------------------------:|
| MLKEM512           |                          |                  *                 |                  *                 |
| MLKEM768           |                          |                  *                 |                  *                 |
| MLKEM1024          |                          |                  *                 |                  *                 |
| X25519MLKEM768     |             *            |                  *                 |                  *                 |
| X448MLKEM1024      |             *            |                                    |                  *                 |
| SecP256r1MLKEM768  |             *            |                  *                 |                  *                 |
| SecP384r1MLKEM1024 |             *            |                  *                 |                  *                 |

### Digital Signature Algorithms Evaluated

| **Algorithm Name** | **Hybrid Algorithm (*)** | **TLS Handshake Test Support (*)** | **OpenSSL Speed Test Support (*)** |
|--------------------|:------------------------:|:----------------------------------:|:----------------------------------:|
| MLDSA44            |                          |                  *                 |                                    |
| MLDSA65            |                          |                  *                 |                                    |
| MLDSA87            |                          |                  *                 |                                    |

### Classical Algorithms Evaluated

| **Algorithm Name** | **TLS Handshake Test Support (*)** | **OpenSSL Speed Test Support (*)** |
|--------------------|:----------------------------------:|:----------------------------------:|
| RSA-2048           |                  *                 |                  *                 |
| RSA-3072           |                  *                 |                  *                 |
| RSA-4096           |                  *                 |                  *                 |
| prime256v1         |                  *                 |                  *                 |
| secp384r1          |                  *                 |                  *                 |
| secp521r1          |                  *                 |                  *                 |

## Evaluated OQS-Provider Algorithms

### Algorithm Support Summary
All algorithms provided by the OQS-Provider that were compatible with the PQC-LEO framework were included in the Proof of Concept (PoC) evaluation for both TLS handshake and TLS speed testing. To provide a comprehensive evaluation, all algorithms supported by the OQS-Provider were enabled using configurations prompts presented by the frameworks automated setup script.

However, several limitations in OpenSSL 3.5.0 and the OQS-Provider affected which algorithms could be evaluated within each testing category:

- **HQC** Is disabled by default in both Liboqs and the OQS-Provider due to their current implementations not conforming to the latest specification, which includes important security fixes. As a result, HQC algorithms are excluded from all performance benchmarking unless explicitly enabled by the user using dedicated flags during the setup process.

- Certain digital signature scheme variations (e.g., **UOV**, **SNOVA**, and **CROSSrsdp256small**) were not compatible with the TLS 1.3 protocol as defined in [RFC 8446](https://datatracker.ietf.org/doc/html/rfc8446) and were therefore excluded from TLS handshake testing. These schemes remained available for TLS Speed benchmarking via the OpenSSL `speed` tool.

- In instances were a scheme is available within OpenSSL 3.5.0, OQS-Provider will disable their implementation of the scheme automatically.

During the PoC evaluation:
- All compatible **PQC** and **Hybrid-PQC** algorithms supported by the OQS-Provider were tested.

- All digital signatures disabled by default in OQS-Provider were re-enabled using options presented during the execution of the framework's setup script.

- HQC variants were explicitly enabled using the framework’s `--enable-all-hqc-algs` configuration flag to ensure full inclusion despite being disabled by default upstream.

- As part of the framework’s standard functionality, algorithms that were only compatible with specific TLS testing types (e.g., handshake-only or speed-only) were automatically included or excluded as appropriate.   

### KEM Algorithms Evaluated

| **Algorithm Name**   | **Hybrid Algorithm (*)** | **TLS Handshake Test Support (*)** | **OpenSSL Speed Test Support (*)** | **Required Enabling (*)** |
|----------------------|:------------------------:|:----------------------------------:|:----------------------------------:|:-------------------------:|
| frodo640aes          |                          |                  *                 |                  *                 |                           |
| frodo640shake        |                          |                  *                 |                  *                 |                           |
| frodo976aes          |                          |                  *                 |                  *                 |                           |
| frodo976shake        |                          |                  *                 |                  *                 |                           |
| frodo1344aes         |                          |                  *                 |                  *                 |                           |
| frodo1344shake       |                          |                  *                 |                  *                 |                           |
| p256_frodo640aes     |             *            |                  *                 |                  *                 |                           |
| x25519_frodo640aes   |             *            |                  *                 |                  *                 |                           |
| p256_frodo640shake   |             *            |                  *                 |                  *                 |                           |
| x25519_frodo640shake |             *            |                  *                 |                  *                 |                           |
| p384_frodo976aes     |             *            |                  *                 |                  *                 |                           |
| x448_frodo976aes     |             *            |                  *                 |                  *                 |                           |
| p384_frodo976shake   |             *            |                  *                 |                  *                 |                           |
| x448_frodo976shake   |             *            |                  *                 |                  *                 |                           |
| p521_frodo1344aes    |             *            |                  *                 |                  *                 |                           |
| p521_frodo1344shake  |             *            |                  *                 |                  *                 |                           |
| bikel1               |                          |                  *                 |                  *                 |                           |
| bikel3               |                          |                  *                 |                  *                 |                           |
| bikel5               |                          |                  *                 |                  *                 |                           |
| p256_bikel1          |             *            |                  *                 |                  *                 |                           |
| x25519_bikel1        |             *            |                  *                 |                  *                 |                           |
| p384_bikel3          |             *            |                  *                 |                  *                 |                           |
| x448_bikel3          |             *            |                  *                 |                  *                 |                           |
| p521_bikel5          |             *            |                  *                 |                  *                 |                           |
| p256_mlkem512        |             *            |                  *                 |                  *                 |                           |
| x25519_mlkem512      |             *            |                  *                 |                  *                 |                           |
| p384_mlkem768        |             *            |                  *                 |                  *                 |                           |
| x448_mlkem768        |             *            |                  *                 |                  *                 |                           |
| p521_mlkem1024       |             *            |                  *                 |                  *                 |                           |
| hqc128               |                          |                  *                 |                  *                 |             *             |
| hqc192               |                          |                  *                 |                  *                 |             *             |
| hqc256               |                          |                  *                 |                  *                 |             *             |


### Digital Signature Algorithms Evaluated

| **Algorithm Name**             | **Hybrid Algorithm (*)** | **TLS Handshake Test Support (*)** | **OpenSSL Speed Test Support (*)** | **Required Enabling (*)** |
|--------------------------------|:------------------------:|:----------------------------------:|:----------------------------------:|:-------------------------:|
| falcon512                      |                          |                  *                 |                  *                 |                           |
| falconpadded512                |                          |                  *                 |                  *                 |                           |
| falcon1024                     |                          |                  *                 |                  *                 |                           |
| falconpadded1024               |                          |                  *                 |                  *                 |                           |
| p256_falcon512                 |             *            |                  *                 |                  *                 |                           |
| rsa3072_falcon512              |             *            |                  *                 |                  *                 |                           |
| p256_falconpadded512           |             *            |                  *                 |                  *                 |                           |
| rsa3072_falconpadded512        |             *            |                  *                 |                  *                 |                           |
| p521_falcon1024                |             *            |                  *                 |                  *                 |                           |
| p521_falconpadded1024          |             *            |                  *                 |                  *                 |                           |
| sphincssha2128fsimple          |                          |                  *                 |                  *                 |                           |
| sphincssha2128ssimple          |                          |                  *                 |                  *                 |                           |
| sphincssha2192fsimple          |                          |                  *                 |                  *                 |                           |
| sphincssha2192ssimple          |                          |                  *                 |                  *                 |             *             |
| sphincssha2256fsimple          |                          |                  *                 |                  *                 |             *             |
| sphincssha2256ssimple          |                          |                  *                 |                  *                 |             *             |
| sphincsshake128fsimple         |                          |                  *                 |                  *                 |                           |
| sphincsshake128ssimple         |                          |                  *                 |                  *                 |             *             |
| sphincsshake192fsimple         |                          |                  *                 |                  *                 |             *             |
| sphincsshake192ssimple         |                          |                  *                 |                  *                 |             *             |
| sphincsshake256fsimple         |                          |                  *                 |                  *                 |             *             |
| sphincsshake256ssimple         |                          |                  *                 |                  *                 |             *             |
| p256_sphincssha2128fsimple     |             *            |                  *                 |                  *                 |                           |
| rsa3072_sphincssha2128fsimple  |             *            |                  *                 |                  *                 |                           |
| p256_sphincssha2128ssimple     |             *            |                  *                 |                  *                 |                           |
| rsa3072_sphincssha2128ssimple  |             *            |                  *                 |                  *                 |                           |
| p384_sphincssha2192fsimple     |             *            |                  *                 |                  *                 |                           |
| p384_sphincssha2192ssimple     |             *            |                  *                 |                  *                 |                           |
| p521_sphincssha2256fsimple     |             *            |                  *                 |                  *                 |             *             |
| p521_sphincssha2256ssimple     |             *            |                  *                 |                  *                 |             *             |
| p256_sphincsshake128fsimple    |             *            |                  *                 |                  *                 |                           |
| rsa3072_sphincsshake128fsimple |             *            |                  *                 |                  *                 |                           |
| p256_sphincsshake128ssimple    |             *            |                  *                 |                  *                 |             *             |
| rsa3072_sphincsshake128ssimple |             *            |                  *                 |                  *                 |             *             |
| p384_sphincsshake192fsimple    |             *            |                  *                 |                  *                 |             *             |
| p384_sphincsshake192ssimple    |             *            |                  *                 |                  *                 |             *             |
| p521_sphincsshake256fsimple    |             *            |                  *                 |                  *                 |             *             |
| p521_sphincsshake256ssimple    |             *            |                  *                 |                  *                 |             *             |
| mayo1                          |                          |                  *                 |                  *                 |                           |
| mayo2                          |                          |                  *                 |                  *                 |                           |
| mayo3                          |                          |                  *                 |                  *                 |                           |
| mayo5                          |                          |                  *                 |                  *                 |                           |
| p256_mayo1                     |             *            |                  *                 |                  *                 |                           |
| p256_mayo2                     |             *            |                  *                 |                  *                 |                           |
| p384_mayo3                     |             *            |                  *                 |                  *                 |                           |
| p521_mayo5                     |             *            |                  *                 |                  *                 |                           |
| CROSSrsdp128balanced           |                          |                  *                 |                  *                 |                           |
| CROSSrsdp128fast               |                          |                  *                 |                  *                 |             *             |
| CROSSrsdp128small              |                          |                  *                 |                  *                 |             *             |
| CROSSrsdp192balanced           |                          |                  *                 |                  *                 |             *             |
| CROSSrsdp192fast               |                          |                  *                 |                  *                 |             *             |
| CROSSrsdp192small              |                          |                  *                 |                  *                 |             *             |
| CROSSrsdp256small              |                          |                  *                 |                  *                 |             *             |
| CROSSrsdpg128balanced          |                          |                  *                 |                  *                 |             *             |
| CROSSrsdpg128fast              |                          |                  *                 |                  *                 |             *             |
| CROSSrsdpg128small             |                          |                  *                 |                  *                 |             *             |
| CROSSrsdpg192balanced          |                          |                  *                 |                  *                 |             *             |
| CROSSrsdpg192fast              |                          |                  *                 |                  *                 |             *             |
| CROSSrsdpg192small             |                          |                  *                 |                  *                 |             *             |
| CROSSrsdpg256balanced          |                          |                  *                 |                  *                 |             *             |
| CROSSrsdpg256fast              |                          |                  *                 |                  *                 |             *             |
| CROSSrsdpg256small             |                          |                                    |                  *                 |             *             |
| OV_Is                          |                          |                                    |                  *                 |             *             |
| OV_Ip                          |                          |                                    |                  *                 |             *             |
| OV_III                         |                          |                                    |                  *                 |             *             |
| OV_V                           |                          |                                    |                  *                 |             *             |
| OV_Is_pkc                      |                          |                                    |                  *                 |                           |
| OV_Ip_pkc                      |                          |                  *                 |                  *                 |                           |
| OV_III_pkc                     |                          |                                    |                  *                 |             *             |
| OV_V_pkc                       |                          |                                    |                  *                 |             *             |
| OV_Is_pkc_skc                  |                          |                                    |                  *                 |                           |
| OV_Ip_pkc_skc                  |                          |                  *                 |                  *                 |                           |
| OV_III_pkc_skc                 |                          |                                    |                  *                 |             *             |
| OV_V_pkc_skc                   |                          |                                    |                  *                 |             *             |
| p256_OV_Is                     |             *            |                                    |                  *                 |             *             |
| p256_OV_Ip                     |             *            |                                    |                  *                 |             *             |
| p384_OV_III                    |             *            |                                    |                  *                 |             *             |
| p521_OV_V                      |             *            |                                    |                  *                 |             *             |
| p256_OV_Is_pkc                 |             *            |                                    |                  *                 |                           |
| p256_OV_Ip_pkc                 |             *            |                  *                 |                  *                 |                           |
| p384_OV_III_pkc                |             *            |                                    |                  *                 |             *             |
| p521_OV_V_pkc                  |             *            |                                    |                  *                 |             *             |
| p256_OV_Is_pkc_skc             |             *            |                                    |                  *                 |                           |
| p256_OV_Ip_pkc_skc             |             *            |                  *                 |                  *                 |                           |
| p384_OV_III_pkc_skc            |             *            |                                    |                  *                 |             *             |
| p521_OV_V_pkc_skc              |             *            |                                    |                  *                 |             *             |
| p256_mldsa44                   |             *            |                  *                 |                  *                 |             *             |
| rsa3072_mldsa44                |             *            |                  *                 |                  *                 |             *             |
| p384_mldsa65                   |             *            |                  *                 |                  *                 |             *             |
| p521_mldsa87                   |             *            |                  *                 |                  *                 |             *             |
| snova2454                      |                          |                  *                 |                  *                 |                           |
| snova2454shake                 |                          |                                    |                  *                 |             *             |
| snova2454esk                   |                          |                  *                 |                  *                 |                           |
| snova2454shakeesk              |                          |                                    |                  *                 |             *             |
| snova37172                     |                          |                  *                 |                  *                 |                           |
| snova2583                      |                          |                                    |                  *                 |             *             |
| snova56252                     |                          |                                    |                  *                 |             *             |
| snova49113                     |                          |                                    |                  *                 |             *             |
| snova3784                      |                          |                                    |                  *                 |             *             |
| snova2455                      |                          |                  *                 |                  *                 |                           |
| snova60104                     |                          |                                    |                  *                 |             *             |
| snova2965                      |                          |                  *                 |                  *                 |                           |
| p256_snova2454                 |             *            |                  *                 |                  *                 |                           |
| p256_snova2454shake            |             *            |                                    |                  *                 |             *             |
| p256_snova2454esk              |             *            |                  *                 |                  *                 |                           |
| p256_snova2454shakeesk         |             *            |                                    |                  *                 |             *             |
| p256_snova37172                |             *            |                  *                 |                  *                 |                           |
| p256_snova2583                 |             *            |                                    |                  *                 |             *             |
| p384_snova56252                |             *            |                                    |                  *                 |             *             |
| p384_snova49113                |             *            |                                    |                  *                 |             *             |
| p384_snova3784                 |             *            |                                    |                  *                 |             *             |
| p384_snova2455                 |             *            |                  *                 |                  *                 |                           |
| p521_snova60104                |             *            |                                    |                  *                 |             *             |
| p521_snova2965                 |             *            |                  *                 |                  *                 |                           |
