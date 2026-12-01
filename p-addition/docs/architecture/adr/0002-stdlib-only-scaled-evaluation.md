# ADR 0002: Standard library only, scaled evaluation of p-addition

## Status

Accepted.

## Context

The direct formula `(a^p + b^p)^(1/p)` overflows for large arguments or large
`|p|`, and readers should be able to run the code without installing packages.

## Decision

`pdodawanie.py` imports only `argparse` and `math`. `padd` divides every
argument by `m = max(x)` for `p > 0` or `m = min(x)` for `p < 0`, sums the
scaled powers with `math.fsum`, and returns `m · exp(log(s)/p)`. `_exp` returns
`inf` instead of raising `OverflowError`. `p = ±inf` returns the maximum or
minimum directly.

## Consequences

- No dependency for the core module; figures still need `matplotlib` and `numpy`.
- Every scaled term lies in `(0, 1]`, so intermediate powers do not overflow.
- The result is `inf` only when the true result exceeds the `float` range.

## Evidence

- `p-dodawanie/pdodawanie.py`: module docstring, `padd`, `_exp`.
- `p-dodawanie/test_pdodawanie.py::test_duze_wartosci_bez_przepelnienia`, `test_granice`.
