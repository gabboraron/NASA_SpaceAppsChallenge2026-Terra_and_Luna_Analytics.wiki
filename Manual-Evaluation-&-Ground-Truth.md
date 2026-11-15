# Manual Evaluation & Ground Truth

## Overview
To ensure the high reliability of our selected Zones of Interest (AOIs) and to establish a robust baseline for model accuracy, we conducted a rigorous analog visual interpretation. This step was critical to validate the spatial geometry, spectral response, and phenological signatures of the four target type zone of nectar/pollen sources before scaling to automated algorithms.

## Methodology and Agile Screening Note
Due to the strict 48-hour time constraint of this project sprint, a massive volume of multi-temporal satellite imagery had to be rapidly screened, processed, and evaluated.

**Based on the manual validation combining multi-spectral (Sentinel-2) and radar (SAR) reference imagery, our software's model demonstrably performs at an accuracy level aligned with the operational requirements of the use case. The model consistently separates key phenological stages and distinct land-cover classes in full alignment with ground-truth conditions.**

## Natura 2000 Exclusion
<img width="1142" height="768" alt="0_Merged_Natura+Parcels" src="https://github.com/user-attachments/assets/7ba4f5de-3862-4d42-8a9b-1c7602be894d" />
<img width="2400" height="1792" alt="1_Translation" src="https://github.com/user-attachments/assets/367f186e-5010-4578-8b92-b486ba12cdc7" />
<img width="1142" height="768" alt="2_Pure_Parcels" src="https://github.com/user-attachments/assets/2f1769d7-dba3-4ba8-a091-0318c566941d" />
* We masked out designated Natura 2000 protected areas from our working satellite imagery to restrict model validation and land-cover analysis strictly to managed agricultural zones.

## Multi-spectral and phenological validation multi-panel grid
To maximize efficiency, all analog validations and spectral layer renderings were executed directly within the ESA Copernicus Data Space Ecosystem (Browser). Consequently, we deliberately bypassed the time-consuming process of downloading raw data archives to construct standalone tiles and deploy custom geospatial layers in traditional desktop GIS software (e.g., QGIS, ArcGIS). The Copernicus Browser provided the necessary agility and on-the-fly processing power to perform our manual validation at scale without sacrificing scientific accuracy.

<img width="2400" height="1792" alt="4_Multi-Spectral Phenological Validaiton" src="https://github.com/user-attachments/assets/23a07568-88a0-4901-a388-552741da69ac" />

Reproducibility:
1. Open the Open the link.dataspace.copernicus.eu/8tau : This loads the exact Sentinel-2 L2A optical bands, date, and cloud constraints.
2. Download our Target Zones (aka. parcels.geojson) and the nearby natura2000 zone (aka. natura2000.geojson) from our github repository.
/Natura 2000 is a pan-European ecological network of protected areas established to ensure the long-term survival of the European Union's most valuable and threatened species and habitats. Strict compliance with its governing legal frameworks—specifically the EU Birds and Habitats Directives—is mandatory for agricultural and land-use projects to prevent ecological degradation and avoid severe legal or financial penalties./_
-Target zones (parcels.geojson): https://github.com/gabboraron/NASA_SpaceAppsChallenge2026-Terra_and_Luna_Analytics/blob/main/data/parcels.geojson
-natura2000 zone (natura2000.geojson): https://github.com/gabboraron/NASA_SpaceAppsChallenge2026-Terra_and_Luna_Analytics/blob/main/data/natura2000.geojson
3. Drag and drop the parcels.geojson and the natura2000.geojson file directly into your Copernicus Browser window to instantly overlay the exact parcel boundaries (P01–P18 and nearby natura2000).

The following matrix defines our manual visual interpretation keys across the selected parcel categories:

| Sample Category | Optimal Phenological Window | Parcel Shape and Geometry | Spatial Texture (True / False Color) | Spectral Response (CIR / NDVI) |
| :--- | :--- | :--- | :--- | :--- |
| **Orchards**<br>(*P01–P06*) | Peak bloom and early leaf-out<br>(*2026-04-17*) | Regular rectangular or polygonal plantation blocks | **Linear, striped** (rows and tillage alleys) | Moderately bright, banded red (CIR); moderate green NDVI (0.45–0.65) |
| **Arable Land**<br>(*P07–P11*) | Spring vs. autumn crop contrast specific to this geolocation and climate zone<br>(*2026-05-20*) | Large-scale agricultural fields with sharp, straight boundaries | **Homogeneous, smooth** (lacking woody texture or row spacing) | Bimodal: vivid red / dark green (winter crops) or bare brown soil / low NDVI (spring row crops) |
| **Black Locust**<br>(*P12–P15*) | Late leaf-out and flowering surge<br>(*2026-05-20*) | Irregular, broken-line forest patches and narrow shelterbelts | **Closed, uneven**, pale flowering patches | Deep, saturated, slightly mottled red (CIR); high, dark green NDVI (>0.70) |
| **Grassland**<br>(*P16–P18*) | Early spring vegetative onset<br>(*2026-03-16*) | Variable, often semi-natural boundaries | **Fine herbaceous surface** devoid of woody structures | Subdued pinkish-red (CIR); low-to-moderate green NDVI (0.30–0.50) |

