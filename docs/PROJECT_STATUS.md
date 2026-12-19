# Project Status

Last updated: 20 December 2026.

## Summary

The repository was created on 6 November 2026 and holds documentation only: no code, tests, dependency files, licence, tags or other branches. The project is in Phase 0 (Milestone 0). No experiments have been run and no results exist.

## Capability Status

Status words: `Proposed`, `Researched`, `Designed`, `Implemented`, `Tested`, `Experimentally validated`, `Rejected`, `Deferred`.

| Capability | Status | Evidence |
|---|---|---|
| Prior-art review of multilingual and Indic tokenization | `Researched` (partial) | [RELATED_WORK.md](RELATED_WORK.md) |
| Corpus manifest and provenance validation | `Designed` | [ARCHITECTURE.md](ARCHITECTURE.md), [DATASETS.md](DATASETS.md) |
| Dataset validation (integrity, labels) | `Designed` | [ARCHITECTURE.md](ARCHITECTURE.md) |
| Language identification | `Proposed` | [ARCHITECTURE.md](ARCHITECTURE.md) |
| Unicode, script and grapheme audit | `Designed` | [METRICS.md](METRICS.md) |
| Tokenizer adapter contract | `Designed` | [ARCHITECTURE.md](ARCHITECTURE.md) |
| Reference tokenizer training (controlled vocabulary sizes) | `Proposed` | [ARCHITECTURE.md](ARCHITECTURE.md) |
| Efficiency metrics | `Designed` | [METRICS.md](METRICS.md) |
| Segmentation diagnostics | `Designed` | [METRICS.md](METRICS.md) |
| Vocabulary analysis | `Proposed` | [METRICS.md](METRICS.md) |
| Cross-language alignment (parallel ratio) | `Proposed` | [METRICS.md](METRICS.md) |
| Paired comparison with bootstrap intervals | `Designed` | [EXPERIMENTAL_PROTOCOL.md](EXPERIMENTAL_PROTOCOL.md) |
| Downstream cost estimation | `Designed` | [METRICS.md](METRICS.md) |
| Empirical inference profiling | `Proposed` | [ROADMAP.md](ROADMAP.md) |
| Experiment tracking and run manifests | `Designed` | [experiments/README.md](experiments/README.md) |
| Report generation | `Designed` | [ARCHITECTURE.md](ARCHITECTURE.md) |
| Controlled vocabulary adaptation | `Proposed`, gated to Phase 5 | [decision 0004](decisions/0004-vocabulary-adaptation-gated-phase-5.md) |
| Candidate set of about 1,012 parallel sentences | Unverified; not an available artefact | [decision 0005](decisions/0005-unverified-parallel-sentence-dataset.md) |

## Current Phase

Phase 0: research audit, dataset provenance and baseline definitions. Completed: repository audit and documentation baseline. Remaining: see Phase 0 in [ROADMAP.md](ROADMAP.md).

## Minimum Viable Research Implementation

The smallest implementation that tests hypothesis H1 credibly:

- A Python package with a versioned corpus manifest schema and validator.
- Two tokenizer adapters (Hugging Face Tokenizers and SentencePiece), with tiktoken as a third if its licence is confirmed.
- Metrics: tokens per word, character, grapheme and UTF-8 byte; byte-fallback frequency; round-trip reconstruction; parallel-sentence tokenization ratio.
- A pilot corpus of parallel English, Hindi and Kannada sentences from a verified source (FLORES+ is the leading candidate, pending licence check) plus a small, licensed Hinglish sample.
- Paired bootstrap intervals and JSON and CSV output with run metadata.
- Unit and conformance tests; runs on a CPU-only laptop.

## Next Engineering Task

Define and validate the versioned corpus manifest schema and tokenizer adapter protocol, and complete a FLORES+ provenance record (licence, version, access conditions) for English, Hindi and Kannada.

## Blockers

| Blocker | Effect | Owner action |
|---|---|---|
| No licence chosen | Contributions and redistribution terms undefined | Owner decision on [decision 0002](decisions/0002-licence-apache-2-0-pending.md) |
| FLORES+ licence and access terms not verified | Pilot corpus cannot be fixed | Verify on the dataset card |
| No verified Hinglish source | One of four initial categories has no data | Identify and verify a licensed code-mixed corpus |
| 1,012-sentence set not located | Cannot be used | Locate with provenance or retire |

## Dependencies

Planned, not installed: Python 3 (version to be pinned in Phase 1), `tokenizers`, `transformers`, `sentencepiece`, `tiktoken`, `regex`, `pytest`. Phase 4 adds a model runtime (for example PyTorch through `transformers`). Licences are listed under Pending Verification in [RELATED_WORK.md](RELATED_WORK.md), except SentencePiece (Apache 2.0, verified).

## Hardware Requirements

| Phase | Hardware | Notes |
|---|---|---|
| 0 to 3 | CPU-only laptop, 8 GB RAM or more | Tokenizer-only work and analytical estimates. |
| 4 | CPU for small models; GPU optional | Measurements must record the hardware used. |
| 5 | GPU required | Memory, runtime and cloud cost to be estimated and approved before starting. No estimate exists yet. |
| 6 | As Phase 1 to 4 for reproduction | |

## Reusable Existing Code

None in this repository. External libraries to reuse rather than reimplement: tokenizer libraries for encoding, the `regex` module for grapheme clusters, and existing Indic text-processing tools for normalisation comparison (licence pending).

## Research Gaps Requiring Investigation

- Recent Indic tokenizer work from 2025 and 2026 (see Pending Verification) must be read before any novelty claim.
- Reliable, licensed code-mixed (Hinglish) and romanised corpora.
- Whether diagnostic metrics predict downstream quality (H5).
- Methods for embedding and output-head initialisation in Indic vocabulary extension.

## Validation Performed

Documentation review only: references checked by web lookup on 20 December 2026 (see [RELATED_WORK.md](RELATED_WORK.md)). No code exists to test.
