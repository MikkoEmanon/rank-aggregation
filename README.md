# Having Fun with Rank Aggregation

A single-file, in-browser tool for combining several ranked lists into one consensus ranking. No install, no build step, no server: open `index.html` and go.

## Two modes

**Mode 1: Single Method.** Pick one of ten aggregation rules and inspect its ranking, scores, and whether it produced exact ties.

**Mode 2: Two-Level Protocol.**

1. **Level 0:** your input lists, filtered by a list matching policy. Baseline disagreement is measured as D0 (mean Kendall distance).
2. **Level 1:** run the selected rules and discard only those whose primary scores tie exactly. The tie-free survivors form S′ (dispersion D1).
3. **Level 2:** treat S′ as new voters and aggregate once more with Borda(S′), RRF(S′), and Copeland(S′), weighted per method or per family (dispersion D2).
4. **Stop.** S′ is a deterministic function of Level 0, so a third level adds no new evidence and would only amplify whichever rule family has more members.

## Aggregation rules

| Family | Rules |
| --- | --- |
| Positional | Borda, Reciprocal Rank Fusion (RRF), Dowdall, Mean Rank, Median Rank |
| Pairwise | Copeland, Schulze, Ranked Pairs (Tideman), Kemeny-Young |
| Spectral | MC4 Markov chain |

Kemeny-Young is solved exactly (Held-Karp dynamic programming) for up to 12 items and falls back to a local-swap heuristic above that.

## List matching policies

- **Strict:** every list must contain exactly the same items.
- **Union:** all unique items are used. Unranked items get 0 points in positional sums, rank *m + 1* in Mean/Median, and lose head-to-head to ranked items.
- **Intersection:** only items present in every list are used.

## Input format

One ranking per line, with or without a label:

```
Rank A: Black Metal > Thrash Metal > Death Metal > Doom Metal

Rank B: Black Metal > Death Metal > Thrash Metal > Doom Metal
```

Commas also work as separators. Blank lines between lists are fine. You can also paste blank-line-separated blocks with one item per line. Two example presets (metal subgenres) are built in.

## Other features

- Pairwise preference matrix and Schulze strongest-path matrix
- Condorcet winner detection
- Stable-prefix and unstable-swap diagnostics across surviving rules
- Saved experiments (stored locally in your browser)
- Copy the final ranking, copy a Markdown report, or export JSON

## Running it

Open `index.html` in any modern browser. It loads Tailwind CSS and Google Fonts from CDNs, so an internet connection is needed for styling.

To host it on GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**.

## Author

vibecoded by Mikko · [LinkedIn](https://www.linkedin.com/in/mikko-fidias-phd-362379237/)
