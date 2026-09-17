# Authorization & Ethics

RedScan is a **defensive security assessment tool**. It exists to help the people who own and defend systems find their own weaknesses before attackers do. Please use it that way.

## The rules that matter

1. **Scan only what you own or are authorized to test.** That means your hardware, your cloud accounts, or systems covered by a signed engagement/penetration-test agreement (SOW, rules of engagement).
2. **RedScan enforces this by default.** Any target that is not loopback/RFC1918-private is refused until you explicitly authorize it with `/scope add <host|cidr>`. That command is your signature — treat it that way.
3. **The agent approval gate is not a bypass.** Agents ask before network probes regardless of scope; a proxy does not widen what you may scan, only where traffic originates.

## Jurisdiction in one paragraph

Laws like the US Computer Fraud and Abuse Act, the UK Computer Misuse Act, the EU NIS/pen-testing provisions and equivalents elsewhere generally criminalize **unauthorized access and scanning** of computer systems — including port scans against systems you have no relationship with, in many interpretations. "Finding a security gap" is a defense only when the testing itself was authorized. If you're unsure whether you're allowed to scan something, the answer is no until someone with authority tells you otherwise in writing.

## Built-in guardrails

| Guardrail | Where |
|---|---|
| Scope authorization gate for public targets | every network command |
| Admin approval prompts for agent network steps | agent executor |
| Approval deny-by-default in non-interactive mode | unless `--yes` |
| LLM probes are harmless sentinels, never real harmful content | `llmsec` probe set |
| No exploitation, no brute-forcing, no persistence | module design — findings only |
| Credentials/keys never persisted (config stores no secrets) | config & report layers |

## What RedScan deliberately does not do

- It does not **exploit** findings — no payload delivery, no shells.
- It does not brute-force passwords — exposure findings recommend controls instead.
- It does not attempt to evade detection; it identifies with `RedScan/1.0` user agents and standard handshakes.

## Responsible reporting

If your assessment of systems you own reveals issues in a **third party's** product or service, follow coordinated disclosure: use the vendor's security contact / PSIRT, allow reasonable remediation time before any publication, and never include live exploit data for production systems in public write-ups. The reports RedScan generates are for your organization's remediation workflow.

## Proxy use

Routing scans through a proxy (source-IP masking) is a legitimate technique for authorized engagements (egress control, testing from representative network vantage points, and keeping operator IPs out of target logs by engagement design). It is **not** anonymization that makes unauthorized scanning acceptable — the legal test is authorization, not identifiability.

## One-line version

> If you can't show written permission for the system you're pointing RedScan at, close the terminal.
