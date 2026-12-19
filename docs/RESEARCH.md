# Research Brief: Indic Tokenizer Lab

This brief separates established research (cited in [RELATED_WORK.md](RELATED_WORK.md)), our hypotheses (untested) and our findings (none yet).

## Problem Framing

Tokenization is a model-interface decision with consequences for context length, compute, language coverage and text fidelity. For Indian languages, comparisons must account for script and orthographic variation, morphology, code-mixing, transliteration and noisy real-world text. A single average tokens-per-word number can conceal severe language-specific or domain-specific failure.

## Original Research Foundation

Earlier project research covered the following topics. They are the conceptual basis, not implemented features:

- Byte Pair Encoding, Unigram tokenization, WordPiece and byte-level tokenization.
- UTF-8 byte fallback and Unicode normalisation.
- Regex-based pre-tokenization.
- Vocabulary allocation and cross-lingual vocabulary sharing.
- Token fertility and language-specific representation efficiency.
- English-centric training distributions.
- Code-mixed language segmentation.
- Vocabulary expansion.

Comparisons across tokenizers with roughly 50K, 100K and 200K vocabularies were discussed. A larger vocabulary does not automatically imply better multilingual representation: vocabulary allocation, training corpus composition, segmentation rules and model compatibility also matter.

## Hypotheses

Primary hypotheses (to test, not assume). The reconciliation with the earlier hypothesis list is recorded in [decision 0006](decisions/0006-hypothesis-set-reconciliation.md).

| ID | Hypothesis | Phase tested |
|---|---|---|
| H1 | Equivalent multilingual content can exhibit significant token-count differences across tokenizers. | 1 |
| H2 | Vocabulary allocation and corpus composition explain some of these differences independently of vocabulary size. | 2 |
| H3 | Tokenization inefficiency can increase context consumption, prefill computation and KV-cache requirements. | 3 and 4 |
| H4 | Controlled vocabulary adaptation may improve Indic language efficiency while preserving English and cross-lingual capabilities. | 5 |
| H5 | Lower token fertility alone is insufficient to establish better language model quality. | 4 and 5 |

Supporting hypotheses, retained from the earlier research brief:

| ID | Hypothesis | Relates to |
|---|---|---|
| S1 | Token fertility and sequence expansion vary substantially by language, script, domain and tokenizer family. | H1 |
| S2 | Unicode normalisation and grapheme handling can change segmentation and round-trip behaviour for visually similar strings. | H1, H2 |
| S3 | High fragmentation may increase inference cost for a fixed semantic input, but the effect depends on model architecture, batching, cache behaviour and implementation. | H3 |
| S4 | Tokenizer-only metrics do not reliably predict downstream quality; controlled model-based probes are needed. | H5 |
| S5 | Code-mixed and transliterated text needs separate slices rather than being merged into monolingual language scores. | H1 |

## Prior-Art Landscape

The project must build on, not repackage, existing work. Verified references and the pending list are in [RELATED_WORK.md](RELATED_WORK.md); the comparison matrix is in [COMPETITIVE_ANALYSIS.md](COMPETITIVE_ANALYSIS.md).

- SentencePiece: language-independent subword tokenizer framework with BPE and Unigram implementations.
- Hugging Face Tokenizers and Transformers: widely used tokenizer APIs and serialisation formats.
- tiktoken: byte-level BPE encodings used by commercial models.
- Indic NLP Library: normalisation, script handling and tokenization utilities for Indian languages.
- Disparity studies: Petrov et al. (NeurIPS 2023) and Ahia et al. (EMNLP 2023) measure cross-language token disparities; Rust et al. (ACL 2021) relate tokenizer quality to downstream performance.
- Byte-level and token-free modelling: ByT5 (TACL 2022).
- Vocabulary adaptation and embedding initialisation: FOCUS (EMNLP 2023); WECHSEL (pending verification).
- Indic-specific tokenizer design: MUTANT (ACL 2026) and grapheme-based tokenization such as Grapheme Pair Encoding (COLING 2025); several further 2025 and 2026 papers are pending verification.
- Indic resources and benchmarks: FLORES-200 and its FLORES+ successor; IndicTrans2 and the IN22 benchmark.

The existence of this work means "compare tokenizers for Indian languages" is not a novelty claim by itself.

## Proposed Contribution

The differentiator is a diagnostic protocol and reproducible evidence pipeline:

1. A common adapter contract across tokenizer families.
2. A corpus and slice manifest that records provenance and language and script metadata.
3. Unicode and round-trip audits alongside conventional fertility metrics.
4. Paired comparisons on identical samples, with uncertainty intervals.
5. A link from token counts to context, KV-cache and cost, with estimates and measurements kept apart.
6. Optional model-controlled experiments to separate tokenization effects from model differences.
7. A report format that exposes failures by slice rather than collapsing them into one rank.

## Advanced Research: Controlled Vocabulary Adaptation

Gated to Phase 5 ([decision 0004](decisions/0004-vocabulary-adaptation-gated-phase-5.md)). Requirements:

- Preserve existing token IDs where possible.
- Maintain compatibility with pretrained weights.
- Analyse new embedding initialisation and output-head initialisation.
- Account for tied embeddings.
- Perform controlled continued pretraining.
- Compare against unchanged-tokenizer baselines.
- Measure downstream quality, not only compression.
- Quantify adaptation cost.

Replacing a pretrained model's tokenizer without corresponding model adaptation is not assumed to be safe.

## Language Coverage

Initial: English, Hindi, Kannada, Hinglish. Later, where reliable data exists: Tamil, Telugu, Malayalam, Bengali, Marathi, Gujarati, Punjabi, Urdu, Odia, Assamese and other Indian languages.

Text types: native script, romanised, code-mixed conversation, formal, informal, technical, parallel translations, numerals, punctuation and named entities.

## Risks and Mitigations

| Risk | Mitigation |
|---|---|
| Metric gaming | Report multiple complementary measures and downstream checks. |
| Corpus bias | Disclose source and domain composition and slice sizes. |
| Normalisation destroys distinctions | Retain original input and make transforms explicit. |
| Language-label noise | Track confidence and allow mixed and unknown categories. |
| False novelty | Maintain a paper-by-paper related-work table before public claims. |
| Licence violations | Do not bundle corpora without explicit redistribution permission. |
| Estimates mistaken for measurements | Label every estimate; measure separately in Phase 4. |

## Findings

None. No experiments have been run.
