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

# Shopping list

Datasets we intend to pull together for easy use, in the same way as the WorldPop
covariates above. Nothing here has been acquired yet.

The list is taken from Table 11.1 ("Data Sources", pages 24-26) of `../main.pdf`, an MSc
Health Data Science project report that models the non-polio AFP (NPAFP) rate in
Afghanistan, Pakistan, and Nigeria over 2018-2023. It is a record of what that project
used, not a commitment to the same model or the same countries.

[`shopping_list.csv`](shopping_list.csv) is the machine-readable version and the source of
truth: one row per variable, with `theme`, `topic`, `variable`, `role`, `time_range`,
`temporal_resolution`, `spatial_level`, `provider`, `source_url`, `access`, and `status`.
Update `status` there as datasets are acquired.

## By provider

| Provider | Variables | Access | Notes |
| --- | --- | --- | --- |
| [GPEI PolIS](https://extranet.who.int/polis/Account/Login) | 8 | **Restricted** | Login-gated WHO extranet. Supplies the NPAFP outcome, the under-15 population offset, stool adequacy, SIA counts, and the polio-case series the intervals are derived from. |
| [WHO GHO](https://apps.who.int/gho/data/) | 16 | Open | Four separate nodes: [WASH](https://apps.who.int/gho/data/node.main.46?lang=en), [health financing](https://apps.who.int/gho/data/node.main.HEALTHFINANCING), [vaccine-preventable diseases](https://apps.who.int/gho/data/node.main.WHS3_41?lang=en), [Pol3 coverage](https://apps.who.int/gho/data/node.main.A831?lang=en). |
| [World Food Programme](https://data.humdata.org/) | 6 | Open | Rainfall and NDVI at subnational level, via HDX. |
| [ACLED](https://acleddata.com/data-export-tool/) | 2 | **Registration** | Free API key required; licence restricts redistribution, so the raw extract likely cannot be committed here. |
| [World Bank Open Data](https://data.worldbank.org/indicator/NY.GNP.PCAP.PP.CD) | 2 | Open | GNI and GDP per capita, PPP. |
| [UN IGME](https://childmortality.org/all-cause-mortality/data/download) | 1 | Open | Infant mortality rate. |
| [WHO FluNet](https://www.who.int/tools/flunet) | 1 | Open | Influenza detections, weekly. |
| [Our World in Data](https://ourworldindata.org/grapher/average-monthly-surface-temperature) | 1 | Open | Monthly surface temperature, derived from Copernicus ERA5. |
| [Google Trends](https://trends.google.com/trends/) | 1 | **Scraped** | No official API. Values are relative and sampled, so repeated pulls are not reproducible. |

## Acquisition constraints worth knowing before starting

- **PolIS is the load-bearing dependency.** Eight variables, including the outcome and the
  population offset, come from a login-gated WHO system. Without access, most of the polio
  theme cannot be reproduced from open sources.
- **ACLED and Google Trends cannot simply be committed** — one for licence reasons, the
  other because the data are not stable between pulls. Both are better handled as scripted
  fetches with a cached, dated snapshot.
- **Most sources are national, not district-level.** Only the polio, rainfall, NDVI, and
  conflict variables are Admin 2. The thesis disaggregated the rest downward by duplicating
  the national value across districts and months, which manufactures no new information and
  induces strong within-country correlation. Worth an explicit decision rather than
  inheriting it by default.
- **Known coverage gap:** the thesis reports that over half of the rainfall and NDVI data
  points for Pakistan are missing from the WFP source.

## Count discrepancy

The table lists 37 rows. Excluding the NPAFP outcome, the under-15 population offset, and
the polio-case count used only to derive the interval variables leaves 34 predictors, while
the thesis text states 33. The likely cause is the polio-interval variables: the table gives
three (district, province, country) but the prose in section 11.2.1 describes only two
(province, country). The CSV keeps all three, following the table. Confirm against the
thesis before treating 33 as authoritative.