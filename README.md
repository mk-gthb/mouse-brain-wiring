# Following dye injections from vision toward movement in the mouse brain

CS 448B final. Region-level dye summaries from the
[Allen Mouse Brain Connectivity Atlas](https://connectivity.brain-map.org/).

**Live:** https://mk-gthb.github.io/mouse-brain-wiring/

## What is on the page

One-column guided path for a novice reader:

1. Intro + data note (mouse as motivating question only)
2. First payoff: LGd ↔ VISp with reverse choice and an inline result
3. Next finding: starts into caudoputamen (CP), with motor cortex emphasized
4. Broader (wild type) vs targeted (Cre) labeling on the same named paths
5. Explore matrix / injections / ranking after the first payoff
6. Methods details after the findings

Language stays at dye-labeling strength in the sample (not “one-way signal”).

## Run locally

```bash
npm install
npm run fetch-data   # optional refresh from Allen API
npm run dev          # http://127.0.0.1:4177
```

Stack: Vite + Vega-Lite / vega-embed. Author: Manasvini Kothari.
