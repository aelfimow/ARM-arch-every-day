# Day 232

Notes reading [Doc 1](../Doc001.md).

* p.4223
  - `CLASTB` (scalar): Conditionally extract last element to general-purpose register

* p.4225
  - `CLASTB` (`SIMD&FP` scalar): Conditionally extract last element to `SIMD&FP` scalar register

* p.4227
  - `CLASTB` (vectors): Conditionally extract last element to vector register

* p.4229
  - `CLS`: Count leading sign bits (predicated)

* p.4231
  - `CLZ`: Count leading zero bits (predicated)

* p.4233
  - `CMLA` (vectors): Complex integer multiply-add

* p.4236
  - `CMLA` (indexed): Complex integer multiply-add by indexed element

* p.4239
  - `CMP<cc>` (immediate): Compare vector to immediate
    - `EQ`: equal
    - `GE`: signed greater than or equal
    - `GT`: signed greater than
    - `HI`: unsigned higher than
    - `HS`: unsigned higher than or same
    - `LE`: signed less than or equal
    - `LO`: unsigned lower than
    - `LS`: unsigned lower than or same
    - `LT`: signed less than
    - `NE`: not equal

* p.4246
  - `CMP<cc>` (wide elements): Compare vector to 64-bit wide elements
    - `EQ`: equal
    - `GE`: signed greater than or equal
    - `GT`: signed greater than
    - `HI`: unsigned higher than
    - `HS`: unsigned higher than or same
    - `LE`: signed less than or equal
    - `LO`: unsigned lower than
    - `LS`: unsigned lower than or same
    - `LT`: signed less than
    - `NE`: not equal

* p.4253
