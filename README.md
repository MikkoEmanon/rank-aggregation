# My Meta-Rank Aggregator

A cute little tool for combining 2+ ranked lists into one consensus ranking. Like, for those who really like ranking stuff.

**Try it:** https://mikkoemanon.github.io/rank-aggregation/

## Two modes

**Mode 1: Single Method.** Pick one of the ten aggregation methods I shoved in there and check its ranking and scores.

**Mode 2: Two-Level Protocol.**

1. **Level 0:** your input lists, filtered by a list matching policy. Baseline disagreement is measured as mean Kendall distance (D0).
2. **Level 1:** run the selected rules, discard the ones whose scores tie exactly, since they can't give a strict ranking. The tie-free survivors form S′ (dispersion D1).
3. **Level 2:** treat S′ as new rank lists and aggregate once more, weighted per method or per family (dispersion D2).
4. **Stop here.** S′ is a deterministic function of Level 0, so a third level doesn't really add any new evidence. Accept that you need limits sometimes. Or code your own aggregator.

## Aggregation rules

| Family | Rules |
| --- | --- |
| Positional | Borda, Reciprocal Rank Fusion (RRF), Dowdall, Mean Rank, Median Rank |
| Pairwise | Copeland, Schulze, Ranked Pairs (Tideman), Kemeny-Young |
| Spectral | MC4 Markov chain |

Kemeny-Young is solved exactly (Held-Karp dynamic programming) for up to 12 items and falls back to a local-swap heuristic above that.

## Input format

One ranking per line (labels not obligatory):

```
Rank A: Black Metal > Thrash Metal > Death Metal > Doom Metal

Rank B: Black Metal > Death Metal > Thrash Metal > Doom Metal
```

Commas also work as separators. Blank lines between lists are fine. You can also paste blank-line-separated blocks with one item per line. Two example presets are built in for illustration. Have fun)
