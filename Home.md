![banner](https://github.com/gabboraron/NASA_SpaceAppsChallenge2026-Terra_and_Luna_Analytics/blob/main/documentation/HappyBee%20github%20thumbnail.png)


# [NASA Space Apps Challenge 2026](https://www.spaceappschallenge.org/2026/)-[Terra and Luna Analytics](https://www.spaceappschallenge.org/2026/find-a-team/terra-and-luna-analytics/?tab=project) wiki!

> Here we described our solution in detail. Find the topics in the menu on the side.


***

## The basic idea:
Existing pollen services (CAMS, Google) operate on a coarse grid using models. We refine this by using satellite imagery to determine where the source is located and whether it is currently active, and then use wind data to show where it is moving. This is not a pollen measurement, but an estimate of pollen-source activity and dispersion.

The project is a hyperlocal pollen and flowering map. It combines satellite-based source and phenological data (Dominant Leaf Type, Tree Cover Density, NISAR/Sentinel-1) with a wind-based dispersion model and the CAMS pollen forecast. Users can view the expected pollen density in the vicinity of their location, filtered by species.

### The system
**Direction of relationships:** source × activity × weather → emissions → dispersion → calibration → surface.

**Land Cover Layer (where and how much tree/grass is present):** “Dominant Leaf Type” indicates the broadleaf/coniferous classification, “Tree Cover Density” indicates the amount, and CORINE or WorldCover indicates grassland and cropland. This rarely changes and is updated annually.

**Activity layer (whether plants are currently in bloom):** NISAR or Sentinel-1 radar signals and optical NDVI data indicate the phenological stage. Temperature and accumulated degree days (GDD) influence when the season starts.

**Weather constraints:** Temperature, humidity, precipitation, and wind determine how much pollen is released (more on dry, warm, windy days). Rain washes it away, and wind carries it.

**Dispersal:** Wind direction and speed carry pollen from the source to the recipient.

**Calibration:** The CAMS model and trap data calibrate the heatmap values to actual units (grains/m³). Without them, only a relative index would be available.

**Overlay:** The user’s location, species filters, and time window determine which layers are displayed.