# Day 233

Notes reading [Doc 1](../Doc001.md).

* p.4253
  - `CMP<cc>` (vectors): Compare vectors
    - `EQ`: equal
    - `GE`: signed greater than or equal
    - `GT`: signed greater than
    - `HI`: unsigned higher than
    - `HS`: unsigned higher than or same
    - `NE`: not equal

* p.4258
  - `CMPLE` (vectors): Compare signed less than or equal to vector, setting the condition flags

* p.4260
  - `CMPLO` (vectors): Compare unsigned lower than vector, setting the condition flags

* p.4262
  - `CMPLS` (vectors): Compare unsigned lower than or same as vector, setting the condition flags

* p.4264
  - `CMPLT` (vectors): Compare signed less than vector, setting the condition flags

* p.4266
  - `CNOT`: Logically invert boolean condition (predicated)

* p.4268
  - `CNT`: Count non-zero bits (predicated)

* p.4270
  - `CNTB`, `CNTD`, `CNTH`, `CNTW`: Set scalar to multiple of predicate constraint element count

* p.4273
  - `CNTP` (predicate): Set scalar to count of true predicate elements

* p.4275
  - `CNTP` (predicate as counter): Set scalar to count from predicate-as-counter

* p.4277
