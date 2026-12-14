# GTA 6 — Hydra download source (IAGSoftware)

Hydra Launcher download source. Source name: **IAGSoftware**. Download option: **GTA 6** (v1.0.2.1 Xbox Series Recompile + Americas Launcher, 147.4 GB), 76 FuckingFast parts. Part filenames: `GTA_6_Xbox_Recompile_--_IAGSoftware_--_.partNN.rar`.

## Add to Hydra

Settings → Download sources → Add source:

```
https://raw.githubusercontent.com/khaledprofessional/hydra-gta6-fast/main/gta6.json
```

Or open: `hydralauncher://install-source?urls=https%3A%2F%2Fraw.githubusercontent.com%2Fkhaledprofessional%2Fhydra-gta6-fast%2Fmain%2Fgta6.json`

## Contents

- `gta6.json` — the source (`name: IAGSoftware`, download `title: GTA 6`, 76 `uris`, multi-part → Hydra downloads as a single job; FuckingFast needs no account or debrid)
- `links.txt` — the same 76 URLs, one per line, for a download manager

## Note on matching

Hydra matches the download `title` against its Steam/Epic-based catalogue. `GTA 6` is not in that catalogue, so the source registers and validates but shows no game page until a matching entry exists.

## Earlier paths

`fast.json` and `gta-plus.json` are retired — raw.githubusercontent.com and Hydra's API cache by URL, so each rename got a new path.
