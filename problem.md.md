# The problem: pollination and forage must meet in space and time

*HappyBee · Terra and Luna Analytics · NASA Space Apps Challenge 2026*  
*Evidence reviewed: 15 November 2026*

[Live demo](https://happybee.happyhill-b1bb4730.northeurope.azurecontainerapps.io) · [Project repository](https://github.com/gabboraron/NASA_SpaceAppsChallenge2026-Terra_and_Luna_Analytics) · [[Businessmodel.md]] · [[Business-cases]]

## 1. The decision we help people make

A grower needs suitable pollinating colonies during a short flowering window. A migratory beekeeper needs accessible forage and a placement whose expected return justifies moving and maintaining the hives. The same field can create value for both, but not necessarily at the same price or in the same direction of payment.

HappyBee brings flowering estimates, grower reports, satellite evidence, regional soil conditions and placement economics into one weekly map. The practical question is: **where should these hives be placed this week, and is moving better than staying?**

## 2. Evidence for the problem

| Finding | Source and scope | What it supports—and what it does not |
|---|---|---|
| An estimated 3–5% of global fruit, vegetable and nut production is lost to inadequate pollination | Smith et al. (2022), global modelling study [1] | Pollination deficits matter economically; this is not a measured loss on a HappyBee farm |
| 28–61% of the crop systems studied were pollinator limited, depending on assessment method | Turo et al. (2024): 120 systems, 32 crop species [2] | A coordination problem worth investigating; not proof that 28–61% of all farmers need rented honey bees |
| Studied Iowa colonies lost an average 53% of peak total colony weight by October | Dolezal et al. (2019), agricultural landscapes [3] | Seasonal forage gaps can be severe; not 53% bee mortality or a forecast for Hungary |
| 304 of 565 Hungarian respondents had compensated landowners for bee-pasture access | Feketéné Ferenczi et al. (2025), Table 6 [4] | Existing forage-access exchange, including honey gifts; not a national cash-market share or pollination-rental statistic |
| More than three quarters of leading food-crop types depend to some extent on animal pollination | IPBES (2016) [5] | Broad relevance; not a claim that three quarters of food volume disappears without honey bees |

These findings describe different populations and mechanisms. They must not be added together or treated as HappyBee's demonstrated impact.

### Reproducing the Hungarian percentage

$$
\text{Respondents reporting compensation}=\frac{304}{565}\times100=53.81\%\approx54\%.
$$

The denominator is respondents to that question, not all Hungarian beekeepers. Compensation includes honey gifts. The same paper describes Hungary as lacking a developed paid pollination market [4]. Our first Hungarian opportunity is therefore to test forage coordination and willingness to pay, while exploring paid pollination separately.

## 3. Why existing arrangements can be difficult

- **Timing:** a familiar calendar date may not match this season's flowering.
- **Information:** land availability, hive availability and field conditions sit with different people.
- **Economics:** an attractive flowering field can still be a poor move after transport, labour and the alternative forage opportunity.
- **Uncertainty:** flowering does not directly measure nectar production, colony strength or pollination effectiveness.
- **Local access:** a landowner's permission, safe access, pesticide coordination and habitat constraints still matter.

Personal relationships and experienced beekeepers already solve many placements. HappyBee's value hypothesis is that shared evidence makes those arrangements easier to discover and assess. It is not evidence that existing coordination always fails.

## 4. How NASA data helps

| Input | Role in the current project | Limit |
|---|---|---|
| NASA POWER daily temperatures [6] | Published heat-sum bloom models for apple, sour cherry and black locust | Model estimates require crop and regional validation |
| NASA HLS reflectance [7] | Parcel-level weekly yellowness evidence for sunflower, alongside the declared bloom window | Clouds and vegetation mixtures affect interpretation; reflectance is not a nectar measurement |
| NASA SMAP L4 root-zone soil moisture [8] | Regional dry-soil warning during sunflower bloom | Approximately 9 km grid; a risk heuristic, not a field nectar sensor |
| Grower-declared flowering and field observations | Local context and confirmation | Reports need timestamps and verification |
| Natura 2000 boundaries [9] | Demo blocks hive sites inside protected polygons and warns nearby | A project screening rule, not a statement that every protected site legally prohibits beekeeping |

Global data coverage makes geographic adaptation possible; it does not make local models, prices, crop classifications or ecological rules universally valid. NISAR is experimental in the repository and is not part of the live map's matching evidence [10].

## 5. Equations for estimating the size of a local problem

The formulas below are planning methods. Except for the respondent calculation above, numerical examples are illustrative assumptions, not measured HappyBee outcomes.

### 5.1 Crop-side hive demand

For crop c and flowering period w:

$$
D_{c,w}=A_c\times d_c\times f_{c,w}\times u_c
$$

| Symbol | Unit | Meaning |
|---|---|---|
| A | hectares | Verified area of the crop |
| d | colonies/hectare | Locally advised stocking rate |
| f | proportion | Share of the area flowering in the target window |
| u | proportion | Share requiring additional managed colonies, after existing arrangements |

Crop guidance such as Michigan State University Extension [11] helps frame stocking discussions. Rates must be adapted to colony strength, crop, cultivar, wild pollinators and local advice.

**Example:** 100 ha × 2 colonies/ha × 50% flowering × 40% requiring additional colonies = **40 colony placements**. All four inputs are assumptions.

This estimates placements, not unique hives, growers or bookings. One booking may include many colonies. The same colony cannot fill two overlapping commitments.

### 5.2 Time-overlap gap

$$
G_w=\max(0,D_w-S_w)
$$

S is the number of suitable, available and accessible colonies for that same place and window. National hive totals do not establish a local shortage. A gap remains unmeasured until demand, existing bookings, colony suitability and travel constraints are collected.

### 5.3 Value potentially exposed to a pollination deficit

$$
V_{\mathrm{exposed}}=A\times y\times p\times L
$$

Here y is baseline yield (kg/ha), p is crop price (currency/kg), and L is the locally estimated avoidable fractional loss. For example, 10 ha × 30,000 kg/ha × €0.50/kg × 0.03 = **€4,500**.

The 3% input is hypothetical. Do not substitute the global 3–5% finding directly for a local causal loss estimate. Exposed value is neither platform revenue nor a guaranteed recoverable benefit.

### 5.4 Move-versus-stay economics

$$
\Delta\Pi=(R_{\mathrm{move}}-C_{\mathrm{move}})-(R_{\mathrm{stay}}-C_{\mathrm{stay}})
$$

Revenues may include an agreed pollination payment and estimated honey sales. Incremental costs may include haulage, return collection, labour, access payments, platform fees, feeding and additional visits. Avoid adding sunk costs to only one option.

If the move adds €1,400 revenue and €900 costs relative to staying, its estimated incremental contribution is **€500**. With only €600 additional revenue, it is **−€300**: do not move on those assumptions. Unknown honey output should be shown as a range, not silently filled with an optimistic value.

These are explanatory equations consistent with the project's decision objective; the code and API remain authoritative for the precise implemented calculator [10].

## 6. Intended impact and validation

We aim to improve placement timing, reduce unproductive travel and help growers and beekeepers find suitable counterparts. These are intended outcomes, not measured results.

A pilot should record:

| Measure | How to evaluate |
|---|---|
| Flowering accuracy | Compare estimates with dated field observations; report error in days |
| Match usefulness | Share of recommendations accepted after field checks |
| Completion | Completed placements / qualified placement requests |
| Economic value | Actual contribution after incremental costs, compared with the declared alternative |
| Travel | Actual journey and visit kilometres against the planned baseline |
| Repeat use | Participants completing another placement or returning next season |
| Ecological screening | Excluded or reviewed sites and recorded reasons |

Yield and colony-health benefits require appropriate field evaluation and cannot be inferred from registration numbers. The current demo uses synthetic actors and illustrative parcels [10].

## 7. References

1. Smith et al. (2022). *Pollinator Deficits, Food Consumption, and Consequences for Human Health: A Modeling Study*. Environmental Health Perspectives. [DOI](https://doi.org/10.1289/EHP10947) · [Open article](https://pmc.ncbi.nlm.nih.gov/articles/PMC9749483/).
2. Turo et al. (2024). *Insufficient pollinator visitation often limits yield in crop systems worldwide*. Nature Ecology & Evolution. [Article](https://www.nature.com/articles/s41559-024-02460-2).
3. Dolezal et al. (2019). *Native habitat mitigates feast–famine conditions faced by honey bees in an agricultural landscape*. PNAS. [DOI](https://doi.org/10.1073/pnas.1912801116) · [Open article](https://pmc.ncbi.nlm.nih.gov/articles/PMC6911205/).
4. Feketéné Ferenczi et al. (2025). *The Beekeeping Practice of Transhumance Bee Colonies*. Agriculture 15(13), 1405. See Table 6 and section 3. [Article](https://www.mdpi.com/2077-0472/15/13/1405).
5. IPBES (2016). *Pollinators, pollination and food production: Summary for policymakers*. [Report](https://files.ipbes.net/ipbes-web-prod-public-files/downloads/pdf/ipbes_4_19_annex_ii_spm_pollination_en.pdf).
6. NASA POWER. [Data and API documentation](https://power.larc.nasa.gov/).
7. NASA HLS, LP DAAC. [HLSS30 v2.0](https://www.earthdata.nasa.gov/data/catalog/lpcloud-hlss30-2.0) · [HLSL30 v2.0](https://www.earthdata.nasa.gov/data/catalog/lpcloud-hlsl30-2.0).
8. NASA NSIDC DAAC. [SMAP L4 SPL4SMGP](https://nsidc.org/data/spl4smgp).
9. EEA. [Natura 2000 map service](https://bio.discomap.eea.europa.eu/arcgis/rest/services/ProtectedSites/Natura2000Sites/MapServer).
10. HappyBee. [Current project description and implementation links](https://github.com/gabboraron/NASA_SpaceAppsChallenge2026-Terra_and_Luna_Analytics/blob/main/README.md).
11. Michigan State University Extension. [Current honey bee and bumble bee stocking information](https://www.canr.msu.edu/news/current_honey_bee_stocking_information_and_an_introduction_to_commercial_bu).

