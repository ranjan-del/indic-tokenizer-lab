# Competitive Analysis

This matrix compares existing tools and research with the planned project. References R1 to R12 are in [RELATED_WORK.md](RELATED_WORK.md). Where a cell says "Pending", the claim has not been verified and must not be relied on. Last reviewed 20 December 2026.

## Libraries and Tools

| Existing solution | Problem addressed | Supported capabilities | Technical architecture | Evaluation methodology | Known limitations | Evidence for limitations | Overlap with this project | Differentiation opportunity | Reusable components | Licensing |
|---|---|---|---|---|---|---|---|---|---|---|
| SentencePiece (R1) | Language-independent subword tokenization from raw text | BPE and Unigram training and encoding, byte fallback option | C++ core with Python bindings | Translation experiment in the paper | No cross-language diagnostics or cost analysis | Scope of R1 | Tokenizer training and encoding | Diagnostics and cost layer on top | Encoder, trainer | Apache 2 (R1) |
| Hugging Face Tokenizers | Fast, serialisable tokenizers for models | BPE, WordPiece, Unigram, byte-level pre-tokenization, offsets | Rust core with Python bindings | Pending | No cross-language diagnostics | Pending | Encoding, offsets | Same as above | Adapter target, offsets for attribution | Pending |
| tiktoken | Fast byte-level BPE encoding for commercial model encodings | Encode and decode for fixed encodings | Pending | Pending | Encodings fixed; no training | Pending | Encoding | Comparison of commercial encodings on Indian languages | Adapter target | Pending |
| Indic NLP Library | Indian-language text processing | Normalisation, script handling, transliteration, tokenization | Python library | Pending | Not a subword tokenizer benchmark | Pending | Normalisation | Use as a normalisation variant, not a competitor | Normalisers | Pending (MIT and GPL both reported) |
| tokenization-fairness code (R6) | Measuring cross-language length disparity | Tokenized length comparison on parallel data | Python experiment code | Parallel-sentence length ratios over 17 tokenizers | Length only; no script-level diagnosis or system cost | Scope of R6 | Parallel ratio metric | Diagnostics, slices, cost linkage | Possibly the ratio method, licence pending | Pending |

## Research

| Existing solution | Problem addressed | Supported capabilities | Technical architecture | Evaluation methodology | Known limitations | Evidence for limitations | Overlap with this project | Differentiation opportunity | Reusable components | Licensing |
|---|---|---|---|---|---|---|---|---|---|---|
| Petrov et al. 2023 (R6) | Tokenizer unfairness between languages | Disparity measurement | Analysis study | Parallel corpus, 17 tokenizers | Does not measure KV-cache or latency | R6 abstract | H1 | H3, diagnostics | Method | Paper |
| Ahia et al. 2023 (R7) | Cost disparity in commercial APIs | Cost and utility analysis, 22 languages | Analysis study | Multilingual benchmarks via one API | Tied to one provider and its pricing at the time | R7 abstract | Cost dimension of H3 | Open tokenizers, memory, Indian-language depth | Method | Paper |
| Rust et al. 2021 (R2) | Tokenizer effect on downstream performance | Monolingual versus multilingual tokenizer comparison | Analysis study | Downstream tasks across languages | Indian-language coverage not checked | Pending | H5 | Indian-language focus, cost link | Method | Paper |
| ByT5 (R3) | Removing tokenizers | Byte-level pretrained models | T5 variant on bytes | Benchmarks against token models | Longer sequences | R3 | Byte baseline | Quantify byte cost for Indian scripts | Byte baseline idea | Pending |
| FOCUS (R9) | Embedding initialisation for new vocabularies | Initialise new embeddings from overlapping tokens | Method and code | Pending | Indian-language results not checked | Pending | Phase 5 | Controlled, cost-aware Indic evaluation | Initialisation method | Pending |
| MUTANT (R11) | Multilingual tokenizer design with Indic focus | Training recipe, Indic tokenizer | Pending | Fertility comparisons | Artefact availability uncertain; numbers not reproduced | Later paper cited in R11 entry | Strong overlap with Phase 5 and baseline lists | Independent, reproducible diagnostics; downstream tests | Baseline if released | Pending |
| Grapheme Pair Encoding (R12) | Grapheme-aware BPE | Grapheme-level merges | BPE variant | Pending | Coverage not checked | Pending | Grapheme metrics | Diagnostic use, not a new tokenizer | Grapheme approach | Pending |

## Conclusions

- Cross-language disparity measurement is established (R6, R7). This project must not present it as new.
- Indic-specific tokenizer design is active (R11, R12 and several pending 2025 and 2026 papers). Novelty must be re-checked against them in Phase 0.
- The planned differentiation, which is not yet validated, is the combination of slice-level causal diagnostics, explicit cost linkage with estimates and measurements kept apart, and controlled adaptation experiments with downstream quality.
