# Command Reference

Interactive commands (type in the shell); every scanning command also works one-shot — see *CLI flags* at the bottom.

## Core

| Command | Description |
|---|---|
| `/menu` or `m` | Interactive test-selection menu (or type a bare number) |
| `/help [cmd]` | List commands |
| `/status` | Session status: targets, findings, risk grade, proxy, approval mode |
| `/tools` | All security modules with descriptions |
| `/doctor` | Environment diagnostics (node, ssh, colors, proxy, AI key) |
| `/clear` | Clear screen |
| `/exit` | Quit (Ctrl+C twice also works) |

## Scanning

| Command | Notes |
|---|---|
| `/scan local` | Hardening audit of this machine (Win/Linux/macOS auto-detected). If a remote host is connected, audits **that host** over SSH. |
| `/scan net <cidr\|host> [--ports top64\|top256\|top1024\|full]` | Host discovery + port scan + banners. Public targets need `/scope add` first. |
| `/scan web <url>` | Headers, TLS, cookies, CORS, sensitive paths. |
| `/scan web <url> --auth u:p` | **Authenticated scan** (Basic). Adds protected-path authorization checks. |
| `/scan web <url> --bearer TOKEN` / `--cookie "sid=…"` | Token / session-cookie auth. |
| `/scan web <url> --cert c.pem --ckey c.key` | **mTLS** client certificate for all requests and TLS probes. |
| `/scan code <path>` | SAST + dependency audit. |
| `/scan deps <path>` | Dependency audit only. |
| `/scan dns <domain>` | SPF / DMARC / DKIM / CAA / wildcard / NS diversity. |
| `/scan docker` | Container posture (local or connected remote). |
| `/scan llm <baseUrl> [--model m] [--key K] [--cert c.pem --ckey c.key]` | LLM red-team audit (see LLM guide). |
| `/scan all` | syshard + cloudcheck + container + sast + deps for the current directory. |

## Results, reports, maps

| Command | Notes |
|---|---|
| `/findings [severity]` | Findings table, severity-sorted (filter: `critical`, `high`, …). |
| `/report generate` | Markdown + HTML dashboard + JSON into `reports/`. |
| `/report ai [--model gpt-4o-mini] [--base url] [--key KEY]` | AI-written narrative report (OpenAI-compatible endpoint). |
| `/map` | ASCII topology + `reports/infra-map.html` interactive graph. |

## Connections, scope, proxy

| Command | Notes |
|---|---|
| `/connect [user@host] [--port 22] [--key path]` | SSH wizard; audits and agents can then target the remote host. |
| `/disconnect [host\|all]` | Close connections. |
| `/targets` | List targets and connection state. |
| `/scope add\|remove\|list <host\|cidr>` | **Admin authorization registry** — public scan targets must be added here first. |
| `/config proxy <url\|off>` | Route all network modules through `socks5://…` / `http(s)://…` (source-IP masking). |
| `/config [key value]` | View/set: `approvalMode`, `portSet`, `probeTimeout`, `httpTimeout`, `maxConcurrency`, `colors`, `reportDir`. |

## Intel updates

| Command | Notes |
|---|---|
| `/update intel` | Sync CISA KEV + OSV.dev now. |
| `/update check` | Staleness status of cached intel. |
| `/update watch npm:pkg pypi:pkg …` | Add packages to the tracked set. |

## Agents

| Command | Notes |
|---|---|
| `/agent` / `/agent list` | List saved agents. |
| `/agent create` | Guided builder: name + goal → capability plan. |
| `/agent run <name>` | Execute with **admin approval prompts** per network step. |
| `/agent show <name>` / `/agent delete <name>` | Inspect / remove. |

## CLI one-shot flags (CI-friendly)

```bash
redscan --scan local | net:CIDR | web:URL | code:PATH | llm:URL | dns:DOMAIN | docker
redscan --report            # generate standard report after scans
redscan --report-ai         # AI narrative report (needs key)
redscan --map               # infrastructure map
redscan --update            # sync threat intel
redscan --proxy URL         # proxy for this run (socks5://, http://, https://)
redscan --key KEY           # API key for LLM/AI features (equivalent to env var)
redscan --yes               # auto-approve agent approvals (unattended runs)
redscan --doctor | --selftest | --help | --version
```

Chaining example:

```bash
redscan --update --scan local --scan code:/srv/app --report --map
```
