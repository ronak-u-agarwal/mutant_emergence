# Modeling Mutation Emergence

**[Read the write-up (PDF)](mutation-emergence.pdf)** · [LaTeX source](mutation-emergence.tex)

A probability-and-calculus model of how a dynamic population size affects the emergence of new mutations. This two-page write-up is an excerpt from a larger independent high-school research project motivated by COVID-19.

## What the write-up covers

- Expressing the probability of no mutations as a product over short time intervals.
- Converting that product into an integral involving population size over time.
- Deriving a waiting-time distribution and an expression relating population size to mutation rate.

The focus is the mathematical derivation. The proportional relationship between population size and mutation rate is expected; the write-up develops a probabilistic route to that relationship and its coefficient.

## Files

- [mutation-emergence.pdf](mutation-emergence.pdf): the full excerpt.
- [mutation-emergence.tex](mutation-emergence.tex): the original Overleaf source.

## Build

With a LaTeX installation that includes `babel` (English), `geometry`, `amsmath`, `graphicx`, `hyperref`, and `titling`, run from this directory:

```sh
pdflatex -interaction=nonstopmode -halt-on-error mutation-emergence.tex
```
