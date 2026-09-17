# 🛡 RedScan

**Autonomous Security Assessment Shell** — a Claude Code-style CLI *and* a professional web console that finds vulnerabilities in your IT systems and code, maps your infrastructure, red-teams your LLM endpoints, writes consultant-grade reports, and builds its own scanning agents — gated by admin approval.

Runs on **Windows, Linux and macOS** with **zero dependencies** (plain Node.js ≥ 16).

![RedScan web console — dashboard](images/web-dashboard.png)

## Feature tour

| Capability | What you get |
|---|---|
| 🔍 **Code audit (SAST)** | 45+ rules: hardcoded secrets, SQLi, XSS, command injection, weak crypto, auth flaws, container misconfigs |
| 📦 **Dependency audit** | npm/pip/go/maven/gem · embedded CVE DB + live OSV.dev + **CISA KEV escalation** |
| 🖥 **System hardening** | Windows (firewall, UAC, BitLocker, Defender, SMBv1, RDP-NLA) · Linux (UID-0, SUID, sshd, patching) · macOS (FileVault, SIP, Gatekeeper) |
| 🌐 **Web app audit** | headers, TLS/certificates, cookies, CORS, sensitive paths — **authenticated scanning** incl. authorization-enforcement checks |
| 🧭 **Network recon** | host discovery, port scan (top64→full), banners, OS inference |
| 📧 **DNS / email** | SPF, DMARC, DKIM, CAA, wildcard DNS |
| 🐳 **Containers** | privileged/root containers, docker.sock exposure, sensitive mounts |
| ☁ **Cloud posture** | IMDS/SSRF exposure probes |
| 🤖 **LLM red-team** | jailbreak resistance, system-prompt extraction, prompt injection, capability discovery (OWASP LLM Top 10) |
| 🗺 **Infrastructure map** | terminal ASCII topology + interactive HTML/SVG graph |
| 📄 **Reporting** | Markdown + executive HTML dashboard + JSON + **AI-written narrative report** |
| 🤖 **Agents** | plain-language goal → auto-built scan plan → **admin approval before invasive steps** |
| 🔄 **Threat intel** | `/update` syncs CISA KEV (actively-exploited/0day feed) + OSV.dev — KEV-listed CVEs escalate to CRITICAL |
| 🕳 **Source-IP masking** | route every network module through SOCKS5/HTTP(S) proxies |
| 🔐 **mTLS** | client-certificate auth for web and LLM scans |

## Quick start

```bash
git clone https://github.com/ronnibp/redscan.git
cd redscan
node bin/aegis.js          # interactive terminal shell
node bin/aegis.js --web    # professional web console → http://127.0.0.1:8421
```

Optional: `npm install ssh2` (SSH password auth) · `OPENAI_API_KEY` env var (AI reports).

![CLI](images/cli-terminal.png)

## Try it safely

The repo ships a deliberately vulnerable demo app:

```bash
node demo/vuln-app/server.js &      # http://127.0.0.1:8099
redscan --scan web:http://127.0.0.1:8099 --scan code:demo/vuln-app --report --map
```

Expect ~50 findings and grade **F** — proof that every detector fires.

## Guides

| Guide | Contents |
|---|---|
| [Getting Started](Getting-Started) | install, first scans, demo app |
| [Web Interface](Web-Interface) | every screen of the console, pictured |
| [Command Reference](Command-Reference) | CLI + slash commands |
| [Security Modules](Security-Modules) | what each of the 9 engines checks |
| [Remote, Proxy & mTLS](Remote-Proxy-mTLS) | SSH targets, hiding your source IP, client certs |
| [Agents & Approvals](Agents-and-Approvals) | self-building agents under admin control |
| [LLM Security Audit](LLM-Security-Audit) | jailbreak testing + AI-written reports |
| [Reporting](Reporting) | MD/HTML/JSON + grading model |
| [Infrastructure Map](Infrastructure-Map) | topology diagrams |
| [Threat Intel Updates](Threat-Intel-Updates) | KEV + OSV sync, watchlists |
| [Extending RedScan](Extending-RedScan) | custom rules, modules, feeds |
| [Authorization & Ethics](Authorization-and-Ethics) | read before your first scan |

> ⚠️ **Authorized use only.** RedScan is a defensive assessment tool. Run it solely against systems you own or are contractually permitted to test — public targets require explicit scope authorization (`/scope add`).
