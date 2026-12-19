# 0003: Adopt the Seven-Phase Roadmap

- Status: Accepted
- Date: 20 December 2026

## Context

The earlier roadmap had five phases, Phase 0 to Phase 4 (research validation, minimal reproducible benchmark, Indic diagnostics, runtime and downstream probes, research release), and a Deferred list. The project specification defines Phases 0 to 6 and a separate milestone structure 0 to 6. The two plans overlap but differ in granularity and in whether cost analysis and vocabulary adaptation are planned.

## Decision

Adopt the specification's Phases 0 to 6, mapped to Milestones 0 to 6 in [ROADMAP.md](../ROADMAP.md). The earlier phases map as follows:

| Earlier phase | New phase |
|---|---|
| Phase 0, research validation | Phase 0 |
| Phase 1, minimal reproducible benchmark | Phase 1 (Milestones 1 and 2) |
| Phase 2, Indic diagnostics | Phase 2 |
| Phase 3, runtime and downstream probes | Phases 3 and 4 (estimates split from measurements) |
| Phase 4, research release | Phase 6 |
| Deferred: new tokenizer, new vocabulary, model training | Phase 5, gated ([decision 0004](0004-vocabulary-adaptation-gated-phase-5.md)) |

All earlier tasks and exit criteria are kept, either verbatim or as acceptance criteria.

## Consequences

- Cost and KV-cache analysis becomes an explicit phase rather than part of runtime probes.
- Acceptance criteria are measurable for every milestone.

## Alternatives Considered

- Keeping the five-phase plan: rejected, because it did not plan downstream cost analysis explicitly and left adaptation open-ended.
