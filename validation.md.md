# Validation methodology

How we check that the pollination model's bloom and nectar signals match past
ground truth. _How to run the suite is in [`README.md`](https://github.com/gabboraron/NASA_SpaceAppsChallenge2026-Terra_and_Luna_Analytics/blob/main/verification/README.md); gates live in_
_[`thresholds.toml`](https://github.com/gabboraron/NASA_SpaceAppsChallenge2026-Terra_and_Luna_Analytics/blob/main/verification/thresholds.toml)._



The product predicts **when** a crop blooms and **whether** nectar is likely.
We do not use pollen forecast APIs: they cover wind-pollinated allergen taxa,
cannot rewind past seasons, and are themselves model outputs. Instead we compare
the running API's timeline for past demo years with independent measurements:

| Side | Source | Role |
|---|---|---|
| Model | `/parcels` + `/timeline?year=` (POWER GDD, HLS NDYI, SMAP rule) | Onset, peak, `low_nectar`, flight weather |
| Reference | Hive-scale daily weight gains (Mendeley) | Nectar-flow onset, peak, season kg |
| Reference | iNaturalist research-grade weekly counts | Locust peak timing (portable check) |
| Reference | NASA POWER at the hive location | GDD clock and flight-day rule |
| Optional | PEP725 BBCH 60/61 (user-supplied) | Orchard onset |

Gates (S1, S2, S4, B0) were fixed **before** the first run on real model output.
A missing model value yields **INSUFFICIENT**, never a pass.


## Workflow

Validation is a left-to-right pipeline: gather inputs, derive comparable
signals on both sides, run one scenario per question, then judge and write the
report. Years under test default to 2022 and 2024. Timeline weeks start on
1 March; Hive and iNaturalist dates stay on the calendar, so every comparison
is by date.

```mermaid
flowchart LR
  subgraph gather["1 · Gather"]
    direction TB
    api["Pollination API<br/>/parcels + /timeline"]
    hive["Hive scales<br/>SHA-256 pinned"]
    pwr["NASA POWER<br/>hive location"]
    inat["iNaturalist<br/>weekly counts"]
    pep["PEP725 CSV<br/>optional"]
  end

  subgraph derive["2 · Derive signals"]
    direction TB
    msig["Model: bloom share → onset / peak<br/>low_nectar share"]
    hsig["Hives: night weight → daily gain<br/>→ crop flows in calendar windows"]
    wsig["POWER: GDD series<br/>flight-weather days"]
    isig["iNat: in-season peak week"]
    osig["PEP725: BBCH 60/61 onset<br/>or skip → S8 INSUFFICIENT"]
  end

  subgraph compare["3 · Compare by scenario"]
    direction TB
    gated["Gated (fail the run)<br/>S1 onset · S2 shift · S4 peak · B0 vs calendar"]
    info["Reported only<br/>R0 flows · S3 GDD · S5 nectar · S6 flight<br/>S7 iNat · S8 orchards"]
  end

  subgraph judge["4 · Judge"]
    direction TB
    miss{"Model value<br/>present?"}
    miss -->|no| insuff[INSUFFICIENT]
    miss -->|yes| kind{Gated scenario?}
    kind -->|no| reported[REPORTED]
    kind -->|yes| lim{"Within<br/>thresholds.toml?"}
    lim -->|yes| pass[PASS]
    lim -->|no| fail[FAIL]
  end

  subgraph publish["5 · Publish"]
    direction TB
    out[".cache/verification/<br/>report.md + report.csv"]
    code["Exit 0 if no FAIL / ERROR<br/>else exit 1"]
  end

  api --> msig
  hive --> hsig
  pwr --> wsig
  inat --> isig
  pep --> osig

  msig --> gated
  msig --> info
  hsig --> gated
  hsig --> info
  wsig --> info
  isig --> info
  osig --> info

  gated --> miss
  info --> miss
  pass --> out
  fail --> out
  reported --> out
  insuff --> out
  out --> code
```

## What a pass means
Only S1, S2, S4, and B0 can fail the run. Reported scenarios (R0, S3, S5–S8)
inform calibration and never set exit code 1 on their own. Crash → ERROR;
missing model or reference evidence → INSUFFICIENT (never a silent pass).

## Limits
Hive data is two colonies at one apiary; flows are attributed by calendar
window (spring rape can overlap locust); sunflower bloom in the demo timeline
is the grower's declared window; S5 used these hives when tuning the nectar
rule.
