# Related Work

All entries below were checked by web lookup on 20 December 2026 (access date for every entry). Details were confirmed from the arXiv, ACL Anthology, conference or repository listing; findings are summarised from the abstract or listing, not from a full reading unless stated. Findings are the authors' claims, not results of this project. Anything not confirmed is under Pending Verification and must not be cited as fact.

## Verified References

### R1. SentencePiece

- Title: SentencePiece: A simple and language independent subword tokenizer and detokenizer for Neural Text Processing.
- Authors: Taku Kudo, John Richardson.
- Published: EMNLP 2018 (system demonstrations), November 2018; arXiv 19 August 2018.
- Links: https://aclanthology.org/D18-2012/ , DOI 10.18653/v1/D18-2012, https://arxiv.org/abs/1808.06226
- Relevant findings: implements BPE and Unigram segmentation trained directly from raw sentences; released under the Apache 2 licence.
- Limitations: a library, not a cross-language diagnostic method.
- Relationship: planned adapter target and reference tokenizer trainer.

### R2. How Good Is Your Tokenizer

- Title: How Good is Your Tokenizer? On the Monolingual Performance of Multilingual Language Models.
- Authors: Phillip Rust, Jonas Pfeiffer, Ivan Vulić, Sebastian Ruder, Iryna Gurevych.
- Published: ACL-IJCNLP 2021, August 2021; arXiv 31 December 2020.
- Links: https://aclanthology.org/2021.acl-long.243 , DOI 10.18653/v1/2021.acl-long.243
- Relevant findings: a dedicated monolingual tokenizer plays a role comparable to pretraining data size in downstream performance; replacing a multilingual tokenizer with a specialised one improved performance for almost every task and language studied.
- Limitations: Indian-language coverage in the study not checked.
- Relationship: supports hypotheses H2 and H5 and motivates downstream measurement.

### R3. ByT5

- Title: ByT5: Towards a Token-Free Future with Pre-trained Byte-to-Byte Models.
- Authors: Linting Xue and seven co-authors.
- Published: Transactions of the Association for Computational Linguistics, volume 10, pages 291 to 306, 2022.
- Links: https://aclanthology.org/2022.tacl-1.17 , DOI 10.1162/tacl_a_00461, https://arxiv.org/abs/2105.13626
- Relevant findings: byte-level models with minimal Transformer changes are competitive with token-level counterparts.
- Limitations: byte sequences are longer, which matters for scripts with multi-byte UTF-8 encodings.
- Relationship: token-free baseline concept and a reason to report tokens per UTF-8 byte.

### R4. No Language Left Behind (FLORES-200)

- Title: No Language Left Behind: Scaling Human-Centered Machine Translation.
- Authors: NLLB Team.
- Published: arXiv, first version 11 July 2022, revised 25 August 2022.
- Links: https://arxiv.org/abs/2207.04672
- Relevant findings: introduces the FLORES-200 multilingual evaluation benchmark.
- Limitations: dataset licence not confirmed in this lookup (see Pending Verification).
- Relationship: leading candidate source of parallel sentences.

### R5. FLORES Repository and FLORES+

- Title: facebookresearch/flores (FLORES-200 directory).
- Organisation: repository of the FLORES benchmark.
- Date: archived 21 November 2023.
- Links: https://github.com/facebookresearch/flores/tree/main/flores200 , successor https://github.com/openlanguagedata/flores
- Relevant findings: the original repository is archived and read-only; it states 3,001 sentences across dev, devtest and a hidden test split, and directs users to FLORES+ for current versions.
- Limitations: FLORES+ licence, language codes and access conditions not confirmed.
- Relationship: dataset version must be pinned to FLORES+ if used.

### R6. Language Model Tokenizers Introduce Unfairness Between Languages

- Title: Language Model Tokenizers Introduce Unfairness Between Languages.
- Authors: Aleksandar Petrov, Emanuele La Malfa, Philip H. S. Torr, Adel Bibi.
- Published: NeurIPS 2023; arXiv 17 May 2023, revised 20 October 2023.
- Links: https://arxiv.org/abs/2305.15425 , code https://github.com/AleksandarPetrov/tokenization-fairness
- Relevant findings: tokenized length of translated content differs by up to about 15 times across languages; disparities persist across 17 tokenizers, including multilingual ones.
- Limitations: measures length disparity; does not diagnose script-level causes or measure system costs.
- Relationship: closest prior work for H1; this project adds diagnostics and cost linkage.

### R7. Do All Languages Cost the Same

- Title: Do All Languages Cost the Same? Tokenization in the Era of Commercial Language Models.
- Authors: Orevaoghene Ahia, Sachin Kumar, Hila Gonen, Jungo Kasai, David Mortensen, Noah Smith, Yulia Tsvetkov.
- Published: EMNLP 2023, pages 9904 to 9923, December 2023.
- Links: https://aclanthology.org/2023.emnlp-main.614 , DOI 10.18653/v1/2023.emnlp-main.614, https://arxiv.org/abs/2305.13707
- Relevant findings: across 22 languages, some languages need up to about 5 times as many tokens for the same information with a commercial API, raising cost.
- Limitations: tied to one provider's tokenizer and pricing at the time.
- Relationship: prior work for the cost dimension of H3.

### R8. IndicTrans2 and IN22

- Title: IndicTrans2: Towards High-Quality and Accessible Machine Translation Models for all 22 Scheduled Indian Languages.
- Authors: Jay Gala, Pranjal A. Chitale and co-authors.
- Published: Transactions on Machine Learning Research, 2023; arXiv 25 May 2023.
- Links: https://arxiv.org/abs/2305.16307 , https://github.com/AI4Bharat/IndicTrans2 , https://huggingface.co/datasets/ai4bharat/IN22-Gen
- Relevant findings: introduces IN22, an n-way parallel benchmark for 22 Indian languages; IN22-Gen has 1,024 sentences and IN22-Conv has 1,503.
- Limitations: dataset licence not confirmed in this lookup.
- Relationship: candidate parallel source with all 22 scheduled languages.

