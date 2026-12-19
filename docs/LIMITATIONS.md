# Limitations

## Current State

- No code, tests, benchmarks or results exist. Every capability is at most `Designed`.
- No licence has been chosen ([decision 0002](decisions/0002-licence-apache-2-0-pending.md)).
- No dataset has been selected or verified. Licences for FLORES+, IN22 and other candidates are unconfirmed.
- No Hinglish or romanised code-mixed source has been identified.
- A candidate set of about 1,012 parallel sentences is referenced in earlier planning but is not present and its provenance is unknown.
- Several 2025 and 2026 papers on Indic tokenization were found but not read; novelty is not yet established against them.

## Methodological Limitations

- Word-based fertility depends on a word definition that differs across languages and scripts.
- Parallel translations may not carry identical information, which biases ratios.
- Language labels can be noisy, especially for code-mixed and romanised text.
- Normalisation choices can change results; they are treated as variables, not fixed.
- Tokenizer-only metrics may not predict downstream quality (H5).
- KV-cache and cost figures from the formula are theoretical estimates. Real memory depends on batch size, quantisation, allocator overhead, cache architecture and runtime.
- Timing results depend on hardware and implementation and are not comparable across unlike environments.
- Findings on a small pilot corpus may not generalise to other domains or languages.

## Compute Limitations

- Phases 0 to 3 are designed for a CPU-only laptop.
- Phase 4 is limited to small models unless GPU access is available.
- Phase 5 (vocabulary adaptation with continued pretraining) cannot be completed without GPU resources, and no budget exists yet.

## Out of Scope

Training a foundation model, declaring a universally best tokenizer, and redistributing corpora without clear rights.
