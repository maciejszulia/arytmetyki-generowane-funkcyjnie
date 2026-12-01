# ADR 0003: Self-contained interactive page

## Status

Accepted.

## Context

Readers should explore the effect of `a`, `b` and `p` without installing Python
or running a server.

## Decision

`p-dodawanie/demo.html` is one static file with inline CSS and JavaScript. It
draws SVG charts itself and loads no data from the network. It is opened with
`xdg-open demo.html`.

## Consequences

- The page works offline and from a file URL.
- The page has its own formula in JavaScript, without the overflow scaling of
  `padd`; the two implementations can diverge.

## Evidence

- `p-dodawanie/demo.html`: inline `<script>`, function `f`.
- `p-dodawanie/README.md`, section 5.5 ("Plik `demo.html` nie pobiera danych z sieci") and section 9.
