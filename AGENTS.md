# Agent Instructions: Indic Tokenizer Lab

These instructions apply to every human or automated coding session in this repository. Read this file and [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md) before starting any work. Do not redesign the project from scratch; build on the recorded decisions in [docs/decisions/](docs/decisions/).

## Project Identity

Indic Tokenizer Lab is a research and diagnostic framework for multilingual tokenization efficiency, focused on Indian languages, that quantifies the downstream impact of tokenization on language model systems: context capacity, prefill computation, KV-cache memory, token cost and, where measurable, model quality.

## Core Technical Problem

Tokenizers trained on unevenly distributed data can need very different numbers of tokens for equivalent content in different languages. The project measures where this happens, explains why (script, grapheme, word, vocabulary allocation, normalisation), and connects it to system costs. It must not assume every tokenizer is inefficient for every Indian language.

## Research Objectives

- Test hypotheses H1 to H5 in [docs/RESEARCH.md](docs/RESEARCH.md); they are hypotheses, not findings.
- Produce reproducible, slice-level, paired tokenizer comparisons with uncertainty.
- Explain fragmentation at script, grapheme, word and vocabulary level.
- Estimate downstream costs and, separately, measure them empirically.
- Only after diagnostics show a defined gap, run controlled vocabulary adaptation experiments.

## Architecture

Pipeline: corpus manifest, provenance validation, explicit normalisation, language and script analysis, tokenizer adapters, segmentation diagnostics, efficiency metrics, downstream impact analysis, comparative report. Full design and module map: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

Key rules of the design:

- Adapters never normalise text silently; the runner owns and records the normalisation policy.
- Tokenizer-only metrics, theoretical estimates and empirical measurements are separate layers and are labelled as such.
- No implicit corpus or model downloads; every input is referenced by a manifest with provenance.

## Non-Goals

- Training a foundation model.
- Claiming a universally best Indic tokenizer.
- Replacing established tokenizer libraries.
- A plain token-count leaderboard.
- Scraping or redistributing corpora without clear rights.
- Duplicating Samvibhaga, the separate representation research direction.

## Existing Implementation Status

There is no code, no tests and no dependency file. Every capability is at most `Designed`. No experiments have been run. Never describe a documented idea as implemented.

## Current Development Phase

Phase 0 (Milestone 0): research audit, dataset provenance and baseline definitions. The next engineering task is recorded in [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md).

## Coding Conventions

- Python as the default language. Introduce another language only for a measured requirement, recorded in a decision record.
- Planned layout: `src/indic_tokenizer_lab/`, `tests/`, `benchmarks/`, `experiments/`, `configs/`, `scripts/`, `examples/`, `results/`.
- Typed interfaces (type hints, checked by a type checker once tooling exists), modular adapters, configuration-driven experiments.
- Versioned schemas for corpus manifests, run records and reports.
- Structured logging; never log raw corpus text by default.
- Explicit error handling: fail loudly on unsupported adapter features rather than substituting a metric.
- Reproducible dependency management with pinned versions.

## Testing Requirements

- Unit tests for every metric, including Unicode edge cases (combining marks, conjuncts, zero-width joiner and non-joiner, nukta, mixed scripts, numerals, punctuation).
- Adapter conformance tests shared by all adapters.
- Round-trip and determinism tests on fixed fixtures.
- Integration test that runs a tiny manifest end to end and compares to a stored expected output.
- Reproducibility check: the same manifest and pinned revisions give identical tokenizer-only metrics.

## Research Integrity Requirements

- Never fabricate citations, papers, numbers or benchmark results.
- Record every reference with title, authors or organisation, date, URL or DOI and access date in [docs/RELATED_WORK.md](docs/RELATED_WORK.md); unverified items go under Pending Verification.
- Distinguish established research, existing implementations, our hypotheses, our findings and unverified assumptions.
- Preserve failed and inconclusive experiments.
- Do not report the unverified parallel-sentence dataset (about 1,012 sentences) as an available artefact; see [decision 0005](docs/decisions/0005-unverified-parallel-sentence-dataset.md).
- Do not claim novelty without checking recent related work.

## Benchmark Methodology

Follow [docs/EXPERIMENTAL_PROTOCOL.md](docs/EXPERIMENTAL_PROTOCOL.md): freeze inputs and revisions, predefine slices, run identical inputs through every tokenizer, report distributions and paired bootstrap intervals, separate setup time from execution time, warm up before timing, repeat timings, record hardware and software, preserve raw observations, avoid cherry-picking.

## Compute Constraints

- Phases 0 to 3 must run on a CPU-only laptop.
- Phase 4 uses small models with optional GPU.
- Phase 5 needs GPU and must not start until hardware, memory, runtime, estimated cloud cost, justification and lower-cost alternatives are documented and approved.
- Never start paid cloud resources or paid API workloads without explicit approval.

## Security and Data Handling

- Never commit credentials; use environment variables for secrets.
- Treat corpora and tokenizer files as untrusted input; validate them.
- Do not execute remote model or repository code automatically (for example, do not enable remote code execution flags when loading tokenizers).
- Respect dataset licences and privacy; do not commit large datasets, model weights or generated artefacts. Use checksums and retrieval scripts.
- Do not infer language identity from personal or sensitive attributes.

## Documentation Requirements

After every meaningful task:

1. Update [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md) (status words, phase, blockers, next task).
2. Add or update a decision record in [docs/decisions/](docs/decisions/) for architectural or research decisions.
3. Record experiments, including failed ones, in [docs/experiments/](docs/experiments/README.md).
4. Add an entry to [CHANGELOG.md](CHANGELOG.md).
5. State what validation was performed.

Use UK English, no contractions, no em or en dashes, dates written as 20 December 2026, Title Case headings.

## Rules for Future Implementation

- Do not skip the baseline (Milestone 1) and reproducible benchmark (Milestone 2) to build advanced features.
- A small validated implementation is preferred over a large unvalidated one.
- Do not replace a pretrained model's tokenizer without corresponding model adaptation.
- Keep documentation and metadata changes in separate commits from feature work.
- Do not force-push or rewrite history.