P01-P06-A-  Orchards - 2026-04-17 True Color
<img width="1755" height="1136" alt="P01-P06-A-  Orchards - 2026-04-17 True Color" src="https://github.com/user-attachments/assets/6163a2a8-ca22-4c91-a30b-6da957624d00" />
* Exhibits a clear, linear striped texture typical of parallel tree rows and alleys.
* Thick cloud shadows and thin cirrus clouds nearby demonstrate severe optical interference over the landscape.

P01-P06-B-  Orchards - 2026-04-17 False Color
<img width="1755" height="1136" alt="P01-P06-B-  Orchards - 2026-04-17 False Color" src="https://github.com/user-attachments/assets/ccaac740-79d5-460d-9982-471223c59f58" />
* Target Parcel (Yellow): Maintains a clean, uncontaminated mottled red signal indicating healthy phenological activity.
* Red Circle (Degraded Signal): In adjacent areas, cloud shadows completely artificially darken and degrade the vegetation signal.

P01-P06-C-  Orchards - 2026-04-17 NDVI
<img width="1755" height="1136" alt="P01-P06-C-  Orchards - 2026-04-17 NDVI" src="https://github.com/user-attachments/assets/f0c3f063-318a-49c8-8a07-cc3d03ceb671" />
* Target Parcel (Yellow): Shows a valid, stable NDVI response (0.45–0.65) completely free of atmospheric noise.
* Red Circle (False Low NDVI): Shadowed zones suffer an artificial drop in NDVI, proving the critical necessity of integrating SAR/NISAR radar fusion for reliable, all-weather monitoring.

P07-P11-A-  Arable Land - 2026-05-20 True Color
<img width="1755" height="1136" alt="P07-P11-A-  Arable Land - 2026-05-20 True Color" src="https://github.com/user-attachments/assets/408f29a5-a820-4bd3-97ac-5f9a1532d6d5" />
* Target Parcel (Cyan): Exhibits sharp, straight boundaries typical of large-scale agricultural fields.
* Target Parcel (Lime): Shows a homogeneous, smooth surface entirely lacking the woody structures or row spacing seen in orchards.

P07-P11-B- Arable Land - 2026-05-20 False Color
<img width="1755" height="1136" alt="P07-P11-B- Arable Land - 2026-05-20 False Color" src="https://github.com/user-attachments/assets/b2e5809b-29cb-40d7-b60a-ec61a3d5c1cd" />
* Winter Crops (Lime): The target zone displays a vivid, solid red response indicating peak phenological growth of winter crops in late May.
* Spring Crops (Orange): Conversely, adjacent unplanted or recently sown fields present a starkly different, bare brown soil response.

P07-P11-C- Arable Land - 2026-05-20 NDVI
<img width="1755" height="1136" alt="P07-P11-C- Arable Land - 2026-05-20 NDVI" src="https://github.com/user-attachments/assets/52388ea3-bf00-46f3-8359-5c8f1494d934" />
* High NDVI (Lime): The active winter crops show a deep, saturated green, validating a high NDVI response.
* Low NDVI (Orange): The contrasting bare fields yield very low NDVI values, perfectly demonstrating the bimodal nature of arable land during this specific spring phenological window.

P12-P15-A-  Black Locust - 2026-05-20 True Color
<img width="1318" height="853" alt="P12-P15-A-  Black Locust - 2026-05-20 True Color" src="https://github.com/user-attachments/assets/68cc068a-9a58-4a13-a8a0-4dd2abb04ecd" />
* The target parcels are characterized by irregular, broken-line forest patches and narrow shelterbelts, contrasting sharply with the structured geometry of surrounding agricultural fields.
* The canopy appears closed and uneven, featuring distinct pale flowering patches indicative of the peak bloom period.

P12-P15-B-  Black Locust - 2026-05-20 False Color
<img width="720" height="466" alt="P12-P15-B-  Black Locust - 2026-05-20 False Color" src="https://github.com/user-attachments/assets/05c0e058-4959-4a84-9d54-e5e9ec4c64b9" />

