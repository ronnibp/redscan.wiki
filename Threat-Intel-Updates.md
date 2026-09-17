# Threat-Intel Updates (CVEs & Actively-Exploited / 0day)


![Threat intel status in Settings](images/web-settings.png)
RedScan ships with an embedded CVE database so it works fully offline. `/update` layers live intelligence on top and keeps you current with **what's being exploited right now**.

## Sources

| Feed | What it gives you | Cadence |
|---|---|---|
| **CISA KEV** — Known Exploited Vulnerabilities catalog (cisa.gov) | the authoritative list of CVEs **exploited in the wild**, incl. ransomware association | updated by CISA continuously |
| **OSV.dev** | per-package advisory ranges for everything in the embedded DB + your watchlist | live queries |

## Usage

```
/update intel       # sync both feeds now (respects the configured proxy)
/update check       # staleness status: last update, KEV count, OSV entries
/update watch npm:strapi pypi:celery golang.org/x/net
                    # add packages to the tracked set (any ecosystem)
```

CLI: `redscan --update` — chain it before scans in CI: `redscan --update --scan code:. --report`.

Recommended cadence: **daily**, or immediately before any engagement. Intel older than 36h is flagged `stale` by `/update check` (also visible in `/doctor` output conversations).

## How the intel changes scan results

1. **KEV escalation** — during dependency scans, any matched advisory whose CVE is in the KEV catalog is raised to **CRITICAL** with the detail *"CISA KEV: actively exploited in the wild"*, plus the ransomware note when CISA lists one. Remediation is flagged as emergency-priority. This is the closest thing to automatic 0day triage a scanner can do: known-exploited beats theoretical severity.
2. **OSV range sync** — fresh advisory version-ranges are cached to `data/intel/osv-extra.json` (bounded to 2,000 entries) and merged into dependency lookups, marked `[OSV sync]`. This is what took the demo app's dependency findings from 7 to 45 in testing.
3. **Watchlists** — packages you care about (your runtime, your framework) get their advisories refreshed on every `/update intel`.

## Storage & privacy

- Cached under `data/intel/` (`kev.json`, `osv-extra.json`, `watchlist.json`, `meta.json`) — delete the folder to reset.
- Feeds are public government/open-source data; your scan data never leaves the machine (the only outbound calls are the two feed URLs above, routed through your proxy if configured).
- All offline checks keep working when the feeds are unreachable — the embedded DB is the floor, never the ceiling.

## Extending feeds

`src/core/intel.js` is the integration point: `updateIntel()` fetches, `readIntel()` serves the cache. Adding a feed (GitHub GHSA, vendor bulletins) means writing one fetcher that normalizes into either KEV-style CVE ids or `[pm, name, range, severity, cve, summary]` rows — see `Extending-RedScan`.
