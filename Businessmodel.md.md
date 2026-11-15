# Business model, market sizing and engagement projections

*HappyBee · Terra and Luna Analytics · NASA Space Apps Challenge 2026*  
*Prepared: 15 November 2026 · Currency: EUR unless stated otherwise*

[[problem.md]] · [[Business-cases]] · [Live demo](https://happybee.happyhill-b1bb4730.northeurope.azurecontainerapps.io)

> **Status:** proposed commercial model. The demo demonstrates decision support; it does not establish paying customers, commercial bookings, conversion rates or realised revenue. Pricing and adoption below are assumptions to test.

## 1. What customers would pay for

HappyBee helps growers and migratory beekeepers discover, assess and coordinate hive placements using flowering information, environmental evidence and move economics.

| Route | Customer payment | Proposed HappyBee income | Primary value |
|---|---|---|---|
| Pollination service | Grower pays beekeeper | 8% of the completed cash booking | Suitable colonies during the crop's flowering window |
| Nectar and pollen access | Beekeeper pays landowner | 8% of the completed cash booking | An agreed site and forage opportunity |
| Combined-benefit matching package | Participating customer(s) pay HappyBee | Package fee priced at 50% of an agreed comparable pollination-service value | Coordination where both sides benefit |

The combined package follows the pitch concept. Who pays and how the fee is split must be agreed before confirmation. It is not a 50% yield gain or a proven 50% saving. For modelling, the package fee is retained by HappyBee and does not include a provider payout.

The 8% commission and the package fee are **alternative treatments for a booking**. Do not charge or count both in these projections. Honey gifts and other in-kind exchanges are excluded from commission revenue until an explicit monetisation mechanism is agreed.

A €1,000 matching fee must earn its place: it is much higher than the €160 commission on a €2,000 service. The pilot should establish whether customers receive enough additional value to accept it. A lower fee or commission-only model remains possible.

## 2. Booking-level equations

Let:

- n = colonies in a booking;
- p = comparable pollination fee per colony;
- t = commission rate;
- a = package-pricing factor;
- x = share of completed paid bookings sold as combined packages.

$$
V=n\times p
$$

$$
F_{\mathrm{commission}}=Vt,\qquad F_{\mathrm{package}}=Va
$$

$$
\bar F=xF_{\mathrm{package}}+(1-x)F_{\mathrm{commission}}
$$

### Illustrative reference booking

| Input | Value | Evidence status |
|---|---:|---|
| Colonies per booking, n | 50 | Team modelling assumption |
| Comparable fee, p | €40/colony | Pricing hypothesis; **not a verified European average** |
| Comparable service value, V | €2,000 | 50 × €40 |
| Commission, t | 8% | Proposed price |
| Combined package factor, a | 50% | Proposed price |
| Commission income | €160 | €2,000 × 8% |
| Package income | €1,000 | €2,000 × 50% |
| Package share, x | 25% | Adoption/mix assumption |
| Average platform income | **€370/booking** | 25% × €1,000 + 75% × €160 |

USDA's Cost of Pollination programme [6] and crop-specific extension guidance [7] provide examples of how rental costs are reported. They do not substantiate €40 as a Europe-wide price. Obtain local written quotes by crop, colony strength, duration, transport and season.

The simplified forecast values every commission booking at €2,000. Access bookings may be much smaller. A fuller three-route model is:

$$
R=B[x_pF_p+x_rV_rt+x_aV_at],\qquad x_p+x_r+x_a=1
$$

Here p denotes packages, r pollination rentals and a forage access. For example, a 25% package / 50% pollination / 25% access mix, with €1,000 package fees, €2,000 rental values and €200 access values, produces **€334 per booking**, not €370. At 100 / 500 / 1,500 bookings, revenue would be **€33,400 / €167,000 / €501,000**. These are additional assumptions, illustrating why the access share and its price must be measured.

## 3. Market-sizing method

We use a supply-side scenario based on reported hive/colony stocks. It is an order-of-magnitude opportunity model, not a measurement of existing marketplace spending.

$$
B_{\mathrm{potential}}=\frac{H\times e\times k}{n}
$$

$$
M_{\mathrm{fees}}=B_{\mathrm{potential}}\times\bar F
$$

| Variable | Base value | Meaning |
|---|---:|---|
| H | Geography-specific | Reported stock of hives/colonies |
| e | 20% | Assumed share suitable for addressable commercial placements |
| k | 1/year | Assumed monetisable placement per eligible colony each year |
| n | 50 | Colonies in an equivalent booking |
| Average fee | €370 | Proposed 25% package / 75% commission mix |

The 20% eligibility assumption is not an observed migration rate. It must account for practical suitability, commercial participation and demand. One placement/year avoids multiplying the stock by 26 map weeks. Flowering seasonality determines available windows; weeks are not independent bookings.

A colony may make several non-overlapping moves, but increasing k requires evidence on dates, distance, recovery and customer demand. The supply-side estimate must also be capped by verified crop-side demand.

### Demand-side cross-check

$$
P_{\mathrm{demand}}=\sum_{c,w} A_{c,w}\,d_c\,u_{c,w}
$$

$$
B_{\mathrm{feasible}}\leq\frac{\min(Hek,P_{\mathrm{demand}})}{n}
$$

A is crop area flowering in the window, d is appropriate stocking density, and u is the fraction seeking additional managed colonies. Availability must be checked by week and location, not only through an annual minimum. We have not yet assembled a complete crop-demand dataset; the market scenarios below are not demand-validated.

## 4. Source-backed geographic inputs

### Serviceable geography: Hungary, Italy, France and Spain

European Commission January 2026 honey-market presentation, reported 2024 stock, table on PDF page 2 [1]. Figures are published in thousands.

| Country | Reported hives |
|---|---:|
| Hungary | 1,230,000 |
| Italy | 1,812,000 |
| France | 1,792,000 |
| Spain | 2,783,000 |
| **Total** | **7,617,000** |

France's 2024 value is carried forward from 2023 in the Commission table. Rounded source counts should not be presented as exact field inventories.

$$
B_{\mathrm{SAM}}=\frac{7,617,000\times0.20\times1}{50}=30,468
$$

These are equivalent annual booking opportunities under assumptions, not registered customers.

### Broader target geography: EU-27, USA, Brazil, Chile and Peru

| Geography | Stock used | Reference period and definition | Source |
|---|---:|---|---|
| EU-27 | 20,270,000 | Reported 2024 hives; rounded | EC January 2026 presentation [1] |
| USA | 2,810,000 | Colonies on 1 January 2026, operations with five or more colonies; rounded | USDA August 2026 Honey Bee Colonies [2] |
| Brazil | 2,155,140 | Hive boxes in 2017 census establishments; historical | Embrapa synthesis of IBGE census [3] |
| Chile | 1,084,923 | Declared hives, October 2025 administrative records | ODEPA/SAG October 2026 report, p. 7 [4] |
| Peru | 252,329 | Installed hives from CENAGRO, cited by MIDAGRI in 2021; historical | MIDAGRI [5] |
| **Total** | **26,572,392** | Mixed years, coverage and stock definitions | Sum of rows |

The total is an arithmetic sum of heterogeneous data, **not a harmonised 2026 global inventory**. Brazil and Peru need updated comparable counts before investment decisions. EU member countries in SAM are already included in EU-27 and must not be added again.

$$
B_{\mathrm{TAM}}=\frac{26,572,392\times0.20}{50}=106,289.568
$$

Fractional equivalents are allowed in market arithmetic, but actual completed bookings are whole transactions.

## 5. TAM, SAM and SOM: comparable scenarios

TAM describes the selected broader geography, not the entire world. SAM describes the four proposed European countries, conditional on local readiness. SOM is a long-term target of 5% of the modelled SAM, not a validated obtainable share.

| Annual platform-fee scenario | TAM | SAM | SOM: 5% of SAM |
|---|---:|---:|---:|
| Commission only: €160/booking | €17.01M | €4.87M | €243,744 |
| **Proposed mixed model: €370/booking** | **€39.33M** | **€11.27M** | **€563,658** |
| All combined packages: €1,000/booking | €106.29M | €30.47M | €1.52M |

These are fee opportunities before costs and tax effects. They are not GMV, company valuation, profits or forecasts of achieved sales.

### Reconciliation with the pitch slide

The pitch used a broader aggregate of approximately 26.23M hives and the all-package fee:

- TAM: 26.23M × 20% ÷ 50 × €1,000 = **€104.92M**, displayed as €104.9M.
- SAM: 7.617M × 20% ÷ 50 × €1,000 = **€30.468M**, displayed as €30.5M.
- SOM: €30.468M × 5% = **€1.5234M**, displayed as €1.5M.

The updated source table above changes the broader aggregate to 26.572392M. The earlier 26.23M aggregate cannot be fully reconstructed from the slide's country citations alone; it is retained only to explain the slide arithmetic.

For a consistent central case, use the €370 mixed fee for market sizing and the three-year projection. Keep the €1,000 case explicitly labelled **all-package pricing scenario**, rather than implying it is the expected revenue mix.

## 6. Three-year engagement and revenue projection

“Year 1” means the first commercial operating year after validation, not the hackathon year. Every value below is a planning assumption. These are annual totals, not cumulative users.

### Grower/landowner funnel

| Annual measure | Year 1 | Year 2 | Year 3 |
|---|---:|---:|---:|
| Unique relevant prospects reached | 2,500 | 12,500 | 37,500 |
| Registrations: 20% of reach | 500 | 2,500 | 7,500 |
| Activated profiles/parcels: 40% of registrations | 200 | 1,000 | 3,000 |
| Qualified placement requests: 62.5% of activated accounts | 125 | 625 | 1,875 |
| Completed paid bookings: 80% of requests | **100** | **500** | **1,500** |

For simplicity, the table assumes one qualified request per requesting account and one booking per completed request. Bookings split across several beekeepers or repeat placements need explicit reconciliation.

$$
B=Reach\times0.20\times0.40\times0.625\times0.80=Reach\times0.04
$$

This is a required acquisition funnel to support the booking targets, not evidence that 4% of outreach will convert.

### Beekeeper capacity cross-check

| Annual supply measure | Year 1 | Year 2 | Year 3 |
|---|---:|---:|---:|
| Registered beekeepers, assumed | 50 | 250 | 750 |
| Active booking beekeepers: 40%, assumed | 20 | 100 | 300 |
| Eligible colonies per active beekeeper, assumed | 50 | 50 | 50 |
| Sequential placements per active beekeeper, assumed | 5 | 5 | 5 |
| Placement capacity, colony-events | 5,000 | 25,000 | 75,000 |
| Capacity / 50-colony booking | **100** | **500** | **1,500** |

Five sequential placements is an operational ambition requiring field validation. It differs from the conservative one-placement/year national market model and does not increase national market totals here. The active cohort is selected, not representative of all hives.

The supply table leaves no spare capacity. If weather, overlap or cancellations reduce effective slots, recruit additional supply or lower the booking target. Capacity must be validated locally for each flowering week.

### Annual revenue

| Item | Year 1 | Year 2 | Year 3 |
|---|---:|---:|---:|
| Combined packages: 25% of bookings | 25 | 125 | 375 |
| Commission bookings: 75% | 75 | 375 | 1,125 |
| Package fees at €1,000 | €25,000 | €125,000 | €375,000 |
| Commission fees at €160 | €12,000 | €60,000 | €180,000 |
| **Total platform-fee revenue** | **€37,000** | **€185,000** | **€555,000** |
| Colony placement-events | 5,000 | 25,000 | 75,000 |

$$
R_y=B_y[0.25(1,000)+0.75(160)]=370B_y
$$

This reproduces the pitch's €37K / €185K / €555K projection. At unchanged pricing, €1.5234M would require roughly **4,118 bookings/year**, so the slide's €1.5M SOM was not its Year 3 revenue. Under the mixed model the 5% SAM target is approximately **1,523 equivalent bookings/year**; the Year 3 target of 1,500 is close but still ambitious.

Seasonal revenue will be uneven. Do not divide annual bookings into equal monthly sales and assume customers can transact year-round.

## 7. Sensitivity and operating economics

### SAM fee opportunity under alternative eligibility and pricing assumptions

| Eligible share of SAM hives | €160 commission-only | €370 mixed model | €1,000 all-package |
|---|---:|---:|---:|
| 10% | €2.44M | €5.64M | €15.23M |
| 20% | €4.87M | €11.27M | €30.47M |
| 30% | €7.31M | €16.91M | €45.70M |

All rows assume 50 colonies/booking and one monetisable placement/eligible colony/year.

### Revenue sensitivity at Year 3 volume

| Package share | Average platform fee | Revenue at 1,500 bookings |
|---|---:|---:|
| 0% | €160 | €240,000 |
| 10% | €244 | €366,000 |
| 25% | €370 | €555,000 |
| 50% | €580 | €870,000 |

The business is sensitive to willingness to pay for the package. A fivefold increase in bookings also requires fivefold operational capacity unless processes improve.

### Contribution and break-even example

$$
Contribution=B(\bar F-v)-F_{\mathrm{fixed}}
$$

$$
B_{\mathrm{break-even}}=\frac{F_{\mathrm{fixed}}}{\bar F-v}
$$

If variable cost is assumed to be €50/booking and annual fixed costs €100,000, contribution per booking is €320, and break-even is **313 bookings/year** after rounding up. At 100 bookings the result is **−€68,000**; at 500 it is **€60,000**; at 1,500 it is **€380,000**.

These cost values are illustrative placeholders, not budgets or profit forecasts. They require salaries, acquisition, hosting, data processing, customer support, payment fees, disputes, insurance, refunds and applicable taxes to be estimated. The €1,000 package has been treated as platform fee income; adding services or provider payouts would change its margin. Accounting recognition also needs review before formal financial reporting.

For acquisition planning:

$$
CAC=\frac{Acquisition\ spend}{New\ transacting\ customers}
$$

A returning customer is not new. Measure retention by comparable flowering seasons, with separate cohorts for growers and beekeepers. No retention or lifetime-value claim is justified yet.

## 8. Go-to-market and decision gates

| Stage | Action | Evidence required before expansion |
|---|---|---|
| 1. Partner in Hungary | Recruit a local beekeeper organisation and grower group in one accessible cluster | Willing participants, available sites, real flowering and cost information |
| 2. Validate in the field | Check timing and dry-soil warnings against dated observations | Error measures, missing-data records and recommendations users find useful |
| 3. Prove paid matches | Test each payment route, fee and settlement approach | Completed paid placements, positive customer contribution, repeat intent |
| 4. Expand through partners | Enter Italy, then France and Spain | Local model calibration, prices, language, support and sufficient paired supply/demand |

Michigan and Latin America are later discovery cases, not included in the four-country launch plan.

The next pilot should test whether Hungarian users will pay cash for a coordination service where relationships and honey gifts are common [8]. It should also compare the full package against the lower commission fee. Keep sign-ups, completed placements, in-kind placements and revenue as separate measures.

## 9. Sources and assumption register

| Input/claim | Source or owner | Status |
|---|---|---|
| National hive counts | [1]–[5] | Published; different years and definitions |
| Local rental-price benchmarks | [6], [7], plus future local quotes | €40 input remains unvalidated |
| Hungarian forage-access practice | [8] | Survey evidence; not cash demand |
| Eligibility 20%, booking size 50, annual placements 1 | Team scenario | Unvalidated |
| Commission 8%, package factor 50%, package share 25% | Team commercial proposal | Unvalidated |
| 100 / 500 / 1,500 bookings and funnel rates | Team planning scenario | Not traction |
| 5% SOM and illustrative operating costs | Team planning scenario | Not an observed obtainable share or budget |

### Public references

1. European Commission. *Honey market overview*, January 2026. [Official landing page](https://agriculture.ec.europa.eu/farming/animal-products/honey_en) · [Presentation, hive table p. 2](https://agriculture.ec.europa.eu/document/download/c04a9774-5ba3-41f5-b256-08396b2888ec_en?filename=honey-market-overview_en.pdf).
2. USDA NASS. *Honey Bee Colonies*, 3 August 2026, p. 1. [Report](https://esmis.nal.usda.gov/sites/default/release-files/796006/hcny0726.pdf).
3. Embrapa. Landau, *Variação Geográfica da Apicultura*, census synthesis citing IBGE 2017. [Chapter](https://www.alice.cnptia.embrapa.br/bitstream/doc/1122731/1/Cap50-EvolucaoApicultura.pdf) · [IBGE 2017 census results](https://www.ibge.gov.br/estatisticas/economicas/agricultura-e-pecuaria/21814-2017-censo-agropecuario.html?edicao=25757&t=resultados).
4. ODEPA/SAG. *Cifras Apícolas Nacionales desde los registros administrativos del SIPEC*, October 2026. [Official article](https://www.odepa.gob.cl/publicaciones/articulos/cifras-apicolas-nacionales-sipec-2025) · [Report, p. 7 and Table 2](https://bibliotecadigital.odepa.gob.cl/bitstreams/1f285eb9-7faa-41a5-8c41-b9e2cb92e895/download).
5. MIDAGRI (2021). CENAGRO installed-hive counts. [Official release](https://www.gob.pe/institucion/midagri/noticias/492753-midagri-en-peru-existen-mas-de-40-mil-productores-apicolas-que-trabajan-la-miel-de-abeja-en-300-mil-colmenas-a-nivel-nacional). The precise census figure is used instead of the rounded headline.
6. USDA NASS. [Cost of Pollination reports](https://esmis.nal.usda.gov/publication/cost-pollination) · [Honey bee survey programme](https://www.nass.usda.gov/Surveys/Guide_to_NASS_Surveys/Bee_and_Honey/).
7. Michigan State University Extension. [Current honey bee and bumble bee stocking information](https://www.canr.msu.edu/news/current_honey_bee_stocking_information_and_an_introduction_to_commercial_bu).
8. Feketéné Ferenczi et al. (2025). [Hungarian transhumance and forage-access survey](https://www.mdpi.com/2077-0472/15/13/1405), Table 6 and accompanying discussion.

*External sources support the facts attributed to them. They do not endorse HappyBee, its pricing, forecasts or commercial feasibility.*

