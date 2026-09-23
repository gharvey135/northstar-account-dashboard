# Northstar Retail Group — Account Health Dashboard

Customer-facing account health review for the Northstar flagship support assistant,
covering 1–31 August 2026: adoption and usage, speed and reliability, answer
quality and escalations, spend, known caveats, risks with recommended actions, and
proposed next steps.

**Audience: Northstar — VP Customer Experience, VP Engineering, Finance.**
No internal sentiment, competitive intelligence, margin assumptions, expansion
confidence or other internal commercial judgment appears on this page.

Every figure derives from `data/northstar_flagship_30_day_metrics.csv` — 31 rows,
one deployment, no imputation or adjustment. All 47 numeric claims on the page were
re-derived from that file independently of the code that produced them.

## Project type

Static HTML / CSS / JavaScript. No framework, no build step, no dependencies,
no `npm install`. A single self-contained `index.html`: inline CSS, inline JS,
inline data, charts drawn as inline SVG by the page's own code. The only external
request is a Google Fonts stylesheet (Inter).

## Structure

```
.
├── index.html                                  the dashboard
├── data/northstar_flagship_30_day_metrics.csv  source data
└── README.md
```

## Deploying

Zero config. On Vercel: Framework Preset **Other**, Build Command **empty**,
Output Directory **empty**, no environment variables.

## Notes

- The page carries `<meta name="robots" content="noindex">`. Remove that line to
  allow search indexing.
- 12 charts, a 31/14/7-day range toggle and hover tooltips are all rendered
  client-side from the inlined data — nothing is rasterised.
- If Google Fonts is unreachable the page falls back to the system stack declared
  in each `font-family`; metrics shift slightly, layout holds.
