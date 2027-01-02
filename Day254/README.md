# Day 254

Notes reading [Doc 1](../Doc001.md).

* p.4601
  - `FRINT<r>`: Floating-point round to integral value (predicated)
    `N`: to nearest, with ties to even
    `A`: to nearest, with ties away from zero
    `M`: toward minus Infinity
    `P`: toward plus Infinity
    `Z`: toward zero
    `I`: current `FPCR` rounding mode
    `X`: current `FPCR` rounding mode, signalling inexact

* p.4610
  - `FRSQRTE`: Floating-point reciprocal square root estimate (unpredicated)

* p.4612
  - `FRSQRTS`: Floating-point reciprocal square root step (unpredicated)

* p.4614
  - `FSCALE`: Floating-point adjust exponent (predicated)

* p.4616
  - `FSQRT`: Floating-point square root (predicated)

* p.4618
  - `FSUB` (immediate): Floating-point subtract immediate (predicated)

* p.4620
  - `FSUB` (vectors, predicated): Floating-point subtract (predicated)

* p.4622
  - `FSUB` (vectors, unpredicated): Floating-point subtract (unpredicated)

* p.4624
  - `FSUBR` (immediate): Floating-point reversed subtract from immediate (predicated)

* p.4626
  - `FSUBR` (vectors): Floating-point reversed subtract (predicated)

* p.4628
