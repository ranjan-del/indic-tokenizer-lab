# 0005: Treat the 1,012-Sentence Parallel Set as Unverified

- Status: Accepted
- Date: 20 December 2026

## Context

Earlier planning referred to a candidate dataset of approximately 1,012 parallel sentences. The repository audit on 20 December 2026 found no such dataset, manifest, checksum or provenance record in any file or commit. Its source and licence are unknown.

## Decision

The set is recorded as unverified and is not an available artefact. It must not be described as available or used in any experiment until its existence, source, version, licence and redistribution terms are documented in [DATASETS.md](../DATASETS.md).

## Consequences

- Phase 0 includes a task to locate it with provenance or retire it.
- The pilot corpus will use a verified parallel source instead (FLORES+ or IN22, pending licence checks).

## Alternatives Considered

- Assume it is a FLORES subset: rejected; no evidence supports this.
