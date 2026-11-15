## Technical background

### Sources
- NISAR / Sentinel-1 (Radar data and biomass measurement): Description: cloud-independent measurement. Link:[ NASA ASF DAAC (Alaska Satellite Facility)](https://asf.alaska.edu/)
- NISAR: https://urs.earthdata.nasa.gov/, demo at: https://www.kaggle.com/code/sndorburian/nisar-demo
- Copernicus Sentinel-2 (multispectral data): Description: vegetation indices, like NDVI. Link:[ Copernicus Data Space Ecosystem](https://dataspace.copernicus.eu/)
- NASA Global Precipitation Measurement (GPM) IMERG (meteorological data): Precipitation and humidity data, with wind data. Link:[ NASA GES DISC (GPM)](https://disc.gsfc.nasa.gov/)
- NASA Soil Moisture Active Passive (SMAP) (soil moisture data): Description: on-ground humidity measurement. Link:[ NASA NSIDC (SMAP)](https://nsidc.org/data/smap)
- NASA Worldview / GIBS (visual layers): On-ground images; Link:[ NASA Worldview](https://worldview.earthdata.nasa.gov/)

```mermaid
flowchart TD
    A[Heat map engine] --> H
    D[Sentinel optical data] -->|Spectral calssifier| A
    E[NISAR measurements transformed to RVI values] -->|Biomass model| A
    F[Weather: wind + rain] -->|Direction model| A
    G[Flowering time interval dataset for different plants] -->|timeframe classifier| H(pollen type filter)
    H --> B(UI heatmap)
```  