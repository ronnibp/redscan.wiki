# Reporting

`/report generate` (or **Reports → Generate** in the web console) writes three artifacts into `reports/`:

| File | Audience | Contents |
|---|---|---|
| `redscan-report-<ts>.md` | engineers | executive summary, scope & methodology, per-finding evidence + remediation, LLM posture, inventory |
| `redscan-report-<ts>.html` | management | executive dashboard: grade badge, severity donut, filters, findings table, methodology log |
| `redscan-report-<ts>.json` | tooling | full machine-readable dump |

![HTML executive dashboard](images/html-report.png)

## AI-written narrative report

`/report ai` (web: fill the model + key fields) sends a **compacted JSON of your own assessment data** to any OpenAI-compatible endpoint and writes a consultant-grade narrative: executive summary, risk posture, key-findings analysis, **prioritized remediation roadmap (0–7d / 30d / strategic)**, residual risk.

- Key comes from `OPENAI_API_KEY`/`AEGIS_LLM_KEY` or the form — **never persisted**
- Any endpoint works with `--base https://your-gateway/v1` (keep data on-prem)
- Output lands in `reports/redscan-report-<ts>-ai.md` with a review-before-delivery header

![Reports view](images/web-reports.png)

## Grading model

Every finding has a weight — CRITICAL ×10, HIGH ×4, MEDIUM ×2, LOW ×1:

| Score | Grade | Reading |
|---|---|---|
| 0 | A | no weighted findings |
| ≤ 4 | B | minor hygiene items |
| ≤ 10 | C | real issues, contained |
| ≤ 20 | D | significant exposure |
| > 20 | F | urgent remediation |

One CRITICAL is not yet an F — but two are. A single Log4Shell-class finding deserves emergency treatment regardless of the letter.

## Findings lifecycle

- Findings accumulate across the session and **deduplicate** by rule+target+evidence (repeats increment `occurrences` — shown as `×3`)
- Every finding records title, severity, module, host:port or file:line, evidence, detail, remediation, CWE/CVE/OWASP reference, confidence
- CI: parse `reports/*.json` (`counts.CRITICAL`, `grade`) to fail builds
