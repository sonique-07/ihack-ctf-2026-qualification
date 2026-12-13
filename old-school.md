# OLD SCHOOL

**Category:** Cryptography · **Author:** kokon

## Solution

The RSA ciphertext could be recovered by taking an exact integer cube root. This works when the plaintext cubed is smaller than the RSA modulus, so encryption did not wrap modulo `n`: `m^3 < n` implies `c = m^3` and an integer cube root returns `m` directly. The source report describes using the challenge ciphertext and decoding the resulting message; the archive is not included here.

## Flag

`ihack{7c43163ae5dcb9cf5013bbb675de48014d8ec11a13914038a665d0e8673f1534}`
