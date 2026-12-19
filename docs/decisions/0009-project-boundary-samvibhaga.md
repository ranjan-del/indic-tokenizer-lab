# 0009: Project Boundary With Samvibhaga

- Status: Accepted
- Date: 20 December 2026

## Context

Samvibhaga is a separate research direction focused on language-adaptive multilingual representations. Both projects concern how languages are represented in models, so scope could overlap.

## Decision

Indic Tokenizer Lab remains an independent measurement, diagnostic and experimentation framework for tokenization and its downstream costs. It may provide evidence (measurements, diagnostics, adaptation results) to representation research, but it does not develop language-adaptive representation methods itself and does not depend on Samvibhaga at runtime.

## Consequences

- Phase 5 adaptation experiments test vocabulary and embedding changes against baselines; they do not become a new representation architecture.
- Any shared data formats are optional interfaces.

## Alternatives Considered

- Merging the two directions: rejected; each must keep independent value.
