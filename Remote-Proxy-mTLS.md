# Remote Targets, Proxy & mTLS

## Local vs remote scanning

All audit modules execute through a **transport**:

- **local** — child processes on this machine.
- **remote** — the same commands over an SSH session.

Connect once; scans then target the remote host automatically:

```
/connect deploy@10.20.1.15
/scan local          ← audits 10.20.1.15 over SSH (Linux/macOS profile auto-detected)
/scan docker         ← container posture on the remote host
```

## SSH connection modes

| Mode | Auth | Requirements |
|---|---|---|
| `ssh2` package | password **or** key | `npm install ssh2` in the RedScan folder |
| system `ssh` CLI | key only (BatchMode) | Windows 10+, Linux, macOS ship it |

`/connect` picks ssh2 when available, otherwise falls back to the CLI and tells you what to install for password auth. Passwords are entered with hidden input and never written to disk.

Disconnect with `/disconnect host` (or `all`). `/targets` shows connection state.

## Source-IP masking with a proxy

Route **every** network module — port scans, web probes, LLM audits, OSV queries — through a proxy:

```
/config proxy socks5://user:pass@10.8.0.5:1080      # persist
/config proxy http://proxy.corp:3128                # HTTP CONNECT
/config proxy https://proxy.corp:8123               # TLS-wrapped CONNECT
/config proxy off                                   # direct again
```

or per-run: `redscan --proxy socks5://10.8.0.5:1080 --scan web:https://target`

Implementation notes:

- SOCKS5 (RFC 1928) and SOCKS5 user/password auth (RFC 1929) implemented from scratch — no dependencies.
- Targets are addressed by **hostname** through the proxy (`socks5h` semantics) — your **DNS queries also leave from the proxy**, not your machine.
- `/status` shows the active proxy; `/doctor` validates the URL.
- The **scope-authorization gate applies identically** to proxied traffic — a proxy is never a license to scan systems you may not test.

## Authenticated web scanning

```
/scan web https://app.corp --auth admin:s3cret            # HTTP Basic
/scan web https://app.corp --bearer eyJhbGci…             # token APIs
/scan web https://app.corp --cookie "session=abc123"      # session cookie
```

With credentials present, webscan additionally:

1. verifies them (a 401/403 produces an INFO note so you know the rest ran unauthenticated),
2. probes protected paths (`/admin`, `/dashboard`, `/api/user`, `/account`, `/api/admin`) **with and without** credentials — a path that answers anonymous users is a CWE-862 broken-authorization finding, not just a missing-button problem.

## Mutual TLS (client certificates)

For endpoints that require client certificates (zero-trust meshes, service meshes, mTLS APIs):

```
/scan web https://internal.corp --cert client.pem --ckey client.key
/scan llm https://llm.corp/v1 --cert client.pem --ckey client.key --key $API_KEY
```

The certificate is used for **every** request and for the TLS-handshake probes (protocol/cipher checks), so results reflect exactly what a legitimate client sees. `--cert`/`--ckey` accept PEM files; the pair is loaded once per scan and never persisted. Files are read at scan time — generate low-privilege scan certs where possible.
