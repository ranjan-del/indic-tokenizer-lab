# Experiments

No experiments have been run. This folder will hold one record per experiment, named `EXP-NNNN-short-title.md`, with an optional machine-readable manifest `EXP-NNNN.yaml`. Failed and inconclusive experiments are kept. Large outputs are stored outside Git and referenced by checksum.

## Index

| ID | Title | Phase | Hypothesis | Status | Conclusion |
|---|---|---|---|---|---|
| None yet | | | | | |

## Experiment Record Template

Copy this template into a new file.

```markdown
# EXP-NNNN: <Short Title>

- Date started:
- Status: Planned | Running | Complete | Failed | Inconclusive
- Git commit:

## Research Question

## Hypothesis
(Reference H1 to H5 or S1 to S5 in docs/RESEARCH.md.)

## Baseline

## Independent Variables

## Controlled Variables

## Dataset
(Manifest path, version, hash, licence.)

## Hardware

## Configuration
(Tokenizer revisions, normalisation policy, seeds, library versions.)

## Metrics

## Success Criteria

## Failure Criteria

## Execution Instructions
(Exact commands to reproduce.)

## Raw Results
(Location and checksums of raw outputs.)

## Statistical Analysis

## Conclusion

## Limitations

## Follow-Up Experiments
```

## Manifest Template

```yaml
id: EXP-NNNN
title: ""
hypothesis: H1
git_commit: ""
dataset:
  manifest: ""
  version: ""
  sha256: ""
  licence: ""
tokenizers:
  - name: ""
    revision: ""
normalisation: none
seeds: [0]
hardware: ""
software: {}
metrics: []
status: planned
```
