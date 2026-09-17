# Getting Started

## Requirements

- **Node.js ≥ 16** (tested on Node 24) — nothing else. Windows 10/11, Linux, and macOS all supported.
- Optional: `npm install ssh2` for SSH password auth (key auth works out of the box via the system `ssh`).
- Optional: `OPENAI_API_KEY` in the environment for AI-written reports.

## Install

```bash
git clone https://github.com/ronnibp/redscan.git
cd redscan
node bin/aegis.js          # interactive terminal shell
node bin/aegis.js --web    # web console → http://127.0.0.1:8421
npm install -g .           # optional: gives you the `redscan` command
```

Verify your install:

```bash
redscan --selftest     # 13 internal consistency checks
redscan --doctor       # environment diagnostics
```

## The terminal shell

![CLI](images/cli-terminal.png)

- `redscan ›` prompt with Tab-completion and history
- spinners show live progress
- type `m` for the numbered **test menu**, `/help` for all commands
- Ctrl+C twice exits

## Your first three scans

```
1          (or /scan local)     audit this machine — accounts, firewall, services, patching
/scan code .                    static analysis + dependency CVEs for this directory
/report generate                Markdown + HTML dashboard + JSON into reports/
```

Watch findings accumulate with `/findings`, then open `reports/redscan-report-*.html` in a browser.

## The demo target

The repo ships a deliberately vulnerable app:

```bash
node demo/vuln-app/server.js &     # starts on 127.0.0.1:8099
```

```
/scan web http://127.0.0.1:8099    # headers, cookies, CORS, /.env exposure…
/scan code demo/vuln-app           # planted AWS keys, SQLi, md5, Log4Shell-class deps
/map                               # topology
```

Expected: ~50 findings, grade **F** — every detector fires.

![Dashboard after the demo scans](images/web-dashboard.png)

## Where to go next

- [Web Interface](Web-Interface) — the same tools in the browser
- [Command Reference](Command-Reference) — every command and flag
- [Authorization & Ethics](Authorization-and-Ethics) — read before scanning anything real
