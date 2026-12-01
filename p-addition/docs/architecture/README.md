# Architecture: new mathematical operations

This document describes how the repository is built, following the arc42
template. The project README ([../../README.md](../../README.md)) and the
operation document ([../../p-dodawanie/README.md](../../p-dodawanie/README.md),
in Polish) describe the mathematics.

## 1. Introduction and goals

The repository collects mathematical operations with applications in physics
and engineering. It contains 1 operation, p-addition (`p-dodawanie`):

```
a ⊕ₚ b = (a^p + b^p)^(1/p)
```

For the operation the repository delivers a definition and glossary, properties
with tests, applications with sources, figures, an interactive page and Python
code (`README.md`, section "What the directory of one operation contains").

Quality goals, in priority order:

| Priority | Goal | How the repository meets it |
|---|---|---|
| 1 | Correct results over the whole parameter range | `padd` scales arguments to avoid overflow; tests cover limits and large values. |
| 2 | Every stated property and example is checked | `p-dodawanie/test_pdodawanie.py` tests properties W1–W10 and the numeric examples of the operation document. |
| 3 | Zero-setup use | `pdodawanie.py` needs only the Python standard library; `demo.html` loads nothing from the network. |

## 2. Constraints

| Constraint | Source |
|---|---|
| Core module uses only the Python standard library (`argparse`, `math`) | `p-dodawanie/pdodawanie.py` |
| Figures need `matplotlib` and `numpy` | `p-dodawanie/rysunki.py` docstring |
| Tests need `pytest`; CI uses Python 3.14 | `.github/workflows/ci.yml` |
| Arguments are positive and finite; `p ≠ 0` | `_sprawdz_argumenty`, `padd` in `p-dodawanie/pdodawanie.py` |
| Operation documents are written in Polish, in controlled Polish | `README.md`, sections "New mathematical operations" and "Text style" |
| Licence: MIT | `LICENSE` |

## 3. Context and scope

```mermaid
%%{init: {"flowchart": {"curve": "stepAfter"}, "themeVariables": {"fontFamily": "Helvetica, Arial, sans-serif"}}}%%
flowchart LR
    READER["Reader (engineer, student)"] -->|"reads"| DOCS["README.md, README.pl.md, p-dodawanie/README.md"]
    READER -->|"python3 pdodawanie.py P A B"| CLI["p-dodawanie/pdodawanie.py"]
    READER -->|"opens in browser"| DEMO["p-dodawanie/demo.html"]
    DEV["Contributor"] -->|"python3 rysunki.py"| FIG["p-dodawanie/rysunki.py"]
    FIG -->|"imports padd"| CLI
    FIG -->|"uses"| MPL["matplotlib and numpy"]
    FIG -->|"writes SVG"| IMG["p-dodawanie/img/*.svg"]
    DOCS -->|"embeds"| IMG
    GH["GitHub Actions"] -->|"pytest"| CLI
```

Out of scope: a Python package on PyPI and a second operation. The root README
table lists 1 operation.

## 4. Solution strategy

- **One directory per operation**, each with the same 5 parts. See
  [ADR 0001](adr/0001-one-directory-per-operation.md).
- **Standard library only, scaled evaluation.** `padd` divides by the largest
  (for `p > 0`) or smallest (for `p < 0`) argument before taking powers. See
  [ADR 0002](adr/0002-stdlib-only-scaled-evaluation.md).
- **Self-contained interactive page.** See [ADR 0003](adr/0003-self-contained-demo-page.md).
- **Controlled Polish for operation documents, English entry README.** See
  [ADR 0004](adr/0004-controlled-polish-documents-english-entry.md).

## 5. Building block view

```mermaid
%%{init: {"flowchart": {"curve": "stepAfter"}, "themeVariables": {"fontFamily": "Helvetica, Arial, sans-serif"}}}%%
flowchart TB
    CORE["pdodawanie.py: padd, srednia_potegowa, dopasuj_p, _main"]
    TEST["test_pdodawanie.py"]
    FIGS["rysunki.py"]
    DEMO["demo.html (inline JavaScript)"]
    DOC["p-dodawanie/README.md"]
    IMG["img/*.svg"]
    TEST -->|"imports"| CORE
    FIGS -->|"imports padd, srednia_potegowa"| CORE
    FIGS -->|"writes"| IMG
    DOC -->|"embeds"| IMG
    DOC -->|"links"| DEMO
```

| Building block | Responsibility | File |
|---|---|---|
| `padd(*x, p)` | p-addition of 2 or more arguments; `p = ±inf` returns max or min; overflow returns `inf` | `p-dodawanie/pdodawanie.py` |
| `srednia_potegowa(*x, p)` | Power mean; `p = 0` returns the geometric mean | `p-dodawanie/pdodawanie.py` |
| `dopasuj_p(a, b, c)` | Finds `p` with `padd(a, b, p=p) = c` by bisection for an absolute value of `p` from `1e-6` to `1e3` | `p-dodawanie/pdodawanie.py` |
| `_main()` | Command-line interface: `python3 pdodawanie.py P A B [C ...]` | `p-dodawanie/pdodawanie.py` |
| Tests | 23 test functions, several parametrised | `p-dodawanie/test_pdodawanie.py` |
| Figure script | Writes 6 SVG files into `img/`; an optional argument gives a directory for PNG previews | `p-dodawanie/rysunki.py` |
| Interactive page | Chart of the result against `p`, isoline through `(a, b)`, calculator of applications | `p-dodawanie/demo.html` |
| Overview diagrams | English and Polish SVG diagrams used by the root READMEs | `docs/diagrams/p-dodawanie.svg`, `docs/diagrams/p-dodawanie.pl.svg` |

