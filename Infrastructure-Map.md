# Infrastructure Map

`/map` (terminal) or **Infrastructure → Build map** (web) renders your network topology from the discovered inventory — internet → gateway → subnets → hosts → services — with each host annotated by its **worst finding severity**.

## Interactive HTML/SVG map

Saved to `reports/infra-map.html` — nodes colored by risk, open ports listed per host. Open it directly from the web console.

![Interactive infrastructure map](images/infra-map.png)

## Terminal ASCII topology

```
☁  INTERNET
   │
   └── 🖧  192.168.1.1  (gateway)
        │
        └── 🗺  127.0.0.0/24  (1 host)
               ├── 💻 workstation-01 (local) (win32) [CRITICAL]
               │     135/msrpc · 445/smb · 631/ipp
```

## What feeds the map

- Hosts discovered by `/scan net` (TCP probe sweep + port scan)
- OS inference from the port signature
- Targets you connected to (`/connect`)
- Web/LLM endpoints scanned
- Per-host risk = highest-severity finding touching that host

A machine-readable model is written to `reports/infra-model.json` for tooling/CI.
