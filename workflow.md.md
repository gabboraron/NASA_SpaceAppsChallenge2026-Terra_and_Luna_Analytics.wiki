# Workflow

> How a beekeeper request moves from the browser through the API, engine, and NASA caches, and how seasons, matches, and the move calculator are built. 

```mermaid
flowchart TD
    P[NASA POWER daily temperature] -->|published heat-sum models| B[Estimated bloom window: apple, sour cherry, black locust]
    G[Grower's declared bloom window] --> W
    H[NASA HLS reflectance] -->|NDVI and NDYI per parcel and week| E[Satellite evidence for sunflower]
    S[NASA SMAP root-zone soil moisture] -->|percentile against 2015 to 2024| N[Dry-soil nectar flag, a labelled heuristic]
    B --> W[Weekly timeline per parcel, every value with its provenance]
    E --> W
    N --> W
    W --> M[Matches for a beekeeper: reasons, warnings, missing items]
    X[Natura 2000 sites] -->|block inside, warn nearby| M
    M --> C[Move calculator: contribution after incremental costs]
```

## Purpose and stack

[HappyBee](https://happybee.happyhill-b1bb4730.northeurope.azurecontainerapps.io) is a worldwide-applicable web map *(demo on one pilot region)* that matches migratory beekeepers with orchard, sunflower, and black-locust parcels. It shows weekly bloom state (HLS NDYI, POWER GDD), drought / low-nectar flags (SMAP L4), Natura 2000 blocks, explainable matches, and a move-economics calculator.
Demo seasons: **2022** (drought) vs **2024**, plus a live latest settled season.

| Layer | Tech |
|---|---|
| Frontend | React, Vite, TypeScript, MapLibre, Terra Draw |
| Backend | Python 3.12, FastAPI, pydantic, httpx, shapely/pyproj |
| NASA | POWER, HLS (earthaccess / Planetary Computer), SMAP L4 |
| Runtime | Docker Compose single service, or local uvicorn + Vite |

## System overview

```mermaid
flowchart LR
  subgraph client["Browser"]
    Site["Site.tsx routes"]
    App["App.tsx explorer"]
    ApiClient["api/client.ts"]
    Session["account/session<br/>localStorage only"]
  end

  subgraph runtime["Runtime"]
    Vite["Vite :5173<br/>proxy /api → :8000"]
    Web["pollination.web<br/>Docker :8080→8000"]
    API["pollination.api<br/>contract.py"]
  end

  subgraph engine["Engine"]
    DF["datafiles Catalog"]
    TI["timeline<br/>fetch_inputs → build_timeline"]
    PH["phenology"]
    MT["matching"]
    CA["calculator"]
  end

  subgraph nasa["NASA + cache"]
    POWER["power.py"]
    HLS["hls / hls_pc"]
    SMAP["smap / smap_area"]
    Cache[".cache + nasa-cache.zip"]
  end

  Site --> App
  App --> ApiClient
  App --> Session
  ApiClient --> Vite
  ApiClient --> Web
  Vite --> API
  Web --> API
  API --> DF
  API --> TI
  TI --> PH
  TI --> POWER
  TI --> HLS
  TI --> SMAP
  POWER --> Cache
  HLS --> Cache
  SMAP --> Cache
  API --> MT
  API --> CA
  MT --> TI
```

### Explorer steps

1. **Base layers** — parallel `GET /parcels`, `/natura2000`, `/actors`.
2. **Season** — 2022, 2024, and live latest; deep link `?year=&week=` (default
   week often mid-season sunflower).
3. **Timeline** — `GET /timeline?year=`; poll while `pending` (satellite backfill).
4. **Map** — MapLibre + Terra Draw: parcels, Natura, SMAP cells, HLS imagery,
   buffers, home pin, match ranks.
5. **Time slider** — weeks 1–26 from 1 March; bloom / nectar from parcel weeks.
6. **Layers** — parcels, natura, smap, buffers, beekeepers, imagery, hls.
7. **Draw** — Terra Draw → own parcel → `POST /polygon/timeline` (and
   `/polygon/power`, `/polygon/hls` as needed).
8. **Matches** — with home apiary, `POST /matches?year=&week=` (or GET for a
   synthetic keeper id).
9. **Parcel detail** — bloom, nectar, `Provenance` badge; optional
   `POST /parcels/{id}/verify`, then timeline refetch.
10. **Calculator** — `GET /calculator/defaults` + `POST /calculate`.
11. **Overlays** — `GET /imagery/hls`, `GET /smap/area` (viewport / week driven).

With `VITE_USE_MOCKS=true`, `api/mocks.ts` serves fixtures and the backend is
unused.

## API contract

Routes live in `src/pollination/contract.py` (models in `models.py`). Frontend
types: `frontend/src/api/schema.d.ts` (regenerate from OpenAPI when the contract
changes). Paths below are API-root; in Docker prefix with `/api`.

| Method | Path | Role |
|---|---|---|
| GET | `/health` | Liveness (`api.py`) |
| GET | `/parcels` | Parcel catalog |
| GET | `/natura2000` | Protected areas |
| GET | `/actors` | Synthetic growers / beekeepers |
| GET | `/timeline?year=` | Season weeks + SMAP layer |
| GET | `/matches?beekeeper_id=&year=&week=` | Matches for a synthetic keeper |
| POST | `/matches?year=&week=` | Matches for the signed-in profile |
| GET | `/calculator/defaults` | Default move costs |
| POST | `/calculate` | Move economics |
| POST | `/parcels/{id}/verify` | Simulated field verification |
| POST | `/polygon/power?year=` | Weather at a drawn polygon |
| POST | `/polygon/timeline?year=` | Bloom weeks for a drawn parcel |
| POST | `/polygon/hls` | Latest HLS scene for a polygon |
| GET | `/imagery/hls?year=&week=` | True-color week tiles |
| GET | `/smap/area?...` | Viewport SMAP cells |

### NASA clients

| Module | Product | Role |
|---|---|---|
| `nasa/power.py` | POWER daily (MERRA-2 grid) | Tmax / Tmin / rain / wind |
| `nasa/hls.py` (+ live / PC) | HLS S30/L30 | NDVI / NDYI for sunflower |
| `nasa/hls_pc.py` | Planetary Computer | Week true-color map tiles |
| `nasa/smap.py` (+ live / area) | SMAP L4 | ~9 km root-zone moisture + percentiles |
| `nasa/cache.py` | Disk JSON cache | `get_or_fetch` under `.cache/{power,hls,smap}/` |
| `nasa/failure.py` | Error policy | Miss / failure → `Missing` + reason, never invent |
| `worker.py` | Process pool | Slow HLS off the uvicorn event loop |

Without an Earthdata token the API reads only the cache; a miss becomes
`Missing` with reason (e.g. no token configured).

### Phenology and bloom

| Crop | Method | Driver |
|---|---|---|
| apple | Sigmoid forcing | POWER + `phenology.json` |
| sour cherry | Linear GDD | POWER |
| black locust | Chill days (+ prior autumn) | POWER |
| sunflower | NDYI / declared window | HLS + grower declaration |
| grassland / unknown | Declared or Missing | no heat model |

Evidence order: heat or NDYI model → grower-declared **Reported** 

### Matching

Hard blocks: Natura `inside`, distance over max, colony shortfall, no bloom /
availability overlap. Soft: buffer warning, low nectar, Reported-only bloom.
Internal rank: weighted overlap, inverse distance, provenance confidence
(`ranking.json`). Prefills the calculator via `calculator.prefill`.

### Calculator

Low / base / high scenarios → **contribution** after incremental costs,
**benefit relative to the alternative**, verdict `move` | `do_not_move`. Product
copy must not say “net profit”, use a score/100, or claim yield.

### Drawn parcels

`POST /polygon/*` reuses POWER / HLS / phenology at an arbitrary small polygon.
Own timelines reuse season SMAP cells where present; Natura status comes from
the loaded index.

## Interactive path: week → match → calculate

```mermaid
sequenceDiagram
  participant U as Beekeeper
  participant FE as App / hooks
  participant API as contract.py
  participant Eng as timeline + matching
  participant NASA as POWER / HLS / SMAP cache

  U->>FE: Sign in, open /app, set home
  FE->>API: POST /polygon/timeline
  API->>Eng: parcel_weeks
  Eng->>NASA: POWER (+ season SMAP)
  U->>FE: Choose year and week
  FE->>API: GET /timeline?year=
  API->>Eng: season_inputs → build_timeline
  Eng->>NASA: cache or live fetch
  FE->>API: POST /matches (profile)
  API->>Eng: match week rows + ranking
  Eng-->>FE: ranked MatchCard list
  U->>FE: Plan a move
  FE->>API: POST /calculate
  API-->>FE: CalculatorResult + verdict
```