## 6. Runtime view

Main flow: command-line call `python3 pdodawanie.py -2 3 4`.

```mermaid
%%{init: {"sequence": {"rightAngles": true}, "themeVariables": {"fontFamily": "Helvetica, Arial, sans-serif"}}}%%
sequenceDiagram
    participant U as User
    participant M as _main
    participant P as padd
    participant S as _sprawdz_argumenty
    U->>M: python3 pdodawanie.py -2 3 4
    M->>M: argparse gives p = -2.0 and x = [3.0, 4.0]
    M->>P: padd(3.0, 4.0, p=-2.0)
    P->>S: check count and positivity
    S-->>P: ok or ValueError
    P->>P: m = min(x) because p is negative
    P->>P: s = fsum((v/m)^p), result = m * exp(log(s)/p)
    P-->>M: 2.4
    M-->>U: prints 2.4
```

## 7. Deployment view

The code runs from a source checkout; nothing is packaged.

| Environment | Command | Notes |
|---|---|---|
| Local tests | `cd p-dodawanie && python3 -m pytest -q test_pdodawanie.py` | `README.md`, section "Running the tests" |
| Local figures | `python3 rysunki.py` in `p-dodawanie/` | Overwrites `img/*.svg` |
| Interactive page | `xdg-open demo.html` | Static file; no server |
| GitHub Actions | `.github/workflows/ci.yml`, job `test` | `ubuntu-latest`, Python 3.14, `pip install pytest`, tests in `p-dodawanie/`, permissions `contents: read`; on push to `main` and on pull requests |

## 8. Crosscutting concepts

- **Input validation.** `_sprawdz_argumenty` requires at least 2 arguments, each
  positive and finite; `padd` rejects `p = 0` and `NaN`. Errors are `ValueError`
  with Polish messages.
- **Numerical range.** Scaling by `max(x)` or `min(x)` keeps every term in
  `(0, 1]`; `math.fsum` sums the terms; `_exp` maps `OverflowError` to `inf`.
- **Reproducible SVG.** `rysunki.py` saves with `metadata={"Date": None}`, so
  regenerated files do not differ only by a timestamp.
- **Accessibility.** SVG charts in `demo.html` and `docs/diagrams/*.svg` carry
  `role="img"` and an `aria-label`.
- **Language.** Identifiers and documents of the operation are Polish; the root
  `README.md` and commit messages since `54b603a` are English.

## 9. Architecture decisions

- [ADR 0001: One directory per operation](adr/0001-one-directory-per-operation.md)
- [ADR 0002: Standard library only, scaled evaluation of p-addition](adr/0002-stdlib-only-scaled-evaluation.md)
- [ADR 0003: Self-contained interactive page](adr/0003-self-contained-demo-page.md)
- [ADR 0004: Controlled Polish for operation documents, English entry README](adr/0004-controlled-polish-documents-english-entry.md)

## 10. Quality requirements

| Scenario | Measure | Check |
|---|---|---|
| Large arguments | No overflow | `test_duze_wartosci_bez_przepelnienia` |
| `p → ±inf` | Result equals max or min | `test_granice` |
| Invalid input (fewer than 2 arguments, non-positive value, `p = 0`) | `ValueError` | `test_bledne_dane` |
| Algebraic properties (commutativity, associativity, homogeneity, duality) | Test passes on sampled inputs | `test_przemiennosc`, `test_lacznosc`, `test_jednorodnosc`, `test_dwoistosc` |
| Inverse problem has no solution | `ValueError` | `test_dopasuj_p_bez_rozwiazania` |

## 11. Risks and technical debt

- **Two implementations of the formula.** `demo.html` computes
  `Math.pow(Math.pow(a,p)+Math.pow(b,p),1/p)` without the scaling of `padd`, and
  no test compares the page with the Python module.
- **Stale statements in the operation document.** `p-dodawanie/README.md`,
  section 12, says the repository has no licence file, but `LICENSE` exists
  (added in commit `54b603a`). Section 9 says `rysunki.py` writes 4 SVG files;
  the script calls `zapisz` for 6 files.
- **Python version.** Section 12 of the operation document records tests only on
  Python 3.13.18; CI runs Python 3.14.
- **No test for the figures or the page.** CI runs only `test_pdodawanie.py`.

### Open questions

- The root README states that 39 tests passed on 2026-11-15. The test file has 23
  test functions with parametrisation; the total was not counted by running pytest.
- No script in the repository generates `docs/diagrams/p-dodawanie.svg` or
  `docs/diagrams/p-dodawanie.pl.svg`; how they are produced is not recorded.

## 12. Glossary

| Term | Meaning |
|---|---|
| p-addition (p-dodawanie) | Operation `a ⊕ₚ b = (a^p + b^p)^(1/p)`; working name of this repository |
| Parameter `p` | Real number, not 0, that selects the variant of p-addition |
| Branch (gałąź) | Part of the result chart for `p < 0` or for `p > 0` |
| Isoline (izolinia) | Set of points `(a, b)` with the same result |
| Power mean (średnia potęgowa) | `((a^p + b^p)/2)^(1/p)` |
| Controlled Polish | Writing rules: one term has one meaning, one formula takes one line, every number has a unit |
