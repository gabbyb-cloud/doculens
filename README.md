# DocuLens

Turn plain-text invoices into structured, editable information, validate it and export JSON.

[Try the portfolio demo](https://gabbyb-cloud.github.io/gabbyb-portfolio-2027/demos/doculens.html?mode=try) · [Verification](VERIFICATION.md) · [Engineering reference](ENGINEERING_REFERENCE.md)

![Authentic DocuLens interface with fictional invoice data](https://gabbyb-cloud.github.io/gabbyb-portfolio-2027/assets/doculens-portfolio-cropped.webp)

## What it demonstrates

- Full-stack application design, document parsing and typed data contracts.
- Editable extraction results with Zod validation before export.
- Defensive handling of missing fields and untrusted output.

## Engineering evidence

Historical local verification (October 29 and 31, 2026): **148/148 tests passed**, type checking and production build passed, and two deliberate regressions were detected. Chromium extraction, correction and JSON download were exercised. These are not current CI or production results.

**Stack:** React · TypeScript · Vite · Node.js · Express · Zod · Vitest.

## Run locally

Use locked dependencies and a compatible Node.js version (see [engineering reference](ENGINEERING_REFERENCE.md)). Run `npm ci`, then `npm run dev`.

## Scope and license

Plain text only; no OCR or PDF extraction. Default parsing is deterministic; optional AI mode sends text to a model provider and successful real extraction has not been verified end to end. No production authentication; use fictional data. The browser portfolio demo is separate from the local application.

Copyright © 2026 Gabriell Bedoy. Original code is available for technical evaluation, not under an open-source license. [Rights reservation](COPYRIGHT.txt) · [Detailed limitations and setup](ENGINEERING_REFERENCE.md).
