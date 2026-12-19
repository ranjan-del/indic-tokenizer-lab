# Vision

## Purpose

Indic Tokenizer Lab aims to become a trusted, reproducible way to answer one question for any tokenizer and any Indian language: what does this tokenizer cost this language, why, and does it matter for the model?

## What Success Looks Like

- A researcher can run the same manifest and pinned tokenizer revisions and obtain identical tokenizer-only metrics.
- A report shows, per language and slice, how many tokens equivalent content needs, which scripts, graphemes and words fragment most, and what that implies for context capacity and theoretical KV-cache memory.
- Empirical inference measurements, where taken, are shown next to the estimates with their uncertainty, never merged with them.
- Any vocabulary adaptation claim is backed by a controlled comparison against an unchanged-tokenizer baseline, including downstream quality and adaptation cost.
- Failed and inconclusive experiments are published alongside successful ones.

## Guiding Principles

- Measurement first: diagnose before proposing changes.
- Evidence over assumption: no tokenizer is assumed inefficient for a language until measured.
- Explain, do not only rank: show the cause of fragmentation, not a single leaderboard number.
- Separate layers: tokenizer-only metrics, theoretical estimates and empirical measurements are never mixed.
- Affordable by default: early phases run on a CPU-only laptop.
- Provenance and licensing are part of the result.

## Scope

In scope: tokenizer adapters, corpus sampling, normalisation audits, language and script aware metrics, reproducible reports, downstream cost estimation, empirical inference profiling, controlled vocabulary adaptation experiments (gated), dataset provenance.

## Non-Goals

- Training a foundation model.
- Claiming a universally best Indic tokenizer.
- Scraping unlicensed corpora.
- Replacing established tokenizer libraries.
- A plain token-count leaderboard.
- Becoming a duplicate of Samvibhaga, the separate research direction on language-adaptive multilingual representations.

## Relationship to Other Work

The project may provide tokenizer measurements to model-training and inference experiments, and may supply evidence to representation research. These are possible integrations, not runtime dependencies; the repository must remain independently useful.
