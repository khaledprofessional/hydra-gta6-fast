# GTA+ — Hydra download source (IAGSoftware)

Hydra Launcher download source for **GTA+** (v1.0.2.1 Xbox Series Recompile + Americas Launcher, 147.4 GB), using the 76 FuckingFast parts. Provider: **IAGSoftware**.

## Add to Hydra

Settings → Download sources → Add source:

```
https://raw.githubusercontent.com/khaledprofessional/hydra-gta6-fast/main/gta-plus.json
```

Or open: `hydralauncher://install-source?urls=https%3A%2F%2Fraw.githubusercontent.com%2Fkhaledprofessional%2Fhydra-gta6-fast%2Fmain%2Fgta-plus.json`

## Contents

`gta-plus.json` — source name `IAGSoftware`, one download titled `GTA+`, 76 `uris` (multi-part, Hydra downloads them as a single job). FuckingFast is natively supported by Hydra, no account or debrid needed.

## Note on matching

Hydra attaches downloads to entries in its Steam/Epic-based catalogue. `GTA+` is not in that catalogue, so the source will register and validate but show no game page until a matching entry exists.

## Files

- `gta-plus.json` — the source
- `links.txt` — the same 76 URLs, one per line, for a download manager
