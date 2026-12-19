# Metrics

All metrics are `Designed`; none is implemented. Each metric is computed per sample and aggregated per slice. Always report sample count and distribution (median, percentiles, tails), not only a mean.

## Layer 1: Tokenizer-Only Metrics (Deterministic)

| Metric | Definition | Caveat |
|---|---|---|
| Tokens per word (fertility) | Tokens divided by whitespace-delimited words or annotated lexical units | Word segmentation differs across languages; state the word definition. |
| Tokens per character | Tokens divided by Unicode code points | Code points are not grapheme clusters. |
| Tokens per Unicode grapheme | Tokens divided by extended grapheme clusters | Grapheme rules follow the Unicode version of the library used; record it. |
| Tokens per UTF-8 byte | Tokens divided by UTF-8 bytes of the input | Useful for storage and sequence diagnostics, not quality; Indian scripts use multi-byte characters. |
| Sequence length | Token count per sample, including special tokens only if stated | State whether special tokens are counted. |
| Sequence expansion | Token count relative to a documented baseline tokenizer or language | The baseline must be stated. |
| Parallel-sentence tokenization ratio | For an aligned pair, tokens in language X divided by tokens in the English source | Requires verified parallel data; translations may not be equal in content. |
| Vocabulary utilisation | Share of the vocabulary used on a slice | Strongly affected by corpus size. |
| Vocabulary coverage | Share of words or graphemes in a slice encodable without fallback | Tokenizer APIs differ. |
| Unknown-token rate | Share of tokens that are the unknown token, where applicable | Byte-level tokenizers have none. |
| Byte-fallback frequency | Share of tokens or characters represented through byte fallback | Detection method differs per tokenizer. |
| Word fragmentation | Distribution of tokens per word; share of words split into three or more tokens | Same word-definition caveat. |
| Round-trip reconstruction accuracy | Share of samples where decode(encode(text)) equals the input under the stated normalisation policy | Must state the normalisation policy. |
| Boundary stability | Change in segmentation under benign orthographic variants | Variants must be defined carefully. |
| Token distribution | Frequency, tail and concentration statistics | Corpus composition strongly affects it. |
| Tokenizer artefact size | Size on disk of the tokenizer files | Record format. |

## Layer 1b: Tokenizer Runtime Metrics (Measured)

| Metric | Definition | Caveat |
|---|---|---|
| Encode latency and throughput | Time per sample and samples per second for encoding | Hardware, batch size, threading and implementation matter. |
| Decode latency | Time per sample for decoding | Same. |

## Layer 2: Downstream Impact Estimates (Theoretical)

These are estimates and must be labelled as such ([decision 0008](decisions/0008-separate-estimates-from-measurements.md)).

| Metric | Definition | Caveat |
|---|---|---|
| Effective context capacity | Context window in tokens divided by median tokens per unit of content (for example per parallel sentence), giving content units that fit | Depends on the content unit chosen. |
| Estimated input-token cost | Tokens multiplied by a user-supplied price per token, with the price source and date recorded | Prices change; never hard-code them. |
| Estimated KV-cache consumption | See formula below | Theoretical only. |

KV-cache estimate for conventional attention, per sequence:

```text
KV bytes = 2 x layers x KV heads x head dimension x sequence length x bytes per element
```

The factor 2 covers keys and values. The additional memory attributable to a tokenizer difference is the same expression with sequence length replaced by the difference in token count. Batch size, quantisation, allocator overhead, paged or other cache architectures and runtime-specific behaviour are accounted for separately; for example, paged allocation changes actual usage (R10 in [RELATED_WORK.md](RELATED_WORK.md)). This estimate is not an empirical measurement.

## Layer 3: Empirical Inference Measurements (Phase 4)

Prefill time, time to first token, peak memory and measured KV-cache memory for small models on parallel inputs, compared with Layer 2 estimates. Measured on recorded hardware with warm-up and repetitions.

## Layer 4: Downstream Quality (Phases 4 and 5)

Task accuracy, and bits per byte where tokenizers differ, for the target language and for English. Perplexity is never compared across different tokenizations without normalisation.
