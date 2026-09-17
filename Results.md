# Results

Concise answers first; the evidence is one link deeper.

| Question | Current answer |
|---|---|
| Does top-1 routing increase stored capacity efficiently? | Yes: 1.86 times the parameters at 1.02 times the active parameters per token |
| Do experts specialize? | Yes at this synthetic scale: 0.61 against a 0.25 blind baseline |
| Is top-2 clearly better? | No: better fit, first held-out MLPL answers, worse validation loss, twice the work |
| Does more training fix low-data behavior? | No: doubling epochs at 120 examples worsens validation loss |
| Does more data help? | Yes: eightfold data cuts validation loss by two thirds |
| Does sparse dispatch save work? | Yes: 13,440 to 3,360 expert row evaluations, outputs exactly equal |
| Is sparse dispatch faster yet? | No: dispatch bookkeeping outweighs the tiny matmuls skipped |
| Are cheap experts worth it? | With a shared expert: sixteen rank-4 deltas give the best non-recurrent validation loss (3.46); deltas alone match the dense baseline (3.79) |
| Can compute replace parameters? | Partly: the mixture block applied three times reaches the lowest 120-example validation loss (3.42) and 38 to 46 percent of tokens change expert between recurrences; not a converging loop |
| Does external memory help? | Not at 90 windows: every table size lowers training loss and raises validation loss (3.93 to 4.67 against 3.79); the from-scratch form equals the builtin exactly |
| Do memory and compute sparsity complement each other? | Not at 90 windows: routing plus the table gives 4.60, with recurrence 4.76 at training loss 0.006, the worst held-out row of the seven-row ablation |

```mermaid
flowchart LR
  Q[Quality: exact match by family, validation loss] --> F[Findings]
  E[Economics: parameters, active per token, bytes] --> F
  R[Runtime: expert evaluations, latency, throughput] --> F
  D[Diagnostics: entropy, balance, KL, specialization] --> F
```

## Pages

- [Report card](https://github.com/sw-ml-study/moe-microscope/blob/main/docs/results/report-card.md): every experiment
  graded and ranked against its expectation, with the next step for each
- [Current findings](https://github.com/sw-ml-study/moe-microscope/blob/main/docs/results/current-findings.md): ten claims,
  each as evidence, interpretation, and limitation
- [Resource economics](https://github.com/sw-ml-study/moe-microscope/blob/main/docs/results/resource-economics.md): sizes,
  expert cost, stored versus active, quantization projections, residency,
  transfer estimates, each labeled measured, derived, or estimate
- [Quality](https://github.com/sw-ml-study/moe-microscope/blob/main/docs/results/quality.md): exact match by task family and
  validation loss, including the data-scale sweep
- [Generation benchmark](https://github.com/sw-ml-study/moe-microscope/blob/main/docs/reference/generation-benchmark.md):
  time to first token, throughput, tail latency
- [Full results table](https://github.com/sw-ml-study/moe-microscope/blob/main/docs/reference/results.md): one row per run
- [Docent results table](https://github.com/sw-ml-study/moe-microscope/blob/main/docs/reference/docent-results.md): the campus
  docent runs, with the held-out paraphrase columns where value over the
  deterministic matcher is measured
- [Live demo verification](https://github.com/sw-ml-study/moe-microscope/blob/main/docs/results/live-demo.md): what was checked
  on the published pages (frame by frame, and the panned animation at
  https://sw-ml-study.github.io/moe-microscope/landscape.html) after each deploy

## Headline sizes

| Model | Parameters | Active per token | Validation loss |
|---|---:|---:|---:|
| DN01 dense | 3,812 | 2,996 | 3.79 |
| MX01 top-1 of 4 | 7,096 | 3,064 | 3.76 |
| MX02 top-2 of 4 | 7,096 | 4,136 | 3.92 |
| LD01 shared plus 16 deltas | 6,132 | 3,396 | 3.46 |
| RM01 recurrent MoE R=3 | 7,096 | 7,392 | 3.42 |
| EG01 dense plus Engram 256 | 8,708 | 3,812 | 4.67 |
| RE01 recurrent MoE plus Engram | 11,992 | 9,840 | 4.76 |

See [[Experiments]] for the runs and [[Learn]] for the mechanisms.