### R9. FOCUS

- Title: FOCUS: Effective Embedding Initialization for Monolingual Specialization of Multilingual Models.
- Authors: Konstantin Dobler, Gerard de Melo.
- Published: EMNLP 2023.
- Links: https://aclanthology.org/2023.emnlp-main.829 , https://arxiv.org/abs/2305.14481 , code https://github.com/konstantinjdobler/focus
- Relevant findings: initialises embeddings for a new tokenizer from the source model's embeddings using overlapping tokens, without bilingual dictionaries.
- Limitations: Indian-language results not checked.
- Relationship: candidate method for Phase 5 embedding initialisation.

### R10. PagedAttention (vLLM)

- Title: Efficient Memory Management for Large Language Model Serving with PagedAttention.
- Authors: Woosuk Kwon and eight co-authors.
- Published: SOSP 2023, 23 to 26 October 2023; arXiv 12 September 2023.
- Links: https://arxiv.org/abs/2309.06180
- Relevant findings: KV-cache memory per request is large and grows dynamically; paged allocation reduces waste.
- Limitations: serving-system focus.
- Relationship: reason why theoretical KV-cache estimates differ from runtime usage (allocator and paging behaviour).

### R11. MUTANT

- Title: MUTANT: A Recipe for Multilingual Tokenizer Design (an earlier arXiv version appears under the title IndicSuperTokenizer).
- Authors: Souvik Rana and co-authors.
- Published: ACL 2026; arXiv 2511.03237, November 2025.
- Links: https://aclanthology.org/2026.acl-long.2146/ , https://arxiv.org/abs/2511.03237
- Relevant findings: the authors report a 39.5% average fertility improvement over one existing model tokenizer and 18% over another, across English, Indian languages and code.
- Limitations: a later paper states the tokenizer artefact was not publicly downloadable at that time; reported numbers are not independently reproduced.
- Relationship: directly overlapping Indic tokenizer design work; a candidate baseline if released.

### R12. Grapheme Pair Encoding

- Title: Egalitarian Language Representation in Language Models: It All Begins with Tokenizers.
- Authors: Menan Velayuthan, Kengatharaiyer Sarveswaran.
- Published: COLING 2025.
- Links: https://aclanthology.org/2025.coling-main.400
- Relevant findings: modifies BPE to operate on graphemes; argues that pre-tokenization matters more than the choice of tokenization algorithm.
- Limitations: language coverage not checked.
- Relationship: supports grapheme-based metrics and pre-tokenization diagnostics.

## Starting Points

Retained from the earlier research brief. These are starting points, not endorsements or proof of compatibility; check current versions, papers and licences before use.

- SentencePiece: https://github.com/google/sentencepiece
- Hugging Face Tokenizers: https://github.com/huggingface/tokenizers
- Hugging Face Transformers: https://github.com/huggingface/transformers
- tiktoken: https://github.com/openai/tiktoken
- Indic NLP Library: https://github.com/anoopkunchukuttan/indic_nlp_library
- FLORES dataset on Hugging Face: https://huggingface.co/datasets/facebook/flores
- ACL Anthology search: https://aclanthology.org/
- AI4Bharat: https://ai4bharat.org/

## Pending Verification

These items were found or recalled but not confirmed. Do not cite them as fact until checked.

| Item | What is unconfirmed |
|---|---|
| WECHSEL (Minixhofer et al., NAACL 2022), embedding initialisation for cross-lingual transfer | Primary source not retrieved. |
| Multilingual Tokenization through the Lens of Indian Languages: Challenges and Insights, arXiv 2506.17789 | Authors, venue, findings. |
| The Art of Breaking Words: Rethinking Multilingual Tokenizer Design, arXiv 2508.06533 | Authors, venue, findings. |
| BrahmicTokenizer-131K, arXiv 2605.29379 | Authors, findings, artefact availability. |
| AdaptTok-Indic: Script-Aware Adaptive Tokenization for Indic Languages, arXiv 2610.33017 | Authors, findings. |
| grapheme-kit: Grapheme-Level Metrics and Text Processing for Multilingual NLP, arXiv 2607.22456 | Authors, overlap with planned metrics. |
| Fewer Tokens Are Not Enough: A Devanagari Tokenizer with Protected Letter Units, arXiv 2612.03368 | Authors, findings; likely relevant to H5. |
| Hindi and Marathi grapheme cluster tokenizer, ACL 2026 (2026.acl-long.1037) | Title, authors, findings. |
| Study of tokenization across 17 Indic languages, Findings of ACL 2026 (2026.findings-acl.1632) | Title, authors, findings. |
| Constrained BPE and MorphTok (cited as grapheme-aware methods) | Primary sources. |
| BPE (Sennrich et al., 2016), Unigram (Kudo, 2018), WordPiece | Not looked up in this session. |
| Indic NLP Library licence | Sources conflict (MIT versus GPL); check the repository LICENSE file. |
| FLORES+ licence, language codes, access conditions | Not stated on the pages fetched. |
| IN22 and other AI4Bharat dataset licences | Not confirmed. |
| Licences of Hugging Face Tokenizers, Transformers, tiktoken | Not confirmed in this session. |
| Hinglish and romanised code-mixed corpora | No candidate identified or verified. |
| Common Voice text and transcripts as a text source | Licence and suitability not checked. |
| The candidate set of about 1,012 parallel sentences | Not present; provenance unknown ([decision 0005](decisions/0005-unverified-parallel-sentence-dataset.md)). |
