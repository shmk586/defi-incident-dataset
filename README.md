# DeFi Incident Dataset

A continuously updated, structured dataset of **DeFi and crypto security incidents and loss events**: hacks, exploits, drains, rug pulls, custodial failures and related attacks, with loss amounts, attack techniques, affected protocols/chains, source links and editorial quality flags.

- **Records:** 1,800+ (this snapshot: see `data/incidents.json`)
- **Refresh:** daily (automated pipeline)
- **License:** [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/)
- **Versioned releases:** [Zenodo](https://doi.org/10.5281/zenodo.23209336) (concept DOI always resolves to the latest version)

## Files

| File | Contents |
|---|---|
| `data/incidents.json` | Full dataset wrapped in a [schema.org/Dataset](https://schema.org/Dataset) JSON-LD envelope (metadata in top-level keys, records in `data`) |
| `data/incidents.csv` | Flat table, one record per row (13 columns) |

## Fields

| Field | Description |
|---|---|
| `id` | Stable record ID |
| `protocol` | Protocol / entity the incident is about (may be a headline for under-reviewed records) |
| `chain` | Primary chain or "Not specified" |
| `technique` | Attack technique classification (e.g. "Smart-contract vulnerability", "Exploit") |
| `lossUsd` | Reported loss in USD, or empty when not applicable / not reported |
| `lossBasis` | *(JSON only)* How the loss figure is justified: `event` (attributed to this incident), `aggregate`, `market` (market-cap move, not a direct loss), or `unknown`. **Only `event` figures should be summed as losses.** |
| `status` | Editorial status: `review` / `verified` / … |
| `severity` | `high` / `medium` / `low` |
| `confidence` | 0–1 editorial confidence score |
| `firstSeen` / `updatedAt` | ISO-8601 timestamps |
| `summary` | One-paragraph editorial summary |
| `sourceUrls` | Source article URLs |
| `qualityFlags` | *(CSV)* machine-flagged quality notes |

## Live endpoints (always current)

- JSON: <https://defisafetytools.com/incidents.json>
- CSV: <https://defisafetytools.com/incidents.csv>

This repository is a **snapshot** for easy embedding in research notebooks and analysis pipelines; for the freshest data use the live endpoints above.

## Methodology notes

- Records are compiled from public reporting by major crypto outlets; every record carries `sourceUrls`.
- Loss figures are only recorded with an explicit `lossBasis`; summing `lossUsd` across all rows **overstates** total losses — filter on `lossBasis == "event"` first.
- Records with `status: "review"` have not completed editorial verification; `confidence` reflects the strength of the evidence.

## Citation

```
DeFi Safety Tools. (2026). DeFi Incident Dataset [Data set]. Zenodo.
https://doi.org/10.5281/zenodo.23209336
```

## Maintained by

[DeFi Safety Tools](https://defisafetytools.com) — DeFi security tools and incident tracking.
Related: [Guía Cripto Fácil](https://guiacriptofacil.com) (Spanish), [RWA Crypto Watch](https://rwacryptowatch.com).
