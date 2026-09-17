# Extending RedScan

Everything is plain CommonJS Node with zero dependencies — the extension points are deliberately small files.

## Add a SAST rule

Edit `src/data/sast-rules.js`:

```js
{ id: 'SEC-MY-TOKEN', title: 'Hardcoded MyService token', severity: 'HIGH', category: 'secret',
  langs: ['*'],                       // or ['js','py'] — EXT_LANG maps extensions
  re: /mysvc_[0-9a-f]{32}/,           // add ci: true for case-insensitive
  exclude: [/example/],               // optional per-line suppressions
  cwe: 'CWE-798',
  remedy: 'Rotate the token in MyService and read it from the environment.' },
```

Reload the shell — the rule compiles on require (selftest validates every regex). `langs` filters by detected language; a `fileName` regex (instead of `re`) matches paths for artifact rules like `id_rsa` files.

## Add CVEs to the embedded DB

`src/data/vuln-db.js` rows are `[pm, name, range, severity, cve, summary]`:

```js
['npm', 'my-framework', { gte: '2.0.0', lt: '2.4.3' }, 'CRITICAL', 'CVE-2026-12345', 'RCE via deserialized config'],
```

Ranges support `lt`, `lte`, `gte` (semver-ish numeric compare). For bulk/current data prefer `/update` (OSV + KEV sync) — the embedded DB is the offline floor.

## Add a port→service mapping

`src/data/ports.js` → `TOP_PORTS` (id → service name) and `HTTPY` (ports that get banner-grabbed via HTTP).

## Write a module

A module is a file in `src/modules/` that calls `registerModule`:

```js
'use strict';
const { registerModule } = require('../core/engine');

async function run(args, ctx) {
  // ctx.report({title, severity, category, module, target, evidence, detail, remedy, reference})
  // ctx.exec(cmd, {timeout})       → {code, stdout, stderr}  (local OR remote SSH)
  // ctx.onProgress('text …')       → spinner update
  // ctx.config.get('proxy')        → respects global settings
  // ctx.session                    → targets, inventory, findings
  return { summary: 'what happened', findings: [] };
}

registerModule('mymod', {
  description: 'One line for /tools',
  usage: '/scan mymod …',
  actionClass: 'network-probe',   // file-read | network-probe | remote-exec — drives the agent approval gate
  run,
});
```

`ctx.exec` running through the transport means your module **works locally and over SSH for free**; using `../net/httpx` makes it proxy- and mTLS-aware. Register the file at the bottom of `src/core/engine.js`, then add a `/scan` case in `src/shell/commands.js` if you want a first-class command.

## Add an agent capability keyword

`src/agents/builder.js` — extend `CAPABILITY_KEYWORDS` so goal text maps to your new module; add a step in `planFromGoal` with the right `actionClass`.

## Add an intel feed

`src/core/intel.js` — append a fetcher in `updateIntel()` that normalizes to either:

- KEV-style: `{ cveID, title, knownRansomware }` merged into `kev.json`, or
- advisory rows: `[pm, name, range, severity, cve, summary]` appended to `osv-extra.json`.

## Add a report section

`src/report/generator.js` — `buildMarkdown`/`buildHtml`/`buildJson` all read the session; filter findings by `module` or `category` and render (see the LLM posture section for a worked example).

## Theming

`src/ui/theme.js` controls the ANSI palette, severity styles and hex colors used by the HTML report; `src/ui/components.js` has the box/table/spinner primitives.

## Testing your changes

```bash
node bin/aegis.js --selftest     # add checks in src/core/selftest.js
node demo/vuln-app/server.js &   # plant regressions in the demo app
node bin/aegis.js --scan web:http://127.0.0.1:8099 --scan code:demo/vuln-app --report
```
