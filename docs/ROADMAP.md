# Roadmap: Indic Tokenizer Lab

The roadmap uses seven project phases (0 to 6) mapped onto seven milestones (0 to 6). The earlier five-phase plan (Phases 0 to 4) and its deferred list are merged here; see [decision 0003](decisions/0003-adopt-seven-phase-roadmap.md) and [decision 0004](decisions/0004-vocabulary-adaptation-gated-phase-5.md). A milestone is complete only when every acceptance criterion is met and recorded in [PROJECT_STATUS.md](PROJECT_STATUS.md).

## Phase and Milestone Map

| Phase | Focus | Milestone | Milestone name |
|---|---|---|---|
| 0 | Research audit, dataset provenance, baseline definitions | 0 | Research and repository audit |
| 1 | Reproducible tokenizer comparison across English, Hindi, Kannada and Hinglish | 1 and 2 | Correct minimal baseline; reproducible benchmark |
| 2 | Script, vocabulary and segmentation diagnostics | 3 | Diagnostic capability |
| 3 | Downstream token-cost, context and KV-cache analysis | 4 | Proposed differentiated feature (estimates) |
| 4 | Empirical inference measurements | 4 | Proposed differentiated feature (measurements) |
| 5 | Controlled vocabulary optimisation and model adaptation (gated) | 5 | Controlled validation against baselines |
| 6 | Reproducible research findings and benchmark artefacts | 6 | Documentation, reliability and release preparation |

## Phase 0: Research Audit, Dataset Provenance and Baseline Definitions (Milestone 0)

- [x] Audit the repository (documentation only, no code, created 6 November 2026).
- [x] Establish the documentation baseline and decision records.
- [ ] Build a paper matrix covering Indic and multilingual tokenizer diagnostics, including the 2025 and 2026 items in Pending Verification.
- [ ] Verify dataset licences and select a small legally usable pilot corpus for each of the four initial categories.
- [ ] Decide the fate of the unverified 1,012-sentence parallel set (locate with provenance, or retire).
- [ ] Finalise metric definitions and the language, script and domain slice taxonomy.
- [ ] Select the baseline tokenizer list with pinned revisions.

Acceptance criteria:

1. A specific novelty statement exists that names at least the verified works in [RELATED_WORK.md](RELATED_WORK.md) and states what this project adds.
2. Every pilot dataset has a provenance record in [DATASETS.md](DATASETS.md) with source URL, version, licence, access date and redistribution status, for all four language categories.
3. Every metric in [METRICS.md](METRICS.md) has a formula, unit and caveat.
4. At least three baseline tokenizers are listed with exact revisions or checksums.
5. Licence decision recorded ([decision 0002](decisions/0002-licence-apache-2-0-pending.md) moved out of Pending).

## Phase 1, Part A: Correct Minimal Baseline (Milestone 1)

- [ ] Python package skeleton with pinned dependencies.
- [ ] Versioned corpus manifest schema and validator.
- [ ] Tokenizer adapter protocol with two adapters (Hugging Face Tokenizers and SentencePiece).
- [ ] Metrics: tokens per word, character, grapheme and UTF-8 byte; sequence length; byte-fallback frequency; unknown-token rate; round-trip reconstruction.
- [ ] JSON and CSV export with run metadata.

Acceptance criteria:

1. Unit tests cover every metric, including at least 20 Unicode edge-case fixtures across Devanagari, Kannada and Latin scripts, and all pass.
2. Adapter conformance tests pass for both adapters.
3. Round-trip reconstruction is reported for 100% of samples, with every failure listed rather than silently dropped.
4. Metric values on hand-computed fixtures match expected values exactly.

## Phase 1, Part B: Reproducible Benchmark (Milestone 2)

- [ ] Run English, Hindi, Kannada and Hinglish slices through at least three tokenizers.
- [ ] Parallel-sentence tokenization ratio on a verified parallel source.
- [ ] Paired bootstrap confidence intervals.
- [ ] Environment capture and run manifest.

Acceptance criteria:

1. Two runs from the same manifest and pinned revisions on two different machines give identical tokenizer-only metric values.
2. Each slice reports sample count, median and 5th and 95th percentiles; paired differences report 95% bootstrap intervals.
3. The run completes on a CPU-only laptop, with runtime recorded.
4. The experiment is recorded under [experiments/](experiments/README.md) with raw outputs preserved.

## Phase 2: Script, Vocabulary and Segmentation Diagnostics (Milestone 3)

- [ ] Unicode normalisation variants and grapheme-aware diagnostics.
- [ ] Language, script, domain and code-mixing slices, including romanised text.
- [ ] Vocabulary utilisation and coverage per script.
- [ ] Ranked lists of the most fragmented words and grapheme sequences per tokenizer and language.
- [ ] Edge-case fixtures for combining marks, punctuation, numerals, named entities and mixed scripts.

Acceptance criteria:

1. For each tokenizer and language, the report attributes token excess to identifiable sources (script, word class, numerals, named entities, fallback) with the share of tokens explained stated.
2. The effect of each normalisation variant on token count is reported per slice.
3. Slice-level weaknesses are visible in the report without reading raw data.

## Phase 3: Downstream Token-Cost, Context and KV-Cache Analysis (Milestone 4, Estimates)

- [ ] Effective context capacity per language.
- [ ] Theoretical KV-cache estimate from model configuration values.
- [ ] Estimated input-token cost from user-supplied, dated prices.

Acceptance criteria:

1. Every estimate is labelled "theoretical estimate" in all outputs.
2. KV-cache estimates for at least two published model configurations match a hand calculation exactly.
3. Configuration values used are recorded with their source.

## Phase 4: Empirical Inference Measurements (Milestone 4, Measurements)

- [ ] Measure prefill time, peak memory and latency for small open models on parallel inputs.
- [ ] Compare measurements with Phase 3 estimates.

Acceptance criteria:

1. Measurements separate setup, warm-up and steady state, with at least five repetitions and reported variance.
2. The gap between estimated and measured KV-cache memory is reported per configuration, with explanations recorded for differences.
3. Hardware and software versions are recorded for every measurement.
4. Tokenizer effects are separated from model and infrastructure effects, and the limits of causal interpretation are documented.

## Phase 5: Controlled Vocabulary Optimisation and Model Adaptation (Milestone 5, Gated)

Entry gate: Phase 2 diagnostics show a defined, reproducible efficiency gap for a named language and tokenizer, and a compute budget is documented and approved ([decision 0004](decisions/0004-vocabulary-adaptation-gated-phase-5.md)).

- [ ] Vocabulary extension preserving existing token IDs.
- [ ] Embedding and output-head initialisation analysis, accounting for tied embeddings.
- [ ] Controlled continued pretraining against an unchanged-tokenizer baseline with the same budget.
- [ ] Downstream quality, cross-lingual preservation and adaptation cost measurement.

Acceptance criteria:

1. The adapted and baseline models differ only in tokenizer and the minimum required model changes; all other variables are recorded as held constant.
2. Results report efficiency change, downstream quality change for the target language and for English, and adaptation cost, each with uncertainty across at least three seeds where feasible.
3. A negative or inconclusive result is published with the same detail as a positive one.

## Phase 6: Reproducible Research Findings and Benchmark Artefacts (Milestone 6)

- [ ] Benchmark card and limitations.
- [ ] Reproducibility bundle and example report.
- [ ] External review of adapter behaviour by tokenizer or dataset maintainers.

Acceptance criteria:

1. An independent person reproduces the Milestone 2 results from the published bundle.
2. No unsupported superiority claims remain in any document.
3. Continuous integration runs the test suite on every change.
4. A licence is in place.
