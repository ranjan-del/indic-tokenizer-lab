# 0008: Separate Estimates From Measurements

- Status: Accepted
- Date: 20 December 2026

## Context

The project links token counts to system costs. KV-cache memory can be estimated with the formula in [METRICS.md](../METRICS.md), but real usage depends on batch size, quantisation, allocator overhead, cache architecture and runtime. The earlier architecture already required probes to be kept separate from tokenizer-only metrics.

## Decision

Results are produced in separate, labelled layers: tokenizer-only metrics (deterministic), tokenizer runtime measurements, theoretical downstream estimates, empirical inference measurements, and downstream quality. Estimates are always labelled "theoretical estimate" and never presented as measurements. Where both exist, they are shown side by side with the difference reported.

## Consequences

- Phase 3 (estimates) and Phase 4 (measurements) are separate phases.
- Report schemas carry a layer field on every value.

## Alternatives Considered

- Report a single cost number per language: rejected as misleading.
