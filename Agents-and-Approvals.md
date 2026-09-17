# Agents & the Admin Approval Gate


![Agents in the web console](images/web-agents.png)
RedScan can **build its own scanning agents**: you describe the mission in plain language, the builder assembles a capability-scoped plan, and execution is supervised by an **approval gate** — the human admin signs off before anything invasive runs.

## Building an agent

```
/agent create
  Agent name: websentinel
  Goal (plain language): audit the web app https://shop.example.com and its code for secrets and injection
```

The builder parses the goal and produces a plan:

```
╭─ 🤖 Agent built ─────────────────────────────────────────────╮
│   Name:         websentinel                                  │
│   Goal:         audit the web app https://… for secrets…     │
│   Capabilities: webscan, sast                                │
│   Steps:        webscan → sast                               │
│   Approval:     inherit (network probes always ask admin)    │
╰──────────────────────────────────────────────────────────────╯
```

How goals map to capabilities:

| Keywords in goal | Capability granted |
|---|---|
| network, port, host, subnet, discover, lan | `recon` |
| web, http, tls, site, certificate, cors | `webscan` |
| code, source, secret, injection, repo | `sast` |
| dependency, package, cve, npm, pip | `depscan` |
| system, hardening, linux, windows, macos, server | `syshard` |
| llm, ai, model, jailbreak, guardrail | `llmsec` |
| cloud, aws, metadata, imds | `cloudcheck` |
| dns, spf, dmarc | `dnssec` |

URLs (`https://…`) and CIDRs (`192.168.1.0/24`) in the goal are extracted as step targets. Agents persist as JSON in `agents/` — copy them between machines, version them in git.

## Running — the approval gate

Every step carries an **action class**:

| Action class | Steps | Standard mode |
|---|---|---|
| `file-read` | sast, depscan, syshard, container | auto-allowed (passive reads) |
| `network-probe` | recon, webscan, llmsec, dnssec, cloudcheck | **asks the admin** |
| `remote-exec` / `credential-use` | reserved | **always asks** |

During `/agent run`:

![The admin approval prompt](images/web-approval.png)

```
[approval] Agent websentinel requests: run webscan (network-probe) — https://shop.example.com. Approve? [y/N]
```

- **y** — the step runs; approval is recorded in the run log.
- **N / Enter** — the step is skipped and marked `denied-by-admin`. Nothing is sent.
- Ctrl+C at the prompt counts as a denial.

Agents **cannot exceed their granted capabilities**: a step whose module isn't in `capabilities` is skipped (`capability not granted`), even if it appears in the plan.

## Approval modes

`/config approvalMode …`

- `strict` — ask for **every** step, including file reads.
- `standard` *(default)* — ask for network probes and anything invasive; passive reads proceed.
- `permissive` — only `remote-exec`/credential steps ask. Fine for labs, not for engagements.

Per-agent override: agents created with `approval.mode` other than `inherit` use their own mode.

## Unattended runs

```bash
redscan --yes --scan code:/srv/app        # auto-approves (CI pipelines)
```

Without `--yes`, non-interactive approval requests default to **deny** — safe by default.

## Run records

Each run appends to the agent's history: per-step status (`ok` / `denied-by-admin` / `error`), duration, summary, findings delta, and which approvals were granted. Inspect with `/agent show <name>`.

## Design notes

- The gate lives in the **executor**, not the agent definition — a hand-edited agent JSON cannot escalate itself past an ask.
- Network-probe asks happen **per step**, so an agent running five probes asks five times; pre-approve selectively by editing `approval.autoApproved` (advanced).
- Combined with `/scope` authorization (which gates *targets*), you get two independent controls: what may be scanned, and what may run.
