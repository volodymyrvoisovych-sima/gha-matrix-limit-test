# GitHub Actions matrix-limit experiment

A throwaway sandbox that checks GitHub Actions limits with dummy jobs. Every job only echoes its
matrix values and exits. All workflows run on `workflow_dispatch` only.

- `a-static-257.yml`: one static matrix of 257 entries.
- `b-two-matrices-200.yml`: two sibling jobs, each with a 200-entry matrix (400 in one run).
- `c-orchestrator.yml`: a plan job splits N builds into batches; an outer matrix over the batches
  calls a reusable wrapper (`c-compile-batch.yml`), whose inner matrix calls a reusable dummy
  compile workflow (`c-compile.yml`) once per build.
- `d-dynamic-300.yml`: one dynamic matrix of 300 entries from `fromJSON`.
- `e-output-size.yml`: job outputs of increasing size, to find where the 1 MB output limit applies.
