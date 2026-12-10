# DocuLens

**See the signal.**

Schema-validated invoice extraction from plain-text documents, with editable results, explicit validation and controlled JSON export.

**React · TypeScript · Vite · Node.js · Express · Zod · Vitest**

[Explore the interactive portfolio demonstration](https://gabbyb-cloud.github.io/gabbyb-portfolio-2027/demos/doculens.html) · [Engineering verification](VERIFICATION.md) · [Copyright and rights reservation](COPYRIGHT.txt)

> Portfolio engineering project using synthetic sample documents. The linked demonstration is a separate portfolio experience, not a hosted production extraction service. Optional LLM extraction is not verified end to end.

## Engineering at a glance

| Area | Documented evidence |
| --- | --- |
| Automated tests | 148/148 passed across six files in historical local verification |
| Type safety and build | Type checking and Vite production build passed |
| Validation | Shared Zod schema; invalid data blocks JSON export |
| Test sensitivity | Two deliberate regressions detected in historical checks |
| Browser workflow | Chromium extraction, correction and JSON download verified |
| Data handling | Deterministic browser extraction with no observed extraction network requests |

These are documented results from October 29 and 31, 2026, not a current CI badge, production benchmark or security certification. See [VERIFICATION.md](VERIFICATION.md) for environments, evidence and exclusions.

## Overview

Document extraction is useful only when the resulting data can be inspected, corrected and trusted within a clearly defined validation boundary. DocuLens separates extraction from validation, keeps the source visible during review and requires schema-valid data before export. It demonstrates full-stack application design, typed contracts, defensive handling of untrusted output and reproducible testing.

## Workflow and capabilities

1. Upload a `.txt` file or paste plain text (maximum 20,000 characters / 100 KB).
2. Extract invoice number, invoice and due dates, vendor, currency, line items, subtotal, tax and total.
3. Review the source beside editable results; edits are revalidated on every keystroke.
4. Resolve blocking schema errors and inspect non-blocking arithmetic warnings.
5. Export validated JSON, including recorded warnings when present.

| Extraction mode | Behavior | Requirements |
| --- | --- | --- |
| Deterministic demo (default) | Browser-based, rule-based regex extraction; **not AI**. Missing fields remain `null`, rather than being guessed. | None |
| Optional AI | Local Express server calls an LLM; returned data is untrusted and validated by server and browser. | Server-side `ANTHROPIC_API_KEY`; successful real extraction not verified |

## Architecture

```mermaid
flowchart TD
    Input[Plain-text document] --> UI[React review workspace]
    UI --> Demo[Browser rule-based extractor]
    UI --> API[Local Express API - optional AI]
    API --> LLM[External model provider]
    LLM --> SV[Server validation]
    Demo --> Draft[Editable extraction draft]
    SV --> Draft
    Draft --> Gate[Shared Zod validation]
    Gate -->|Invalid| Errors[Blocking errors]
    Errors --> Draft
    Gate -->|Valid| Warn[Arithmetic cross-checks]
    Warn --> Export[Validated JSON with warnings]
```

The diagram is a conceptual view of the documented application paths, not a deployment topology. The default demo path does not call the model provider.

## Engineering decisions

- **Validation is the gate.** Demo output, model output and manual edits pass through one shared Zod schema (`shared/schema.ts`). Export accepts only validated data.
- **Schema errors block; arithmetic mismatches warn.** Discounts and rounding can legitimately affect totals, so line/subtotal/total discrepancies are flagged and recorded without blocking schema-valid export.
- **Model output is untrusted.** The server validates and reports issues; the browser validates again independently.
- **Missing data stays explicit.** The rule-based extractor returns `null` for missing fields; required-field violations are surfaced for review.
- **Human review remains central.** Users can correct extraction results before exporting a structured document.

## Security and privacy boundaries

- Model credentials remain server-side and are never sent to the browser.
- API request body limit: 128 KB; per-IP rate limiting on `/api/extract`.
- Host-header allowlist intended to guard against DNS rebinding; server binds to `127.0.0.1` by default.
- Strict Content Security Policy on the built application; submitted text is not echoed in errors or logged, as documented.
- Demo extraction runs in the browser. **Optional AI mode sends document text to the model provider.** Use synthetic documents for evaluation.
- Rate limiting is in-memory and per-process. Authentication is absent. These controls do not establish production security or suitability for public hosting.

## Quick start

The package declares Node.js 20.12+; documented successful environments used Node.js 22 and 24.20.0. Use a compatible environment and locked dependencies.

```bash
npm ci
npm run dev          # web: http://localhost:5173 (API: 127.0.0.1:8787)
npm run typecheck
npm test
npm run build && npm start   # built app served locally: http://127.0.0.1:8787
```

Optional AI mode: copy `.env.example` to `.env`, set `ANTHROPIC_API_KEY` locally and restart. Do not commit credentials. The default model ID has not been confirmed against a live account; `DOCULENS_MODEL` can override it. No paid API call is needed for the deterministic demo.

## Testing and verification

| Check | Historical result |
| --- | --- |
| Vitest | 148/148 passing, six test files, October 29 and 31 |
| Type checking and production build | Passed on both dates |
| Real server without API key | Health indicates unconfigured LLM; extraction returns 503 |
| Request safeguards | Foreign Host returned 403; 300 KB body returned 413 |
| Built app in headless Chromium | Strict CSP present; zero observed console errors or CSP violations |
| Browser workflow | Valid sample exported schema-matching JSON; invalid sample blocked export; manual date correction restored validity |
| Input validation | 20,000-character limit; PDF rejected; oversize and binary input rejection covered |
| Responsive behavior | No horizontal page overflow at 390 px after fix |
| Test sensitivity | Removing due-date validation and leaking a synthetic key in health output each caused a test failure; code restored |
| Dependency audit | Zero reported vulnerabilities on October 31, including development dependencies |

Test areas include valid and invalid data, malformed extraction output, schema, rule-based extraction, mocked LLM client, server, draft/export and UI behavior. The October 31 Ubuntu/WSL verification used Node.js 24.20.0; the October 29 Linux container used Node.js 22. Two known synthetic key-like test strings were replaced with neutral placeholders before the final October 31 typecheck, test and build rerun.

**Evidence boundaries:** These are historical local results documented in [VERIFICATION.md](VERIFICATION.md). No successful real LLM extraction was performed; a deliberately fake key returned HTTP 401 and the UI displayed the failure. LLM client behavior is tested with mocked `fetch`. No hosted CI run, independent security certification or current dependency audit is claimed.

## Repository layout

```text
shared/   schema, demo extractor, limits, samples (browser and server)
server/   Express app, LLM client
src/      React UI
tests/    Vitest suites (schema, extractor, LLM client, server, draft/export, UI)
```

## Known limitations

- Plain text only: **no PDF or OCR support**.
- The deterministic parser handles common labels/layouts rather than arbitrary invoices; accuracy is tested on three synthetic samples and unit cases, not a broad corpus.
- `$` is assumed to mean USD; ambiguous slash dates use `MM/DD/YYYY`; European number formats such as `1.234,56` are unsupported.
- One invoice per document; negative amounts (credit notes) are rejected.
- No authentication; per-process, in-memory rate limiting. Intended for local use, not public hosting.
- Successful real LLM extraction and default model availability are not verified. AI mode must not be considered operational end to end.
- Safari, Firefox, screen readers, load/concurrency and Windows/macOS were not tested in the documented verification. Labels and ARIA are present but unaudited.

## License and reuse

Copyright © 2026 Gabriell Bedoy. All rights reserved.

DocuLens is made available publicly for portfolio review and technical evaluation. No open-source license is granted for the original project code.

Except as permitted by applicable law or platform terms, copying, modifying, redistributing, sublicensing, or commercially reusing the original project code requires prior permission from the copyright holder.

Third-party dependencies and other third-party material retain their respective licenses. For licensing or reuse inquiries, contact the repository owner through GitHub.

See [Copyright and rights reservation](COPYRIGHT.txt) for the standalone notice using the repository's public GitHub identity.
