# Indic Tokenizer Lab

**A measurement-first research and diagnostic framework for investigating multilingual tokenization efficiency, particularly for Indian languages, and quantifying its downstream impact on language model systems.**

Indic Tokenizer Lab investigates a practical question: when a model reads an Indian language, how much context budget, compute, memory and cost is consumed because of tokenization choices, and does that matter for quality? It is not another tokenizer implementation and not a leaderboard of raw token counts. It is designed to produce reproducible diagnostics, controlled comparisons and evidence-backed findings.

## Current Development Status

| Item | Status |
|---|---|
| Phase | Phase 0, research audit, dataset provenance and baseline definitions (Milestone 0) |
| Code | None. The repository contains documentation only. |
| Most advanced capability status | `Designed` |
| Experiments run | None |
| Verified results | None |
| Licence | No licence has been chosen yet |

The full capability table, blockers and next task are in [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md).

## Problem Statement

Modern language models often use tokenizers trained on data with uneven language representation. Equivalent content can therefore need very different numbers of tokens in different languages. Published studies report differences of up to roughly 15 times across languages for some tokenizers ([Petrov et al., NeurIPS 2023](https://arxiv.org/abs/2305.15425)) and up to roughly 5 times for a commercial API ([Ahia et al., EMNLP 2023](https://aclanthology.org/2023.emnlp-main.614)). These are third-party findings, not results of this project.

Token-count differences can affect context-window utilisation, input and output token cost, prefill computation, KV-cache memory, inference latency and effective information capacity. The project investigates these effects systematically for Indian languages rather than assuming every tokenizer is inefficient for every language. See [docs/PROBLEM_STATEMENT.md](docs/PROBLEM_STATEMENT.md).

## Project Vision

A tokenizer diagnostic and downstream-impact analysis framework that connects linguistic representation (scripts, graphemes, words, code-mixing) to concrete AI system costs (sequence length, context capacity, KV-cache memory, token cost) and, where it can be measured, to model quality. See [docs/VISION.md](docs/VISION.md).

## Intended Users

| User | What they would use it for |
|---|---|
| NLP and LLM researchers | Reproducible, slice-level tokenizer comparisons for Indian languages. |
| Model builders | Evidence for vocabulary design or adaptation decisions before training. |
| Engineers deploying multilingual models | Estimates of context and memory overhead per language. |
| Tokenizer and dataset maintainers | Diagnostics that show where and why text fragments. |

## Research Questions

1. Why does a particular tokenizer consume more tokens for a specific language?
2. Which scripts, words or linguistic structures contribute most to fragmentation?
3. How do Unicode normalisation and grapheme handling change token boundaries and round-trip fidelity?
4. How does tokenization affect effective context capacity, and how much additional KV-cache memory follows from longer sequences?
5. What is the estimated computational and monetary cost of tokenization differences?
6. How do code-mixed text, transliteration, spelling variation and noisy input affect results?
7. Which vocabulary changes improve efficiency without damaging other languages?
8. Does improved tokenization efficiency translate into improved downstream model performance?

Hypotheses H1 to H5 are listed in [docs/RESEARCH.md](docs/RESEARCH.md). They are hypotheses, not findings.

## Technical Differentiator

Existing work already compares token counts across languages (see [docs/RELATED_WORK.md](docs/RELATED_WORK.md)), so "compare tokenizers for Indic languages" is not a novelty claim on its own. The intended differentiator is the combination of:

- Diagnostics that explain why fragmentation happens (script, grapheme, word and vocabulary level), not only how much.
- Paired comparisons on identical, provenance-tracked samples, with uncertainty intervals.
- An explicit link from token counts to system costs (context capacity, theoretical KV-cache memory, token cost), labelled as estimates.
- Empirical inference measurements kept separate from those estimates.
- Controlled vocabulary adaptation experiments that measure downstream quality, not only compression.

This differentiator is a design goal. It has not been validated.

## Capabilities

| Capability | Status |
|---|---|
| Corpus manifest and provenance validation | `Designed` |
| Unicode, script and grapheme audit | `Designed` |
| Tokenizer adapter contract | `Designed` |
| Efficiency metrics (tokens per word, character, grapheme, byte; byte fallback; round-trip) | `Designed` |
| Slice analysis and paired comparison with confidence intervals | `Designed` |
| Downstream cost estimation (context capacity, KV-cache, token cost) | `Designed` |
| Language identification, vocabulary analysis, cross-language alignment | `Proposed` |
| Empirical inference profiling | `Proposed` |
| Controlled vocabulary adaptation | `Proposed`, gated (see [decision 0004](docs/decisions/0004-vocabulary-adaptation-gated-phase-5.md)) |

Nothing is `Implemented`, `Tested` or `Experimentally validated` yet.

## Architecture

```mermaid
flowchart LR
    A[Corpus manifest] --> B[Provenance and integrity validation]
    B --> C[Normalisation variants, explicit]
    C --> D[Language and script analysis]
    D --> E[Tokenizer adapters]
    E --> F[Segmentation diagnostics]
    F --> G[Efficiency metrics]
    G --> H[Downstream impact analysis]
    H --> I[Comparative report]
    E -. optional .-> J[Empirical inference profiling]
    J --> H
```

Tokenizer-only measurements, theoretical estimates and model-dependent measurements are kept in separate layers. Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Installation

There is no installable code yet. No package, command-line tool or dependency file exists in this repository. Installation instructions will be added when the Phase 1 baseline is implemented and tested.

## Usage

There are no working usage examples yet, because no code exists. The planned first workflow is: supply a corpus manifest and a list of tokenizer adapters, run deterministic diagnostics, and export JSON, CSV and Markdown reports. The interface is a design target and may change.

## Benchmark Methodology

- Freeze the corpus snapshot and tokenizer revisions before running.
- Define language, script and domain slices before looking at results.
- Run identical inputs through every tokenizer and compute metrics per sample.
- Report per-slice distributions (median, percentiles, tails) and bootstrap intervals for paired differences.
- Keep tokenizer-only metrics, theoretical estimates and empirical measurements separate.
- Publish manifests, environment metadata and raw machine-readable outputs.

Full protocol: [docs/EXPERIMENTAL_PROTOCOL.md](docs/EXPERIMENTAL_PROTOCOL.md). Metric definitions: [docs/METRICS.md](docs/METRICS.md). Datasets: [docs/DATASETS.md](docs/DATASETS.md).

## Experimental Results

No experiments have been run and no results are claimed. Results will be reported only from documented runs recorded under [docs/experiments/](docs/experiments/README.md).

## Roadmap

| Phase | Focus | Milestone |
|---|---|---|
| 0 | Research audit, dataset provenance, baseline definitions | 0 |
| 1 | Reproducible tokenizer comparison for English, Hindi, Kannada and Hinglish | 1 and 2 |
| 2 | Script, vocabulary and segmentation diagnostics | 3 |
| 3 | Downstream token-cost, context and KV-cache analysis | 4 |
| 4 | Empirical inference measurements | 4 |
| 5 | Controlled vocabulary optimisation and model adaptation (gated) | 5 |
| 6 | Reproducible research findings and benchmark artefacts | 6 |

Acceptance criteria per milestone: [docs/ROADMAP.md](docs/ROADMAP.md).

## Known Limitations

- No code, tests or results exist yet.
- A previously mentioned candidate set of about 1,012 parallel sentences is not present in the repository and its provenance is unverified.
- Licences of candidate datasets and some libraries are not yet verified.
- KV-cache and cost figures will be theoretical estimates unless separately measured.
- Lower token counts alone do not show better model quality.

Full list: [docs/LIMITATIONS.md](docs/LIMITATIONS.md).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Agent and automated-session rules are in [AGENTS.md](AGENTS.md).

## Research References

Verified references, with access dates, are in [docs/RELATED_WORK.md](docs/RELATED_WORK.md). Items not yet verified are listed there under Pending Verification. The comparison matrix is in [docs/COMPETITIVE_ANALYSIS.md](docs/COMPETITIVE_ANALYSIS.md).

## Project Boundary

Samvibhaga is a separate research direction on language-adaptive multilingual representations. Indic Tokenizer Lab remains an independent measurement, diagnostic and experimentation framework. It may provide evidence to representation research but does not duplicate it. See [decision 0009](docs/decisions/0009-project-boundary-samvibhaga.md).

## Licence

No licence has been chosen yet. Until one is added, no rights to reuse the contents are granted beyond those allowed by law. Apache 2.0 is recommended and awaits an owner decision: see [decision 0002](docs/decisions/0002-licence-apache-2-0-pending.md).

## Citation

Citation metadata is in [CITATION.cff](CITATION.cff).
