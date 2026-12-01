# ADR 0004: Controlled Polish for operation documents, English entry README

## Status

Accepted.

## Context

The operation documents were first written in Polish. Readers who do not read
Polish need an entry point.

## Decision

The root `README.md` is English and links a Polish version `README.pl.md`. The
detailed operation documents stay Polish and follow controlled Polish: one term
has one meaning, one formula takes one line, every number has a unit. The
glossary of each operation lists forbidden synonyms for every term. Figures that
carry text exist in an English and a Polish version where the root READMEs use
them.

## Consequences

- English readers get the summary, formula and figures; details require Polish.
- Two root READMEs and two diagram variants must be kept in step.

## Evidence

- `README.md`: sections "New mathematical operations" and "Text style".
- `README.pl.md`.
- `p-dodawanie/README.md`, section 1 (glossary with forbidden words).
- `docs/diagrams/p-dodawanie.svg`, `docs/diagrams/p-dodawanie.pl.svg`; `p-dodawanie/img/powierzchnie-3d.svg`, `p-dodawanie/img/powierzchnie-3d.en.svg`.
- Commit `54b603a`.
