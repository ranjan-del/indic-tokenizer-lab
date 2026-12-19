# 0004: Vocabulary Adaptation as Gated Phase 5

- Status: Accepted
- Date: 20 December 2026

## Context

Conflict between sources:

- The earlier roadmap deferred training a new tokenizer, proposing a new vocabulary or training a model "until diagnostics reveal a well-defined gap".
- The project specification places controlled vocabulary optimisation and model adaptation in Phase 5, with hypothesis H4.

Both agree that adaptation should come after diagnostics. They differ in whether it is planned at all.

## Decision

Keep controlled vocabulary adaptation as Phase 5, with an explicit entry gate. Phase 5 starts only when both conditions hold:

1. Phase 2 diagnostics show a defined, reproducible efficiency gap for a named language and tokenizer, with confidence intervals.
2. A compute plan (hardware, memory, runtime, estimated cloud cost, justification, lower-cost alternatives) is documented and approved.

If the gate is not met, Phase 5 remains `Proposed` and may later be marked `Deferred` or `Rejected` in a new record.

Requirements once started: preserve existing token IDs where possible, analyse embedding and output-head initialisation, account for tied embeddings, run controlled continued pretraining, compare against an unchanged-tokenizer baseline, measure downstream quality and adaptation cost.

## Consequences

- H4 stays in the research plan without committing compute early.
- The earlier deferral condition becomes the formal gate.

## Alternatives Considered

- Keep adaptation deferred indefinitely: rejected, because H4 would never be tested.
- Start adaptation alongside diagnostics: rejected, because it skips the baseline and benchmark milestones.
