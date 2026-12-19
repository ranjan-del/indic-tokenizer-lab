# 0002: Licence: Recommend Apache 2.0

- Status: Pending owner decision
- Date: 20 December 2026

## Context

The repository has no LICENSE file. Without one, no reuse rights are granted beyond those allowed by law, which blocks open-source contribution and reuse. The repository contains only documentation; no code has been licensed before, so no relicensing is involved.

## Decision (Recommended, Not Yet Taken)

Adopt the Apache License 2.0 for code and documentation.

Reasons:

- Permissive, so research and industry users can adopt the tools.
- Includes an explicit patent grant, relevant to tokenizer and model tooling.
- Compatible with the planned SentencePiece dependency, which is released under Apache 2 (R1 in [RELATED_WORK.md](../RELATED_WORK.md)). Licences of other planned dependencies are pending verification.

Until the owner decides, no LICENSE file is added and the README states that no licence has been chosen.

## Consequences

- If accepted: add `LICENSE` with the Apache 2.0 text, update README, CITATION.cff (`license: Apache-2.0`) and CONTRIBUTING.md.
- Datasets keep their own licences; the code licence does not relicense any data.
- If a GPL-licensed dependency is adopted (for example, if the Indic NLP Library licence is confirmed as GPL), compatibility must be reviewed.

## Alternatives Considered

- MIT: simpler and permissive, but without an explicit patent grant.
- A copyleft licence (GPL family): would limit adoption in the intended user groups.
- Separate licence for documentation (for example CC BY 4.0): possible later; not needed for the recommendation.
