# DEX-MVP

**Category:** Reverse Engineering · **Author:** jjch0 · **Solved by:** Team leader

## Challenge

Find the input accepted by the supplied Android APK, `vm-ihack.apk`.

## Solution

The checker was in `lib/x86_64/libnmmp.so`, inside the APK. Its validation logic used a custom virtual machine. The report describes extracting bytecode at offset `0xc40` with length `0x122b * 2` and implementing an interpreter for its register assignments, array operations, arithmetic, bit operations, and branches.

The solver modeled 54 printable input characters as symbolic values and used Z3 to satisfy 114 checks. The reported run found a satisfying input and found no alternative printable solution under the same constraints. A concrete replay reportedly passed all 114 checks. These results were reported from an earlier run and were not rerun during preparation of this repository; the original APK is not included.

```text
INPUT: ihack{w3ll_d0n3_y0u_br34k_th3_dex_vmp___mirai_is_here}
Checks passed: 114
```

## Flag

`ihack{w3ll_d0n3_y0u_br34k_th3_dex_vmp___mirai_is_here}`
