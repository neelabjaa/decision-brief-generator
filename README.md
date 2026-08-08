# Decision Brief Generator

Turns a raw CSV into a structured decision brief: what the data shows, what's likely driving it, and what to do about it — with owners, effort, and deadlines attached.

> **Live demo:** _not deployed yet._ After enabling GitHub Pages, replace this line with
> `**[Live demo](https://<your-username>.github.io/decision-brief-generator/)**`

## What it does

Drop in a CSV. The page profiles it in your browser — column types, distributions, missing-data rates, period-over-period trends, segment breakdowns — then sends that compact statistical summary (not your rows) to Claude, and renders:

- **Situation** — a summary a busy reader could act on alone
- **Headline metrics** with direction of travel
- **Trend chart** for the primary time series
- **Findings**, each paired with the specific figures supporting it
- **Driver hypotheses**, labelled by confidence, each with a stated way to verify or kill it
- **Recommended actions** — prioritised, with owner, effort, expected impact, deadline
- **Watchlist** with trigger thresholds
- **Limitations** — what the data genuinely cannot tell you

Exports to PDF (print) or Markdown.

## Design notes

**Evidence is attached to claims.** Every finding carries the figures behind it, so a reader can check the reasoning rather than trust it.

**Hypotheses are labelled as hypotheses.** Causes are separated from observations and marked with a confidence level and a concrete verification step — the tool proposes what to check, it doesn't assert why.

**Limitations are a required section, not a disclaimer.** The model is instructed to state what the data can't support rather than fill the gap with plausible narrative. On the built-in sample, this correctly surfaces that the cost-per-demo gap is partly an artifact of how cost was allocated — the objection that would otherwise sink the recommendation in a meeting.

**The profile is inspectable.** Every brief has a collapsible panel showing the exact JSON sent to the model, so any number in the output can be traced back.

## Running it

No build step. Open `index.html`, or serve the folder:

```bash
python3 -m http.server 8000
```

**Sample brief** works with no setup. **Live generation** needs an Anthropic API key ([console.anthropic.com](https://console.anthropic.com)) pasted into the page. The key is held in tab memory only — never stored, never logged, never sent anywhere but `api.anthropic.com`.

## Input formats

CSV and TSV are parsed in-browser (quoted fields, embedded delimiters, currency and percentage formatting all handled). XLSX and PDF are not — convert them first.

## Limitations

- Single-table analysis; no joins across files
- Trend detection needs a parseable date column and at least 3 periods
- Segment breakdown uses the first low-cardinality text column against the first numeric column
- Figures in the brief are model-transcribed from the profile — spot-check anything load-bearing against the source

## Stack

One HTML file. Chart.js from CDN, everything else inline. ~50 KB.
