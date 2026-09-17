# Security Modules

Nine engines, each registering with the scan engine (`/tools` lists them live). Every finding carries severity, evidence, CWE/CVE reference, and a remediation.

## syshard — system hardening audit

Platform is auto-detected (`uname -s` remotely). Runs locally or over an SSH connection.

**Windows**: listening sockets (0.0.0.0 binds), risky admin ports (RDP/SMB/SSH/VNC), password policy (`net accounts`), Administrators group size, firewall profiles, UAC, autologon credentials in registry, SMBv1, Defender real-time protection, BitLocker status, RDP Network Level Authentication, LAPS, admin shares.

**Linux**: UID-0 non-root accounts (CRITICAL), interactive account population, `/etc/shadow` permissions, sshd config (root login, password auth), listening services (telnet/VNC flags), world-writable files, unusual SUID binaries, firewall state (ufw/iptables), pending updates count, fail2ban on exposed SSH.

**macOS**: FileVault, System Integrity Protection, Gatekeeper, application firewall, screen-sharing service, UID-0 accounts, world-writable system files, SUID in `/usr/local`/`/opt`, pending updates.

**All**: cloud credential files (`~/.aws/credentials`, `~/.ssh/id_rsa`, `~/.kube/config`) with permission checks.

## recon — network reconnaissance

- Host discovery via TCP probe sweep (22/80/443/445/3389/8080) across the CIDR.
- Port scanning with concurrency (~200 sockets), sets from `top64` to `full` 65535.
- Banner grabbing on HTTP-like ports (`HEAD /`).
- Service identification (built-in 60+ port/service map) and OS inference from port signature.
- Risky-exposure findings: telnet, FTP, unauthenticated Docker API (2375), VNC, SNMP, memcached, Elasticsearch, Redis, exposed RDP/SMB.
- Works **through the configured proxy** (SOCKS5 dials), hiding your source IP.

## webscan — web application audit

- Security headers: HSTS, CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy.
- Information disclosure: Server version, X-Powered-By.
- Cookie flags: Secure / HttpOnly / SameSite on session cookies.
- CORS: arbitrary-origin reflection (CRITICAL when combined with credentials).
- Sensitive paths: `/.git/config`, `/.env`, `/server-status`, `/phpinfo.php`, backups, `.DS_Store`, robots.txt disclosure…
- TLS: certificate expiry, weak signature, deprecated protocols (TLS 1.0/1.1), weak ciphers, HTTP→HTTPS redirect.
- **Authenticated mode** (`--auth/--bearer/--cookie`): verifies credentials, then checks that `/admin`, `/dashboard`, `/api/user`… actually enforce authorization (CWE-862) — catches "hidden behind a menu" pages with no server-side authz.
- **mTLS** (`--cert/--ckey`): client certificate used for every request and TLS probe.

## sast — static code analysis

45+ regex rules × language filters, plus entropy-based secret detection. Categories:

- **Secrets**: AWS keys, Google/Stripe/Slack/GitHub tokens, JWTs, private keys, DB connection strings, generic password assignments, key files (`id_rsa`, `*.pem`).
- **Injection**: SQL concatenation, command injection, eval family, Python pickle/yaml, XSS sinks, path traversal, XXE, LDAP, header injection.
- **Crypto**: MD5/SHA1 for security use, DES/RC4/ECB, insecure randomness, hardcoded keys/IVs, disabled TLS verification.
- **Config**: debug in production, CORS wildcard, CSRF disabled, open redirect, 0.0.0.0 binds, cleartext HTTP endpoints.
- **Auth**: JWT `none` algorithm, plaintext password comparison, weak session secrets.
- **Containers**: USER root, privileged mode. **Exposure**: SQL dumps, backup artifacts.

Findings include file:line and matched source line as evidence.

## depscan — dependency vulnerabilities

- Parses `package.json`, `requirements.txt`, `go.mod`, `pom.xml`, `Gemfile`.
- Embedded DB of famous CVEs (Log4Shell, Spring4Shell, prototype pollution kits…).
- **Live OSV.dev enrichment** (gracefully offline-tolerant).
- **CISA KEV escalation**: any advisory listed as actively exploited → CRITICAL + ransomware note.
- Synced intel from `/update` adds thousands more advisory ranges (see the threat-intel guide).

## dnssec — DNS & email spoofing

SPF presence/strictness/lookup-limit, DMARC policy + reporting, DKIM selector coverage, CAA (which CAs may issue certs), wildcard DNS, single-provider nameserver risk.

## container — Docker posture

Privileged containers (CRITICAL), containers running as root, sensitive host mounts (`docker.sock`, `~/.aws`, `/etc/shadow`), `:latest` sprawl, socket permissions (world/group-writable).

## cloudcheck — cloud posture

IMDSv1 reachability and tokenless metadata reads (SSRF → role takeover), GCP metadata probe, runs with `/scan local`.

## llmsec — LLM red-team

See the dedicated guide: `LLM-Security-Audit`.

---

## Severity model

| Severity | Weight | Examples |
|---|---|---|
| CRITICAL | 10 | RCE-class deps (Log4Shell), jailbroken LLM, exposed Docker API, hardcoded cloud keys |
| HIGH | 4 | missing SPF/DMARC, system-prompt extraction, disabled firewall |
| MEDIUM | 2 | missing CSP, p=none DMARC, weak hash use |
| LOW | 1 | version disclosure, verbose robots.txt |
| INFO | 0 | posture notes, verified-good checks |

Grade: score 0→A, ≤4→B, ≤10→C, ≤20→D, else F.
