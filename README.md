# Human-Anchored AIQ

A compact proposal for expressing AI capability relative to a defined average-human baseline.

Human-Anchored AIQ is a bounded logarithmic communication scale. It is not a benchmark, not a psychometric test, and not a claim that intelligence is one-dimensional. It only translates a defined performance factor F into a readable score.

## Formula

Let:

```text
z = log10(F)
```

where F is the performance factor relative to the defined average-human baseline.

```text
AIQ = 100 + 100z / (6 + |z|)
```

For the intended above-baseline case F >= 1:

```text
AIQ = 100 + 100z / (z + 6)
```

## Anchors

| AIQ | Meaning |
|---:|---|
| 100 | defined average-human baseline |
| 125 | hundredfold baseline, F = 10^2 |
| 150 | one-million-fold baseline, F = 10^6 |
| 200 | upper mathematical horizon as F tends to infinity |

## Important Caveat

Define F first.

F may refer to tasks per unit time, useful output at equal quality, autonomous work under equal supervision, cost-adjusted output, or benchmark performance at equal error rate. Do not mix speed, quality, cost, autonomy, and reliability into one AIQ value unless the measurement setup states exactly how they are combined.

## Live Page

The interactive page is published via GitHub Pages:

https://andrehaferkorn.github.io/human-anchored-aiq/

## Status

Proposal, version 0.1.

## License

MIT License. See [LICENSE](LICENSE).
