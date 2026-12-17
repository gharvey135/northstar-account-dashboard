# Northstar Account Health Dashboard

**Live:** https://northstar-account-dashboard.vercel.app

A customer-facing account health review for Northstar Retail Group, a fictional
customer running an AI support assistant in production. Northstar, its deployment
and its numbers are an exercise I wrote myself to show how I would report on a
live AI deployment to the customer who pays for it.

## Who the page is for

Northstar's VP Customer Experience, VP Engineering and Finance. It covers
1 to 31 August 2026: adoption and usage, speed and reliability, answer quality
and escalations, spend, known caveats, risks with recommended actions, and
proposed next steps. Internal commercial judgment (sentiment, margin, expansion
odds) is left out on purpose. That lives in the internal companion view:
[internal-qbr-dashboard](https://github.com/gharvey135/internal-qbr-dashboard).

## How it is built

- Every figure on the page comes from one CSV:
  [`northstar-account-dashboard/data/northstar_flagship_30_day_metrics.csv`](northstar-account-dashboard/data/northstar_flagship_30_day_metrics.csv)
  (31 daily rows, one deployment, no imputation).
- The page is a single static
  [`index.html`](northstar-account-dashboard/index.html) with inline CSS, inline
  JavaScript and the data inlined. The 12 charts are drawn as SVG by the page's
  own code. No framework, no build step, no dependencies.
- To view it locally, open `northstar-account-dashboard/index.html` in a browser.

## Deployment

Vercel, with the project's Root Directory set to `northstar-account-dashboard/`,
Framework Preset "Other", no build command. Pushes to `main` deploy automatically.
More detail is in [`northstar-account-dashboard/README.md`](northstar-account-dashboard/README.md).

Built by Georgia Harvey. MIT licensed.
