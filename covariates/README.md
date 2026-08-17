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

# Additional covariates

Candidate covariates for polio modelling, grouped by theme. Each entry names the dataset
and its publisher; the publishers themselves are catalogued in
[`../open_datasets/README.md`](../open_datasets/README.md).

## Polio surveillance

- [Non-polio AFP cases](https://extranet.who.int/polis/Account/Login): count of acute flaccid paralysis cases with a non-polio final diagnosis, reported monthly at district (admin 2) level. Published through GPEI's Polio Information System (PolIS), which is login-gated.
- [Confirmed polio cases](https://extranet.who.int/polis/Account/Login): individual wild and variant poliovirus cases (including VDPV, aVDPV2 and cVDPV2) carrying an event date and x-y coordinates. Also from PolIS.
- [Stool adequacy](https://extranet.who.int/polis/Account/Login): percentage of AFP cases with adequate stool specimens, combining specimen condition and collection timeliness, reported annually at district level. A completeness-of-investigation indicator from PolIS.
- [Supplementary immunisation activities (SIAs)](https://extranet.who.int/polis/Account/Login): count of polio vaccination campaigns, reported annually at province (admin 1) level. From PolIS.

Time since the last confirmed case, at district, province or country level, is not published
as a dataset but is straightforward to derive from the confirmed-case series above.

## Environment

- [Rainfall indicators at subnational level](https://data.humdata.org/dataset/?dataseries_name=WFP+-+Rainfall+Indicators+at+Subnational+Level): dekadal (three times a month) rainfall at admin 2, supplied as a rolling one-month aggregation in mm, a 20-year long-term average, and a percentage anomaly against that average. Published by the World Food Programme via HDX.
- [NDVI at subnational level](https://data.humdata.org/search?q=NDVI+at+Subnational+Level): normalised difference vegetation index on the same dekadal, admin 2 footprint, again as current value, long-term average and percentage anomaly. Also WFP via HDX.
- [Average monthly surface temperature](https://ourworldindata.org/grapher/average-monthly-surface-temperature): national monthly mean surface temperature in degrees Celsius, from Copernicus ERA5 reanalysis reprocessed by Our World in Data.

## Demographic

- [Population under 15](https://extranet.who.int/polis/Account/Login): monthly district-level under-15 population, used as the denominator for AFP rates. From PolIS. [WorldPop age and sex structures](https://hub.worldpop.org/project/categories?id=8) is the open alternative.

## Health system

- [Infant mortality rate](https://childmortality.org/all-cause-mortality/data/download): deaths per 1,000 live births, national and annual, from the UN Inter-agency Group for Child Mortality Estimation. Commonly used as a summary indicator of health system performance.
- [Health financing](https://apps.who.int/gho/data/node.main.HEALTHFINANCING): national annual health expenditure indicators, including current health expenditure as a share of GDP and domestic general government health expenditure as a share of both government expenditure and GDP. WHO Global Health Observatory.

## Conflict

- [Conflict events and fatalities](https://acleddata.com/data-export-tool/): georeferenced counts of political violence and demonstration events, and associated fatalities, aggregable to district-month. From ACLED; free registration is required and the licence restricts redistribution.

## Development

- [Water, sanitation and hygiene](https://apps.who.int/gho/data/node.main.46?lang=en): national annual coverage indicators — population with basic handwashing facilities at home, using at least basic sanitation, practising open defecation, using at least basic drinking water, and using safely managed drinking water, all as percentages. WHO Global Health Observatory.
- [GNI and GDP per capita](https://data.worldbank.org/indicator/NY.GNP.PCAP.PP.CD): purchasing-power-parity income and output per head, national and annual, from World Bank Open Data.

## Co-circulating disease

- [Influenza detections](https://www.who.int/tools/flunet): weekly national counts of influenza detections across all types, from WHO FluNet and the Global Influenza Surveillance and Response System.
- [Vaccine-preventable communicable diseases](https://apps.who.int/gho/data/node.main.WHS3_41?lang=en): national annual case counts for diphtheria, measles, neonatal and total tetanus, pertussis and rubella. WHO Global Health Observatory. Diphtheria and tetanus can themselves present as acute flaccid paralysis.

## Immunisation

- [Pol3 immunisation coverage](https://apps.who.int/gho/data/node.main.A831?lang=en): percentage of one-year-olds who received three doses of polio vaccine, national and annual. WHO Global Health Observatory.

## Search activity

- [Google Trends search interest](https://trends.google.com/trends/): relative interest over time for polio-related search terms, available monthly at province (admin 1) level. There is no official API, and the index is sampled and rescaled per query, so repeated pulls do not reproduce exactly; cache a dated snapshot.

## Notes on coverage and resolution

Only the polio, rainfall, NDVI and conflict datasets above are natively subnational. The
rest are national-annual, so using them alongside district-month data means either
aggregating the outcome upward or duplicating national values downward — the latter adds
no information and induces strong within-country correlation.

The WFP rainfall and NDVI series are known to have substantial gaps in some countries;
check availability for the countries of interest before relying on them.
