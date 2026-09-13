# MoE Microscope

A tiny mixture-of-experts language model with an Engram memory table, built
from scratch in sw-MLPL, that you can see all of. Every step, data
structure, and transformation has an annotated diagram; every lesson is
measured for memory, speed, and quality.

This wiki is a navigation layer. The repository documents are canonical:
[docs/README.md](https://github.com/sw-ml-study/moe-microscope/blob/main/docs/README.md) is the landing page and
[README.md](https://github.com/sw-ml-study/moe-microscope/blob/main/README.md) the executive summary.

```mermaid
flowchart LR
  A[Dense model] --> B[Add experts]
  B --> C[Route to top-k]
  C --> D[Skip inactive experts]
  D --> E[Reuse one block recursively]
  E --> F[Add Engram memory]
  F --> G[Quantize experts]
  G --> H[Keep hot experts resident]
  H --> I[Schedule across CPU and NPU]
```

## Where to go

| If you want to | Start at |
|---|---|
| Understand the idea in ten minutes | [[Start Here]] |
| Learn the mechanisms one at a time | [[Learn]] |
| Know whether it works, with numbers | [[Results]] |
| Read one laboratory report | [[Experiments]] |
| Modify or reproduce it | [[Internals]] |
| Look something up | [[Reference]] |

## Status

Sagas 1 and 2 are complete (foundation, MoE from scratch) and Saga 3
(resource budget and documentation) is finishing. Recurrence, Engram,
distillation, quantization, expert caching, heterogeneous execution, the
interactive host, the configuration frontier, the CUDA move, and the final
findings report are planned, in that order. The live queue is
[docs/overview/sagas.md](https://github.com/sw-ml-study/moe-microscope/blob/main/docs/overview/sagas.md).
