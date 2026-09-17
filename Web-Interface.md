# Web Interface

Start the console with:

```bash
redscan --web          # default port 8421
redscan --web 9000     # custom port
# or from the terminal shell:  /web
```

It binds to **127.0.0.1 only** (not exposed to your network) and gives you every RedScan tool in the browser, with **live progress over Server-Sent Events** and **in-browser approval prompts** for agents.

![Dashboard](images/web-dashboard.png)

## Dashboard

Risk grade badge, severity donut, per-severity stat cards, recent module runs, and the discovered host inventory — all updating live while scans run.

## Run Scans

Every module is one card with its inputs:

- **Network & ports** — CIDR + port set (`top64` → `full`)
- **Web application** — URL plus **Basic auth, bearer token, session cookie, and mTLS cert/key** for authenticated scanning
- **Code (SAST + deps)** — project path
- **LLM red-team** — endpoint, model, API key, mTLS
- **DNS & email spoofing** — domain
- **Local audit / Docker / Full sweep** — one click

![Run scans](images/web-scan.png)

Public/external targets are refused until you authorize them under **Settings → Authorized scope** — same legal guardrail as the CLI.

## Findings

Severity filters, module filter, and free-text search. Click any row for the full detail drawer — evidence, CWE/CVE reference, and remediation guidance.

![Findings](images/web-findings.png)
![Finding detail](images/web-finding-detail.png)

## Agents & the approval gate

Describe a mission; RedScan assembles a capability-scoped plan. When an agent wants to run a network probe, the browser shows the admin approval modal — **Deny** blocks the step instantly.

![Agents](images/web-agents.png)
![Approval prompt](images/web-approval.png)

## Reports

Generate MD + HTML + JSON with one click, or have an **AI model write the narrative report** (your API key, any OpenAI-compatible endpoint, never persisted).

![Reports](images/web-reports.png)

## Infrastructure

Build the topology from discovered hosts — ASCII in-panel, interactive SVG map one click away.

![Interactive map](images/infra-map.png)

## Targets & SSH

Connect remote hosts (key or password auth); subsequent audits execute over SSH on the remote machine.

![Targets](images/web-targets.png)

## Settings

Scanner tuning, **proxy** (source-IP masking), **authorized scope**, and **threat-intel status + update**.

![Settings](images/web-settings.png)

## Activity log

The ▤ button (bottom-right) opens a live, terminal-style activity feed — every module step, progress line, and approval decision as it happens.
