# Claude Instructions: Indic Tokenizer Lab

Read [AGENTS.md](AGENTS.md) in full, then [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md), before starting any work. AGENTS.md is the single source of truth for project rules; this file only repeats the rules most often broken.

## Key Rules

- The repository holds documentation only. Every capability is at most `Designed`. Never describe a planned capability as implemented.
- Current phase: Phase 0 (Milestone 0). Do not skip the baseline and reproducible benchmark milestones.
- Never fabricate citations, numbers or benchmark results. Unverified references go under Pending Verification in [docs/RELATED_WORK.md](docs/RELATED_WORK.md).
- The candidate set of about 1,012 parallel sentences is unverified and absent. Do not report it as available.
- KV-cache and cost figures are theoretical estimates unless measured; label them so.
- Phases 0 to 3 must run on CPU. Never start paid cloud or paid API workloads without approval.
- Adapters never normalise text silently. Never enable remote code execution when loading tokenizers.
- No licence has been chosen. Do not add a LICENSE file without an owner decision ([decision 0002](docs/decisions/0002-licence-apache-2-0-pending.md)).
- After each meaningful task, update PROJECT_STATUS.md, decision records, experiment records and CHANGELOG.md.
- Writing: UK English, no contractions, no em or en dashes, dates as 20 December 2026, Title Case headings.
