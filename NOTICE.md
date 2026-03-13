# Notice of Correction

## Summary
A bug present in **PQC-LEO v0.4.0** within the result parsing scripts affected the averaging of **session ID reuse results for classical TLS handshake testing**.

Additionally, parsed **MLDSA TLS handshake results for the x86 machine** were unintentionally omitted from the original PoC repository upload.

## Impact
These issues **do not affect the results presented in the paper**.

- The PoC top-performer tables only used **session ID first-use handshake results**, which were unaffected.
- The **MLDSA results used in the paper calculations were correct** and were simply missing from the repository upload.

## Resolution
The repository data has been updated to:

- Correct the averaging of classical TLS session reuse results.
- Updates were made to the classical TLS handshake sorted results spreadsheets with the corrected data.
- Restore the missing MLDSA TLS handshake results for the x86 platform.

The parsing issue will be fully resolved in a hotfix to PQC-LEO (version 0.4.2).