P12-P15-C-  Black Locust - 2026-05-20 NDVI
<img width="718" height="468" alt="P12-P15-C-  Black Locust - 2026-05-20 NDVI" src="https://github.com/user-attachments/assets/1982ab01-39ed-4023-8b9e-e279f03941d5" />

## The Strategic Selection of P01–P06 and the Case for Active Sensors (SAR/NISAR)
For the Orchard target zones (P01–P06), the data was deliberately selected and visually verified to ensure that the True Color, False Color (CIR), and NDVI values within the specific parcel boundaries remain completely uncontaminated by atmospheric interference, providing true Bottom-of-Atmosphere (BOA) surface reflectance. However, the thin cloud cover visible in the broader surrounding area was intentionally kept in the scene to illustrate a critical vulnerability of optical remote sensing: the inherent danger of mosaic clustering and temporal NDVI averaging under partial or cirrus cloud conditions. Relying solely on optical mosaics in such areas would artificially degrade the vegetation signal and lead to false phenological classifications. This specific atmospheric limitation unequivocally demonstrates the necessity of integrating active sensor data, namely Sentinel-1 SAR and the newly operational NISAR. While NISAR's data archive is currently in its early stages with limited historical depth, its initial acquisitions are already proving highly valuable for structural observation. As this dataset expands, this multi-sensor microwave fusion represents a major future breakthrough, ensuring continuous, reliable canopy monitoring and uncompromised time-series analysis regardless of spring weather anomalies.

## Overcoming Cloud Shadow with Synthetic Aperture Radar (SAR)
To demonstrate why optical data alone is insufficient and must be fused with active microwave sensors (SAR/NISAR), we evaluated the exact same target zones using Sentinel-1 C-band radar on the identical date (2026-04-17).
_(By comparing these SAR images with the previously evaluated NDVI layer, the critical advantage of radar becomes visually indisputable.)_

Reproducibility:
1. Open the Open the link.dataspace.copernicus.eu/xu3m
2. Download our Target Zones (aka. parcels.geojson) and the nearby natura2000 zone (aka. natura2000.geojson) from our github repository.
/Natura 2000 is a pan-European ecological network of protected areas established to ensure the long-term survival of the European Union's most valuable and threatened species and habitats. Strict compliance with its governing legal frameworks—specifically the EU Birds and Habitats Directives—is mandatory for agricultural and land-use projects to prevent ecological degradation and avoid severe legal or financial penalties./_
-Target zones (parcels.geojson): https://github.com/gabboraron/NASA_SpaceAppsChallenge2026-Terra_and_Luna_Analytics/blob/main/data/parcels.geojson
-natura2000 zone (natura2000.geojson): https://github.com/gabboraron/NASA_SpaceAppsChallenge2026-Terra_and_Luna_Analytics/blob/main/data/natura2000.geojson
3. Drag and drop the parcels.geojson and the natura2000.geojson file directly into your Copernicus Browser window to instantly overlay the exact parcel boundaries (P01–P18 and nearby natura2000).


Sentinel-1 IW VV+VH (RGB Ratio)
<img width="1319" height="852" alt="P01-P06- Orchards - 2026-04-17 SAR RGB Ratio" src="https://github.com/user-attachments/assets/5c8d1b97-cdb7-4b75-aec5-7457bc66f3b4" />
<img width="1319" height="852" alt="P01-P06- Orchards - B - 2026-04-17 SAR RGB Ratio" src="https://github.com/user-attachments/assets/8f20c75d-0135-4ef8-a451-09e578d4bd3d" />
**Target Parcels (Orange Outlines): The structural geometry of the orchards is perfectly maintained. The radar pulse penetrates the thin cirrus clouds, completely ignoring the atmospheric interference that degraded the optical response.**
**Cloud-Covered Zone (Green Dashed Circle): While the optical NDVI image showed a massive, artificial "black hole" (False low NDVI) in the center of the scene due to thick cloud shadow, the SAR composite reveals the uninterrupted structural backscatter of the landscape below.**

Sentinel-1 IW VV+VH (VH Decibel gamma0)
<img width="2576" height="1664" alt="P01-P06- Orchards - 2026-04-17 SAR VH Decibel" src="https://github.com/user-attachments/assets/0cc462a3-d1d3-4a35-be2b-38a77a8ea010" />
* This specifically illustrates that in the exact region where optical sensors (Sentinel-2) suffered severe data loss and artificial darkening due to thick cloud shadows, the Sentinel-1 radar signal remains completely unaffected.
