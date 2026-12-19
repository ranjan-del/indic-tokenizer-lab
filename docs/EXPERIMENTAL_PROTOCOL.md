# Experimental Protocol

Applies to every experiment. Record each run with the template in [experiments/README.md](experiments/README.md).

## Evaluation Principles

- Publish dataset source, licence, language labels, sampling method and exclusions.
- Report per-language and per-slice distributions; never hide weak slices behind a single aggregate.
- Separate tokenizer-only measurements, theoretical estimates and model-dependent outcomes.
- Pin tokenizer revisions, library versions, normalisation settings and random seeds.
- Do not infer language identity from personal or sensitive attributes.
- Preserve failed and inconclusive experiments.

## Tokenizer Comparison Procedure

1. Freeze the corpus snapshot (manifest hash) and tokenizer revisions.
2. Define language, script, domain and code-mixing slices before looking at results.
3. Run the same inputs through every tokenizer adapter.
4. Verify encode and decode behaviour and the normalisation policy.
5. Compute metrics per sample, then aggregate by slice.
6. Compute bootstrap confidence intervals for paired differences (default 95%, at least 1,000 resamples, seed recorded).
7. Publish raw machine-readable outputs and environment metadata.
8. Repeat timing runs to estimate runtime variance.

## Timing and Inference Measurements

- Separate setup time from execution time.
- Warm up before measuring.
- Synchronise GPU work before reading timers.
- Repeat measurements (at least five) and report median and spread.
- Record hardware, operating system, library versions and thread settings.
- Keep raw observations; avoid cherry-picking.

## Downstream and Adaptation Experiments

- State which variables are held constant (parameter count, training tokens, compute budget).
- Compare against an unchanged-tokenizer baseline.
- Do not compare perplexity across different tokenizations without normalisation, for example bits per byte.
- Use multiple seeds where feasible.
- Document required hardware, memory, runtime, estimated cloud cost, justification and lower-cost alternatives before starting any expensive run.

## Statistical Reporting

- Sample counts for every slice.
- Median, 5th and 95th percentiles, and mean where useful.
- Paired differences with confidence intervals.
- Correction for multiple comparisons when many slices are tested at once.
- A difference is reported as a finding only if its interval excludes zero and the effect size is stated.

## Reproducibility

- Each run produces a manifest recording git commit, dataset version and hash, tokenizer revisions, configuration, seeds, hardware and software versions.
- Large datasets, model weights and generated artefacts are not committed; use checksums and retrieval scripts.
