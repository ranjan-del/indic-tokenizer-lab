# 0006: Reconcile the Two Hypothesis Sets

- Status: Accepted
- Date: 20 December 2026

## Context

The earlier research brief and the project specification each define hypotheses labelled H1 to H5, with different content. Using the same labels for different statements would cause confusion.

## Decision

The specification's hypotheses are the primary set H1 to H5. The earlier hypotheses are retained as supporting hypotheses S1 to S5 in [RESEARCH.md](../RESEARCH.md):

| Earlier label | New label | Closest primary hypothesis |
|---|---|---|
| H1 (fertility varies by language, script, domain, family) | S1 | H1 |
| H2 (normalisation and graphemes change segmentation) | S2 | H1, H2 |
| H3 (fragmentation may raise inference cost, depending on architecture) | S3 | H3 |
| H4 (tokenizer-only metrics do not predict quality) | S4 | H5 |
| H5 (code-mixed and transliterated text needs separate slices) | S5 | H1 |

## Consequences

- No earlier hypothesis is lost.
- Experiment records cite either an H or an S label.

## Alternatives Considered

- Merge into one list of ten: rejected, as it obscures which hypotheses are central.
