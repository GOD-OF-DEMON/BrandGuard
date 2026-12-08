# BrandGuard — Evidence Before Publication

BrandGuard is a prototype for reviewing marketing content against brand guidelines before publication. It helps teams check a post, ad, email or page for brand, voice, legal and evidence issues — and record an approve / request-changes decision — before it goes live.

## Links

- **Live demo:** https://brandguard-demo-dahiyaharsh630-7779.vercel.app
- **Repository:** https://github.com/GOD-OF-DEMON/BrandGuard
- **Standalone browser demo:** open `index.html` directly or serve it from a static host.

## Features

| Area | What it does |
| --- | --- |
| Dashboard | Overview of total reviews, items awaiting review, passed checks and flagged items, plus recent reviews and brand-health scores. |
| Recent reviews | Filter the review queue by All, In review, Passed or Flagged. New submissions from the review form now appear here as In review. |
| New review | Submit an asset for review with its name, content type, owner and copy. The form is validated in the browser. |
| Brand guidelines | Example rules for logo usage, voice and tone, colour palette, claims and evidence, and third-party assets. Demo rules can be added in the session. |
| Evidence library | Reference notes for brand claims, such as the brand book, claim substantiation and disclosure checklist. |
| Approvals | Example decision queue. Approve or request changes on an item; the decision is shown in the demo session only. |
| Activity history | Searchable log of recent review events. |
| Settings | Demo workspace preferences, including workspace name and timezone. |

## How it works

1. **Submit** — Open New review, add the asset name, content type, owner and copy, then validate the submission.
2. **Check** — The item appears in Recent reviews on the Dashboard as In review. Compare it against the Brand guidelines and the Evidence library.
3. **Decide** — In Approvals, choose Approve or Request changes for the item.
4. **Track** — Follow the outcome in Activity history.

All steps in this demo run in the browser with sample data. Nothing is saved to a server.

## Tech stack

- **Standalone demo in this repository:** HTML, CSS and JavaScript in a single file, `index.html`. No build step and no dependencies.
- **Full application (separate, not in this repository):** Next.js frontend with a FastAPI backend and database, as described in the roadmap below. The `npm` commands in the original notes apply to that full application, not to the standalone demo in this repo.

## Project structure

```
BrandGuard/
├── index.html   # Standalone interactive demo (Dashboard, Review, Guidelines, Evidence, Approvals, History, Settings)
└── README.md    # This file
```

## Run the standalone demo

Open `index.html` in a browser. No build step is required for this file.

No installation, no environment variables and no account are needed for the demo.

## Prototype status

This repository includes a standalone interactive demo in `index.html`. The demo uses synthetic sample data and browser-only interactions.

**Not production-ready:** authentication, database persistence, real AI analysis, OCR, logo similarity checks, notifications, and server-backed approvals are not connected. Do not use sample compliance scores or decisions for real publication decisions.

## Roadmap

1. Add authentication, database, sessions, and server-side authorization.
2. Connect AI content analysis and OCR.
3. Add logo similarity checks, a real approval workflow, and audit events.
4. Add deployment configuration and a production database.

## Contributing

1. Fork the repository and create a branch for your change, for example `feat/add-review-search`.
2. Make a small, focused change and test it by opening `index.html` in a browser.
3. Open a pull request to `main` with a short description of what changed and how you tested it.

## Security notes

Browser-side validation is for user experience only and is not a security boundary. Repeat validation and authorization on the server. Never commit secrets; keep environment files out of version control.
