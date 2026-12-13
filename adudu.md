# ADUDU

**Category:** Forensics · **Author:** kokon

## Solution overview

The challenge involved a packet capture. The report’s analysis had two parts:

1. Examine search requests and use response timing to recover positions and characters from a sequence.
2. Recover a weak RSA private exponent from the TLS certificate, decrypt the RSA key exchange, derive TLS 1.2 session keys, and use TShark with the resulting key log to inspect the protected conversation and decode its final part.

The report appendix includes a Python reconstruction using TShark output, `cryptography`, and TLS 1.2 PRF logic. It searches small factors below 100,000 and validates the recovered premaster secret length before writing a `tls.keys` file. The PCAPNG and script dependencies are not included here, so the reconstruction is not runnable from this repository alone.

## Flag

`ihack{1_know_1ts_p4in_br0_but_1ts_j0b_dut13s_th4nks_f0r_y0ur_dedicat10n}`
