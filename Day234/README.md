# Day 234

Notes reading [Doc 1](../Doc001.md).

* p.4277
  - `COMPACT`: Copy Active vector elements to lower-numbered elements

* p.4279
  - `CPY` (immediate, zeroing): Copy signed integer immediate to vector elements (zeroing)

* p.4281
  - `CPY` (immediate, merging): Copy signed integer immediate to vector elements (merging)

* p.4282
  - `MOVPRFX` instruction

* p.4284
  - `CPY` (scalar): Copy general-purpose register to vector elements (predicated)

* p.4286
  - `CPY` (`SIMD&FP` scalar): Copy `SIMD&FP` scalar register to vector elements (predicated)

* p.4288
  - `CTERMEQ`, `CTERMNE`: Compare and terminate loop

* p.4290
  - `DECB`, `DECD`, `DECH`, `DECW` (scalar): Decrement scalar by multiple of predicate constraint element count

* p.4293
  - `DECD`, `DECH`, `DECW` (vector): Decrement vector by multiple of predicate constraint element count

* p.4296
  - `DECP` (scalar): Decrement scalar by count of true predicate elements

* p.4298
  - `DECP` (vector): Decrement vector by count of true predicate elements

* p.4300
