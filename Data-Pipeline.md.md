## Technical background

The logic behind our technical pipeline is straightforward: by combining phenological blooming calendars with an optical vegetation classifier (Sentinel-2/HLS), we can pinpoint exactly where and when target allergenic plants are active. To quantify their actual volume, we estimate structural biomass using NISAR radar data (via the Radar Vegetation Index). However, since radar backscatter is sensitive to water content, we fuse it with antecedent soil moisture and humidity data (NASA SMAP & POWER) to filter out weather-induced artifacts and false positives. 

Ultimately, this tells us whether the vegetation at a specific location and time has accumulated enough biomass to trigger significant pollen emission.

```mermaid
flowchart TD
    A[Heat map engine] --> H
    D[Sentinel optical data] -->|Spectral calssifier| A
    E[NISAR measurements transformed to RVI values] -->|Biomass model| A
    F[Weather: wind + rain] -->|Direction model| A
    G[Flowering time interval dataset for different plants] -->|timeframe classifier| H(pollen type filter)
    H --> B(UI heatmap)
```  