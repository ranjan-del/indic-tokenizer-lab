# Architecture: Indic Tokenizer Lab

Status: `Designed`. No module described here is implemented.

## Design Goals

- Add tokenizer implementations without changing benchmark logic.
- Make every result traceable to exact inputs, tokenizer revisions and configuration.
- Preserve original text while making normalisation an explicit experimental variable.
- Support offline, reproducible execution where dependencies permit.
- Keep tokenizer-only metrics, theoretical estimates and empirical measurements in separate layers ([decision 0008](decisions/0008-separate-estimates-from-measurements.md)).
- Run Phases 0 to 3 on a CPU-only machine.

## Pipeline

```text
Corpus manifest
   -> loader + provenance validation
   -> text integrity / language-slice validation
   -> normalisation variants (explicit, opt-in)
   -> language and script analysis
   -> tokenizer adapter registry
   -> encode / decode / timing
   -> segmentation diagnostics
   -> per-sample metric records
   -> slice aggregation + uncertainty
   -> downstream impact analysis (estimates)      [Phase 3]
   -> empirical inference profiling (measured)    [Phase 4, optional]
   -> JSON / CSV / Markdown report
```

## Modules

The directive's module list and the earlier proposed package layout are reconciled in [decision 0007](decisions/0007-module-layout-reconciliation.md). All modules are planned.

| Module (planned package) | Responsibility | Phase | Status |
|---|---|---|---|
| `datasets/` | Corpus ingestion, manifest schema, loaders, provenance metadata, dataset validation; no implicit downloads | 0 to 1 | `Designed` |
| `normalization/` | Unicode normalisation policies (NFC, NFKC, none) and transformation records | 1 to 2 | `Designed` |
| `script_analysis/` | Script detection, grapheme segmentation, language identification | 1 to 2 | `Proposed` (language identification), `Designed` (script and grapheme audit) |
| `adapters/` | Tokenizer interface and implementations | 1 | `Designed` |
| `training/` | Training reference tokenizers (BPE, Unigram, WordPiece) under controlled corpora and vocabulary sizes | 2 or 5 | `Proposed` |
| `metrics/` | Efficiency metrics, fallback, round-trip, boundary stability | 1 | `Designed` |
| `diagnostics/` | Segmentation diagnostics, vocabulary analysis, cross-language alignment of parallel samples | 2 | `Proposed` |
| `runner/` | Deterministic orchestration, batching, seeds, environment capture, experiment tracking | 1 | `Designed` |
| `impact/` | Context capacity, theoretical KV-cache and token-cost estimates | 3 | `Designed` |
| `profiling/` | Empirical inference measurements on small models | 4 | `Proposed` |
| `probes/` | Downstream and model-based experiments, kept separate from tokenizer-only metrics | 4 to 5 | `Proposed` |
| `reports/` | JSON schema, CSV export, Markdown summaries and plots | 1 | `Designed` |
| `tests/` | Unicode edge cases, adapter conformance, deterministic fixtures | 1 onwards | `Designed` |

Script analysis is named `script_analysis/` so that it does not clash with the conventional top-level `scripts/` folder for helper scripts.

## Adapter Contract (Initial Proposal)

An adapter exposes:

- A stable tokenizer identifier and immutable revision (for example a model repository commit hash or file checksum).
- `encode(text, settings)` returning token IDs and optional character offsets.
- `decode(ids, settings)`.
- Vocabulary size and special-token metadata when available.
- Fallback and unknown-token diagnostics when supported.
- Dependency and version metadata.

Adapters must not silently normalise text. The runner owns the normalisation policy and records it. Adapters must not execute remote code when loading a tokenizer.

Candidate first adapters: Hugging Face Tokenizers (including tokenizers shipped with open multilingual models), SentencePiece model files, and tiktoken encodings. Vocabulary sizes are read from the artefact at run time, not quoted from memory. Comparisons across roughly 50K, 100K and 200K vocabularies are planned, but vocabulary size will always be reported together with corpus composition and segmentation rules, because size alone does not determine multilingual efficiency (hypothesis H2).

## Data Model

Every run records:

- Run ID, timestamp, git revision, environment (hardware, operating system, Python and library versions).
- Corpus manifest hash and sample identifiers.
- Tokenizer name, revision and configuration hash.
- Normalisation policy.
- Metric definitions and their version.
- Per-sample outputs and aggregated slice summaries.
- For impact analysis: the model configuration values used (layers, KV heads, head dimension, bytes per element) and their source.

Public result artefacts do not store raw text by default. Local raw-input retention for debugging is supported where licences permit.

## Reliability and Performance

- Stream large corpora rather than loading everything into memory.
- Batch encoding where adapters support it, while preserving per-sample attribution.
- Separate setup, cold-start and steady-state timing; warm up before timing and repeat measurements.
- Record the hardware and software environment; never compare timings across unlike environments as if equivalent.
- Fail loudly on unsupported adapter features rather than substituting metrics.

## Security and Privacy

Treat input corpora and tokenizer files as untrusted. Avoid logging raw text by default. Document retention behaviour. Never upload private corpora automatically. Never commit credentials; read secrets from environment variables.

## Technology Choices

Python is the default (see [AGENTS.md](../AGENTS.md)). Candidate dependencies, none yet installed or pinned: `tokenizers`, `transformers`, `sentencepiece`, `tiktoken`, `regex` (for grapheme clusters), the standard `unicodedata` module, and `pytest`. Their licences must be verified before adoption (see [RELATED_WORK.md](RELATED_WORK.md), Pending Verification).
