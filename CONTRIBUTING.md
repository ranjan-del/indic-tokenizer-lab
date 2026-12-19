# Contributing

Contributions should improve reproducibility, correctness, language coverage or interpretability. The project is in Phase 0 and contains documentation only, so the most useful contributions now are verified references, dataset provenance checks, metric definitions and review of the experimental protocol.

## Before You Start

- Read [AGENTS.md](AGENTS.md) and [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md).
- Check [docs/decisions/](docs/decisions/) so that you do not reopen a settled decision without new evidence.
- Open an issue before building a large integration; there is no stable interface yet.

## Opening an Issue

Include the tokenizer and library version, the corpus manifest (or a safe synthetic reproduction), the normalisation policy, the expected behaviour and the actual behaviour. Never attach private or restricted text.

## Pull Requests

- Add tests for Unicode and multilingual edge cases.
- Keep normalisation explicit; do not silently transform inputs.
- Document metric definitions and limitations in [docs/METRICS.md](docs/METRICS.md).
- Pin or record external versions.
- Do not add datasets unless redistribution rights are clear; prefer manifests, checksums and retrieval scripts.
- Avoid claims such as "best tokenizer" without a reproducible protocol and evidence.
- Keep documentation changes separate from feature implementation.
- Update [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md) and [CHANGELOG.md](CHANGELOG.md) when your change alters status.

## Research Contributions

- Add references to [docs/RELATED_WORK.md](docs/RELATED_WORK.md) with title, authors or organisation, date, URL or DOI, relevant findings, limitations, relationship to this project and access date.
- If you cannot verify a reference, add it under Pending Verification instead.
- Record experiments with the template in [docs/experiments/README.md](docs/experiments/README.md), including failed or inconclusive ones.

## Style

UK English, no contractions, no em or en dashes, dates written as 20 December 2026, Title Case headings.

## Licence of Contributions

No licence has been chosen yet ([decision 0002](docs/decisions/0002-licence-apache-2-0-pending.md)). Until a licence is added, contributors should be aware that the terms under which contributions are distributed are not yet defined.
