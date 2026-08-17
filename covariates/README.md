# Covariates

- [Worldpop high resolution, harmonised annual global geospatial covariates](https://hub.worldpop.org/project/categories?id=14)

> 73 individual gridded datasets addressing topography, climate, nighttime lights, land cover, inland water, infrastructure, protected areas as well as the built-up environment on a global level at a spatial resolution of 3 arc-seconds (approximately 100 metres). Datasets are available as annual time series from 2015 up to and including at least 2020, and as recent as 2023 where source datasets allow.

The R2024 release is published as 28 downloadable products, listed below. Every product is
distributed per country as GeoTIFF at 3 arc-seconds (~100 m at the equator), WGS84
(EPSG:4326), so they align cell-for-cell and can be stacked without resampling.

## Nighttime lights

The covariate we are actually using.

- [Nighttime Lights 2015-2023 (flares/volcanoes filtered)](https://hub.worldpop.org/geodata/listing?id=112): annual average radiance in nW/cm²/sr, as annual layers covering 2015-2023, with gas flares and volcanoes masked out. Derived from the Annual average-masked VNL 2.1/2.2 product of the Earth Observation Group, Payne Institute for Public Policy, Colorado School of Mines ([Elvidge et al. 2021](https://doi.org/10.3390/rs13050922)); WorldPop DOI [10.5258/SOTON/WP00772](https://doi.org/10.5258/SOTON/WP00772). 246 country files, 58 of them in Africa. Filtering matters here: unfiltered flare pixels are extremely bright, static, and unrelated to human settlement, so they would otherwise act as high-leverage outliers in any regression using radiance as a wealth, electrification, or urbanisation proxy.
- [Nighttime Lights 2015-2023](https://hub.worldpop.org/geodata/listing?id=111): the same product without the flare/volcano mask. Prefer the filtered version above unless you specifically need raw radiance.

## Other covariates in the release

Not currently used, grouped by theme:

- Topography: [MERIT Elevation 2007](https://hub.worldpop.org/geodata/listing?id=105), [MERIT Slope 2007](https://hub.worldpop.org/geodata/listing?id=106)
- Climate: [Annual Mean Surface Temperature 2015-2023](https://hub.worldpop.org/geodata/listing?id=109), [Annual Mean Precipitation 2015-2023](https://hub.worldpop.org/geodata/listing?id=110)
- Water: distance to [open-water coastline 2021](https://hub.worldpop.org/geodata/listing?id=107) and [inland water 2021](https://hub.worldpop.org/geodata/listing?id=108)
- Land cover: distance to edges of reclassified ESA-CCI-LC classes, one product per year for [2015](https://hub.worldpop.org/geodata/listing?id=113), [2016](https://hub.worldpop.org/geodata/listing?id=114), [2017](https://hub.worldpop.org/geodata/listing?id=115), [2018](https://hub.worldpop.org/geodata/listing?id=116), [2019](https://hub.worldpop.org/geodata/listing?id=117), [2020](https://hub.worldpop.org/geodata/listing?id=118), [2021](https://hub.worldpop.org/geodata/listing?id=119) and [2022](https://hub.worldpop.org/geodata/listing?id=120)
- Infrastructure (OSM 2023): distance to [major roads](https://hub.worldpop.org/geodata/listing?id=125), [major road intersections](https://hub.worldpop.org/geodata/listing?id=122), [major waterways](https://hub.worldpop.org/geodata/listing?id=124)
- Protected areas: distance to [IUCN strict nature reserve and wilderness area edges 2015-2022](https://hub.worldpop.org/geodata/listing?id=126), distance to [IUCN national parks, monuments etc. 2015-2022](https://hub.worldpop.org/geodata/listing?id=127)
- Built environment: [Built-up Surface 2015-2030](https://hub.worldpop.org/geodata/listing?id=128), [Built-up Volume 2015-2030](https://hub.worldpop.org/geodata/listing?id=129), [Distance to Built-up Surface 2015-2030](https://hub.worldpop.org/geodata/listing?id=130)
- Building patterns: gridded maps from [Google (PIB)](https://hub.worldpop.org/geodata/listing?id=131), [Google (BCB)](https://hub.worldpop.org/geodata/listing?id=132), [Microsoft (PIB)](https://hub.worldpop.org/geodata/listing?id=133), [Microsoft (BCB)](https://hub.worldpop.org/geodata/listing?id=134)

Older Global1-era covariates (OSM 2016 distances, DMSP-OLS 2000-2011 and VIIRS 2012-2016
lights, annual ESA-CCI-LC 2000-2015, SRTM slope/elevation) remain available through the
[REST API](https://hub.worldpop.org/rest/data/covariates) but are superseded by the R2024
products above.

- 