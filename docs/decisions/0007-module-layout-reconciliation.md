# 0007: Reconcile the Module Layout

- Status: Accepted
- Date: 20 December 2026

## Context

The earlier architecture proposed packages `datasets/`, `normalization/`, `adapters/`, `metrics/`, `runner/`, `reports/`, `probes/` and `tests/`. The specification lists fourteen modules: corpus ingestion, dataset validation, language identification, Unicode and script analysis, tokenizer adapters, tokenizer training, segmentation diagnostics, vocabulary analysis, cross-language alignment, benchmark execution, downstream cost estimation, empirical inference profiling, experiment tracking and report generation.

## Decision

Keep the earlier packages and add only what the specification needs that they do not cover:

| Specification module | Package |
|---|---|
| Corpus ingestion, dataset validation | `datasets/` |
| Unicode and script analysis, language identification | `normalization/` and new `script_analysis/` |
| Tokenizer adapters | `adapters/` |
| Tokenizer training | new `training/` |
| Segmentation diagnostics, vocabulary analysis, cross-language alignment | new `diagnostics/` (metric primitives stay in `metrics/`) |
| Benchmark execution, experiment tracking | `runner/` |
| Downstream cost estimation | new `impact/` |
| Empirical inference profiling | new `profiling/`; model-based quality probes stay in `probes/` |
| Report generation | `reports/` |

## Consequences

- Fewer, cohesive packages, avoiding unnecessary structure during early research.
- New packages are created only when their phase starts.

## Alternatives Considered

- One package per specification module: rejected as premature fragmentation.
