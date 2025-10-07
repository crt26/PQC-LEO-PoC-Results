# Top Performers Selection Criteria

## Document Overview
This document provides the selection criteria used to determine the top performing algorithms presented in the paper's Proof of Concept (PoC) evaluation for the PQC-LEO framework. While the PoC tested all algorithms supported by the framework across all testing categories, only the top tne performed were displayed in the paper for each category. This approach was chosen to maintain clarity and spacing requirements whilst still demonstrating the capabilities of PQC-LEO.

The selection criteria for determining the top performers varied between testing categories. The following sections describe the ranking methodology applied for each performance area. Copies of the tables presenting this data in the paper can be found in the `Top_Performer_Tables` directory of this repository.

The document contains descriptions of the selection criteria used in the paper for the following testing categories:

- Computational Performance Testing
- TLS Handshake Testing
- TLS Speed Testing

## Computational Performance Selection Criteria
In CPU testing, algorithms were ranked by calculating the lowest average operation time across the three operations. The displayed tables were filtered to include only the total iterations, average operation time in microseconds, and average CPU cycles for each algorithm's operations. In memory testing, algorithms were ranked according to the lowest average peak memory footprint across the three operations. The displayed tables were filtered to display only the memory Heap, extHeap, and Stack values for each operation.

For the purposes of this proof-of-concept, in instances where both standardised and non-standardised implementations of a given scheme were available, only the standardised version was included within the top-performing calculations. Additionally, on the ARM system, all instances of Falcon were excluded from the top-ten memory performance rankings due to some of its variants not being supported by the Valgrind memory profiler.

## TLS Handshake Selection Criteria 
In the TLS handshake testing, the top ten performing algorithms were selected based on the highest number of TLS connections in real-time during the testing window. Real-time measurements were used over connections in user-time to provide a more realistic representation of algorithmic performance in real-world deployments. This is due to the metric capturing system-level delays and communication overheads between the two testing devices. The displayed tables were filtered to include only the number of successful connections measured in real-time for first use of a session-ID.

## TLS Speed Selection Criteria
TLS speed testing was filtered to report cryptographic operation throughput and was chosen over individual operation timing metrics to better reflect cryptographic performance under sustained loads. The top ten performing algorithms were selected by calculating the highest average performance across the three cryptographic operations.