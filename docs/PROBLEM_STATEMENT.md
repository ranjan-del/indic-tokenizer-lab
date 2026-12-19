# Problem Statement

## The Problem

Modern language models often use tokenizers trained on datasets with uneven language representation. Different languages can therefore need substantially different numbers of tokens to express equivalent information. Indian languages add further factors: diverse scripts, orthographic conventions, conjuncts and combining marks, rich morphology, code-mixing, transliteration into Latin script and noisy user input. A tokenizer that looks efficient on English may fragment words in another language, consume more context budget, or represent languages unevenly.

## Why It Matters

Longer token sequences for the same content can affect:

- Context-window utilisation and effective information capacity.
- Input and output token costs where usage is priced per token.
- Prefill computation.
- KV-cache memory, which grows with sequence length.
- Inference latency.
- Multilingual model accessibility.

Published studies report substantial disparities. Petrov et al. (NeurIPS 2023) report tokenized lengths differing by up to about 15 times for translated content across 17 tokenizers. Ahia et al. (EMNLP 2023) report up to about 5 times more tokens for the same information across 22 languages with a commercial API. Rust et al. (ACL 2021) report that a dedicated monolingual tokenizer can matter for downstream performance. Full references are in [RELATED_WORK.md](RELATED_WORK.md). These are third-party findings; this project has not reproduced them.

## Who Experiences It

| Who | Effect |
|---|---|
| Speakers of under-represented languages using LLM products | Higher cost per request, less content fits in context. |
| Engineers deploying multilingual models | More memory and latency per request than an English baseline suggests. |
| Model builders | Uncertainty over whether to adapt a vocabulary and at what cost. |
| Researchers | Results that are hard to compare because normalisation, data and versions differ. |

## How Existing Solutions Address It

Tokenizer libraries (SentencePiece, Hugging Face Tokenizers, tiktoken) provide training and encoding but not cross-language diagnostics. Research papers measure disparities and propose new tokenizers or adaptation methods, typically with their own data and protocols. See [COMPETITIVE_ANALYSIS.md](COMPETITIVE_ANALYSIS.md).

## Remaining Limitations

- Single aggregate numbers (for example average tokens per word) hide language, script and domain failures.
- Word-based fertility depends on word segmentation, which differs across languages.
- Code-mixed and romanised text is often merged into monolingual scores or omitted.
- Normalisation choices are rarely reported, although they can change token boundaries.
- Token-count differences are seldom connected to measured system costs.
- Lower fertility is sometimes treated as evidence of better model quality without a downstream test.

## What This Project Investigates

A diagnostic and downstream-impact framework that explains fragmentation and connects it to context, memory and cost, with controlled vocabulary adaptation as a later, gated research phase. The objective is to investigate differences systematically, not to assume every tokenizer is inefficient for every Indian language.

## Measuring Whether It Works

See [METRICS.md](METRICS.md) and the acceptance criteria in [ROADMAP.md](ROADMAP.md). The baselines are existing tokenizers used unchanged and, for adaptation, an unchanged-tokenizer model under the same training budget.

## When the Approach Could Fail

- Parallel data may not be truly equivalent in content, which biases ratios.
- Diagnostics may describe fragmentation without predicting downstream effects (hypothesis H5).
- Theoretical cost estimates may diverge from runtime behaviour because of caching, batching and allocator overhead.
- Data licensing may prevent publishing the inputs needed for full reproduction.
