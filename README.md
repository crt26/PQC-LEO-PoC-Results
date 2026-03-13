# PQC-LEO-PoC-Results <!-- omit from toc -->

## Repository Overview <!-- omit from toc -->
This repository contains the complete performance results gathered during a Proof of Concept (PoC) demonstration for the [PQC-LEO](https://github.com/crt26/PQC-LEO) framework. This PoC was included in the following publication which formally introduces the PQC-LEO evaluation framework:

[PQC-LEO: An Evaluation Framework for Post-Quantum Cryptographic Algorithms](https://doi.org/10.1109/TPS-ISA67132.2025.00033)

The repository contains the following data:

| **Category**           | **Description**                                                                                           |
|------------------------|-----------------------------------------------------------------------------------------------------------|
| Framework_Results_CSVs | Both the parsed and un-parsed performance data collected using the framework's automated testing scripts. |
| Sorted_Results         | Performance data converted to Excel spreadsheet file types with table formatting for easy review.         |
| Top_Performer_Tables   | Copies of the Top performer tables displayed in the paper as part of the PoC.                             |

This repository serves as a point of reference for the experimentation performed in the paper, containing the full set of results and processed data used in its evaluation. The following sections of this README provide an overview of the evaluation environment and testing methodology described in the paper, a summary of the repository’s directory structure, and links to additional documentation and related resources.

### Notice of Correction
A bug present in PQC-LEO version 0.4.0 within the result parsing scripts affected the accuracy of the averaged session ID reuse results in classical TLS handshake testing. Additionally, parsed MLDSA TLS handshake results for the x86 machine have been restored, as they were unintentionally omitted from the original PoC repository upload.

These issues **do not affect the results presented in the paper**, as only session ID first-use handshake results were included in the PoC top-performer tables, and the MLDSA results used in the paper’s calculations were correct.

For the sake of accuracy and reproducibility, the results contained in this repository have been **updated with the corrected averaged values**.

The parsing issue will be fully resolved in a **hotfix** to PQC-LEO (version 0.4.2).

For additional details, please refer to the following document:

[NOTICE of Correction](./NOTICE.md)

## Proof of Concept
The Proof of Concept (PoC) evaluation demonstrated the capabilities of the PQC-LEO framework across multiple testing categories, capturing performance metrics for all supported algorithm types:

- Computational Performance Testing – Measured CPU and memory performance for PQC algorithms.
- TLS Handshake Testing – Evaluated handshake latency for PQC, Hybrid-PQC, and classical cipher suites.
- TLS Speed Testing – Measured TLS data throughput for PQC and Hybrid-PQC configurations.

While the PoC tested all algorithms supported by the framework across all testing categories, only the top ten performers were displayed in the paper for each category. This approach was chosen to maintain clarity and spacing requirements whilst still demonstrating the capabilities of PQC-LEO.

## Evaluation Environment

### Testing Environment
The Proof of Concept (PoC) evaluation was conducted to validate the practical capabilities of the PQC-LEO framework across both x86 and ARM architectures. All evaluations were performed using the framework’s automated setup, testing, and parsing scripts, with no manual modification of results beyond optional configuration flags.

- Each system was prepared with clean installations and minimal configuration to demonstrate automated environment preparation.
- Tests were conducted with [PQC-LEO framework version 0.4.0](https://github.com/crt26/PQC-LEO/releases/tag/v0.4.0), including all algorithms supported in the release.
- Identical hardware models were used for multi-device tests within each architecture.
- A Netgear GS308T switch was used to connect devices in TLS Performance Testing.

>**Note:** The source code for PQC-LEO version 0.4.0 was released under the project’s previous name, PQC-Evaluation-Tools. The naming was updated to PQC-LEO beginning with version 0.4.1.

### Testing Machine Specifications
**x86 Machine:**
- Machine Model - HP EliteDesk 800 G3 Mini 35w
- CPU - Intel i5-6500T, 4 cores @ 2.5GHz
- RAM - 8GB DDR4 @ 2133MT/s
- Operating System - Debian 12.11
- Compiler - gcc (12.2.0)

**ARM Machine:**
- Machine Model - Raspberry Pi 4 Model B
- CPU - Broadcom BCM2711 Cortex-A72 (ARM v8), 4 cores @ 1.8GHz
- RAM - 4GB LPDDR4 @ 3200MT/s
- Operating System - Raspberry Pi OS Lite (64-bit)
- Compiler - gcc (12.2.0)

### Project Dependency Versions
The following is the version details of the dependencies used in version 0.4.0 of the PQC-LEO framework:

| **Dependency** | **Version Context**    | **Commit SHA**                             | **Notes**                                      |
|----------------|------------------------|--------------------------------------------|------------------------------------------------|
| Liboqs         | Post-0.13.0            | `9aa76bc1309a9bc10061ec3aa07d727c030c9a86` | Commit after 0.13.0 release, before 0.14.0     |
| OQS-Provider   | Post-0.9.0             | `2cc8dd3d3ef8764fa432f87a0ae15431d86bfa90` | Commit after 0.9.0 release                     |
| OpenSSL        | Official release 3.5.0 | N/A                                        | Downloaded as a fixed release tarball          |
| pqax           | Always latest          | N/A                                        | Pulled from latest main branch at install time |

## Testing Methodologies
All tests were executed on both architectures using PQC-LEO’s automated testing scripts. Each test was repeated three times per platform, with parsed CSVs containing individual and averaged results.

**Computational Performance Testing:**  
The computational performance benchmarking evaluated the CPU and memory requirements of all supported PQC KEM and digital signature algorithms available in Liboqs. Each type of computational performance test was conducted over three runs, and the collected results are averaged across them. On both x86 and ARM systems, the Liboqs library was compiled to link to the OpenSSL 3.5.0 build generated by the framework's setup script. The x86 build used default build flags and the ARM system used build flags to utilise the ARM PMU via the PQAX library.

**TLS Performance Testing:**  
To demonstrate the framework's ability to conduct real-world performance testing using physical network connections, two separate devices were used for each architecture category. The machines were connected via Ethernet through a Netgear GS308T switch. TLS handshake evaluations measured network latency when performing empty TLS handshakes for both initial use and reuse of a session ID, each within a 30-second testing window. TLS speed testing was also conducted over a 30-second testing window for both PQC and Hybrid-PQC algorithms. Both categories of testing were conducted over three iterations, with results averaged across the runs.

## Results Directory Structure
The following table provides an overview of how the results data is organised within the PoC repository:

| **Folder**              | **Description**                                                                                                                                                                                 |
|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Docs/                   | Contains supplementary documentation for the PoC repository.                                                                                                                                    |
| Framework_Results_CSVs/ | Core data output from the PQC-LEO framework. Includes both **Performance Results** (parsed CSVs ready for analysis) and **Unparsed Results** (raw CSV outputs directly from the testing tools). |
| Sorted_Results/         | Processed Excel (`.xlsx`) files containing structured and formatted versions of the parsed results for easy review.                                                                             |
| Top_Performer_Tables/   | Copies of the top-ten performer tables presented in the paper’s Proof of Concept section.                                                                                                       |

## Additional Documentation
The following documents provide additional details that may be useful when reviewing the data held in this repository.


| Document | Description |
| --------- | ------------ |
| [**Top Performers Selection Criteria**](Docs/top_performers_criteria.md) | Explains the ranking criteria used to identify the top-performing algorithms displayed in the paper. |
| [**Evaluated Algorithms**](Docs/evaluated_algorithms.md) | Lists all algorithms evaluated as part of the Proof of Concept demonstration. |
| [**Performance Metrics Guide**](Docs/performance_metrics_guide.md) | Describes the collected performance data and its organisation within the `Framework_Results_CSVs` directory. |
