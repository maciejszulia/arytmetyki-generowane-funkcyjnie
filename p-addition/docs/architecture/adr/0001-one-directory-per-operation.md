# ADR 0001: One directory per operation

## Status

Accepted.

## Context

The repository is meant to collect several operations. Each operation has its own
text, code, tests and figures.

## Decision

Each operation lives in its own directory with 5 parts: a definition with a
glossary, properties with tests, applications with sources, visualisations
(figures and an interactive page), and Python code. The root README lists the
operations in a table with a link to each directory.

## Consequences

- An operation can be read, tested and run from its directory alone; CI sets
  `working-directory: p-dodawanie`.
- Modules are not a package; a second operation would repeat the layout,
  including its own CI step.

## Evidence

- `README.md`: table of operations and section "What the directory of one operation contains".
- `p-dodawanie/` (README.md, pdodawanie.py, test_pdodawanie.py, rysunki.py, demo.html, img/).
- `.github/workflows/ci.yml`: `working-directory: p-dodawanie`.
- Commit `adeea9d`.
