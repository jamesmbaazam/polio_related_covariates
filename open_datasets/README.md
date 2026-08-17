# Open datasets

- [The Africa Rapid Response Team Surveillance Dashboard for cVDPV2 surveillance](https://afro-rrt-who.hub.arcgis.com)

> An ArcGIS Hub site run by the WHO Regional Office for Africa (AFRO). The Rapid Response Team (RRT) is a multidisciplinary team of experts in epidemiology, communications, data management, geographic information systems (GIS), logistics, and finance and administration, bringing together partners from the Global Polio Eradication Initiative (GPEI) including WHO, UNICEF, the U.S. Centers for Disease Control and Prevention (CDC), and the Gates Foundation. The site hosts the team's dashboards covering cVDPV2 surveillance, campaign (SIA) monitoring, vaccine management, and outbreak response reporting.

  Each page of the site embeds a single underlying data source, so the links below point at
  those sources directly rather than at the wrapper pages:

  - [Accessibility](https://afro-rrt-who.hub.arcgis.com/datasets/monthly-accessibility-data): the only bulk-downloadable dataset on the site (GeoJSON/CSV/shapefile). A monthly (`STARTDATE`/`ENDDATE`) panel of ADM0/ADM1/ADM2 admin units flagging security-compromised areas where RRT surveillance and SIA interventions take place.
  - [Poliovirus detections](https://afrodim-poliovirus-detections.share.connect.posit.cloud/): AFRO DIM app tracking poliovirus detections across the region; the site's landing page.
  - [Surveillance](https://experience.arcgis.com/experience/5b0e3c63cc2b4383a9a874cee17e52ba/?draft=true&org=WHO): ArcGIS Experience app for AFP and environmental surveillance indicators.
  - [Campaign monitoring](https://afro-rrt-who.hub.arcgis.com/pages/monitoring): roughly 35 Power BI reports covering pre-implementation, implementation, and post-implementation campaign information. Linked at the page level because no single report represents it.
  - [GTS dashboard](https://app.powerbi.com/view?r=eyJrIjoiMDU2OTk1YzctMWNhNC00NDkxLWE2OWItMTVjMmZkOTdjNWNlIiwidCI6ImY2MTBjMGI3LWJkMjQtNGIzOS04MTBiLTNkYzI4MGFmYjU5MCIsImMiOjh9): Power BI report tracking progress against the Global Technical Strategy indicators.
  - [Campaign calendar](https://www.poliooutbreaks.com/dashboard/polio/embeddedCalendar/): scheduled and completed SIAs, served from `poliooutbreaks.com`.
  - [nOPV introduction](https://maps.afro.who.int/portal/apps/experiencebuilder/experience/?id=8a74f506da7a4ba0b68c2a33a934d31f): Experience Builder app tracking nOPV2 rollout and readiness by country.
  - [Vaccine management](https://experience.arcgis.com/experience/db0880f4afdc4f3a94e554981bedda5d/?draft=true): Experience app covering vaccine stock and cold chain.
  - [Surge reports](https://maps.afro.who.int/portal/apps/experiencebuilder/experience/?id=f20dbf69481a4a5aa68d568bcc6cadfa&draft=true): Experience Builder app collecting RRT surge deployment reports.
  - [GPEI coordinators](https://maps.afro.who.int/portal/apps/storymaps/stories/976b0a7c8e144940b8893f7c6fa6c30a?cover=false&play=true&speed=medium): story map of GPEI coordinator placements by country. Reference rather than analysis data.

- [Worldpop open datasets](https://www.worldpop.org/datacatalog/)

  Relevant to polio machine learning or regression modelling:

  - [Population Counts](https://hub.worldpop.org/project/categories?id=3): gridded population estimates, 100 m and 1 km per country and 1 km globally, annually for 2015-2030 (the "Global2" R2025A release). The denominator behind any incidence, coverage, or missed-children rate.
  - [Age and sex structures](https://hub.worldpop.org/project/categories?id=8): the same population grids broken into 5-year age-sex bands, which is what isolates the under-5 population that polio surveillance and SIAs actually target.
  - [Births](https://hub.worldpop.org/project/categories?id=5): estimated live births per 1x1 km cell, built from women of childbearing age and age-specific fertility rates. Proxies the rate at which new susceptibles enter the population — a direct driver of outbreak risk between campaigns.
  - [Population Density](https://hub.worldpop.org/project/categories?id=18): density surfaces derived from the population counts. Standard transmission-intensity predictor and usually better behaved than raw counts as a regression input.
  - [Covariates](https://hub.worldpop.org/project/categories?id=14): the harmonised annual geospatial covariate stack (topography, climate, nighttime lights, land cover, water, infrastructure, protected areas, built environment) at 3 arc-seconds. See [`../covariates/README.md`](../covariates/README.md) for the per-product breakdown.
  - [Degree of Urbanisation](https://hub.worldpop.org/project/categories?id=22): classifies territory along the urban-rural continuum using population size and density thresholds. Useful as a categorical stratifier when urban and rural transmission or campaign performance differ systematically.
  - [Development Indicators](https://hub.worldpop.org/project/categories?id=9): subnational poverty, wealth, and resource-access surfaces. Proxies for the socioeconomic drivers of vaccination coverage where administrative coverage data are unreliable.
  - [Administrative Areas](https://hub.worldpop.org/project/categories?id=17): admin boundary layers matched to the population grids. Needed to aggregate any of the above to the ADM1/ADM2 units that surveillance and campaign data are reported at.
  - [Migration Flows](https://hub.worldpop.org/project/categories?id=11): modelled internal migration flows. Relevant to importation risk and to how susceptibles redistribute between districts.
  - [Global Flight Data](https://hub.worldpop.org/project/categories?id=13): passenger volumes on the global air network, for long-range importation risk between countries.

  Less directly applicable, listed for completeness:

  - [Pregnancies](https://hub.worldpop.org/project/categories?id=6) — same method as Births, which is usually the more direct quantity
  - [Dependency Ratios](https://hub.worldpop.org/project/categories?id=10) — only 2 datasets
  - [Population Weighted Density](https://hub.worldpop.org/project/categories?id=20) — 4 datasets; an alternative density formulation
  - [Global Settlement Growth](https://hub.worldpop.org/project/categories?id=15) — annual built-settlement extents
  - [Future Population](https://hub.worldpop.org/project/categories?id=21) — SSP-consistent projections for 2025-2100 at ~1 km, for scenario work rather than fitting
  - [Urban change](https://hub.worldpop.org/project/categories?id=7) — East and Southeast Asia only, so no African coverage
  - [Dynamic Mapping](https://hub.worldpop.org/project/categories?id=12) — 2 mobile-phone-derived demonstration datasets
  - [Grid-cell surface areas](https://hub.worldpop.org/project/categories?id=16) — helper layer for converting counts to densities
  - [Global Holiday Data](https://hub.worldpop.org/project/categories?id=19) — 5 datasets of national holiday calendars

- [World Bank GDP dataset](https://datacatalog.worldbank.org/search/dataset/0067073/reproducibility-package-for-fine-scale-spatial-disaggregation-of-statistical-data-via-graph-neural-networks)

> Fine-Scale Spatial Disaggregation of GDP data using a Graph Neural Network

- [Google Population Dynamics Foundations (PD-Foundations) Embeddings](https://github.com/google-research/population-dynamics)

> PD-Foundations embeddings are _condensed vector representations_ designed to encapsulate the complex, multidimensional interactions among human behaviors, environmental factors, and local contexts at specific locations. These embeddings capture patterns in aggregated data such as search trends, busyness trends, and environmental conditions (maps, air quality, temperature), providing a rich, location-specific snapshot of how populations engage with their surroundings. Aggregated over space and time, these embeddings ensure privacy while enabling nuanced spatial analysis and prediction for applications ranging from public health to socioeconomic modeling. These features are aggregated at specific spatial resolutions (i.e., postal code, county, etc.) to generate localized, context-aware embeddings that preserve privacy. Embeddings are available for 17+ countries, with more countries coming soon. PD-Foundations embeddings can be applied to a wide range of geospatial prediction tasks, similar to census and socioeconomic statistics. Example use cases include Population Health Outcomes, i.e., Predicting health statistics like disease prevalence or population health risks.

- [Google Open Buildings 2.5D](https://sites.research.google/gr/open-buildings/temporal)

> The Open Buildings 2.5D Temporal Dataset contains annual data spanning eight years (2016-2023) with building presence, fractional building counts, and building heights covering approximately 58 million square kilometers. It was produced using publicly available, low-resolution imagery from the Sentinel-2 satellite mission, which has approximately 5-day revisit times and world-wide coverage. The resulting dataset has an effective spatial resolution of 4 meters, equivalent to what could be achieved by a high-resolution model using a single frame of 4-meter resolution imagery. The Open Buildings 2.5D Temporal Dataset is available across Africa, South Asia, South-East Asia, Latin America and the Caribbean.

- [The Rural Accessibility Map](https://github.com/WorldBank-Transport/ram-backend)

> The Rural Accessibility Map allows you to assess the accessibility of rural populations in relation to critical services. Using the Open Source Routing Machine, calculates travel times from population centers to the nearest POI. This repository contains the main backend of the project with the API, database and file storage.

- [openstreetmap](https://www.openstreetmap.org)
  
> OpenStreetMap is built by a community of mappers that contribute and maintain data about roads, trails, cafés, railway stations, and much more, all over the world.

- [worlda11y](https://github.com/stvno/worlda11y)

> This project aims to create a dataset of actual traveltime from any area of the world to its nearest town. It uses OpenStreetMap and OSRM to calculate the traveltime by car from 6 million randomly distributed points on the globe's landmass and islands to their nearest town.

- [GPEI Polio Information System (PolIS)](https://extranet.who.int/polis/Account/Login)

> The Global Polio Eradication Initiative's surveillance database, holding AFP and confirmed poliovirus case records, under-15 population denominators, stool adequacy indicators, and supplementary immunisation activity counts down to district level. Hosted on the WHO extranet and login-gated, so access must be arranged rather than downloaded.

- [WHO Global Health Observatory](https://apps.who.int/gho/data/)

> WHO's repository of national health indicators. Nodes relevant to polio work include [water, sanitation and hygiene](https://apps.who.int/gho/data/node.main.46?lang=en), [health financing](https://apps.who.int/gho/data/node.main.HEALTHFINANCING), [vaccine-preventable communicable diseases](https://apps.who.int/gho/data/node.main.WHS3_41?lang=en), and [Pol3 immunisation coverage](https://apps.who.int/gho/data/node.main.A831?lang=en). Indicators are national and mostly annual.

- [WHO FluNet](https://www.who.int/tools/flunet)

> Weekly national influenza detection counts reported through the Global Influenza Surveillance and Response System (GISRS), covering all influenza types.

- [World Food Programme climate and vegetation indicators](https://data.humdata.org/dataset/?dataseries_name=WFP+-+Rainfall+Indicators+at+Subnational+Level)

> Dekadal (three times monthly) [rainfall](https://data.humdata.org/dataset/?dataseries_name=WFP+-+Rainfall+Indicators+at+Subnational+Level) and [NDVI](https://data.humdata.org/search?q=NDVI+at+Subnational+Level) indicators at subnational (admin 2) level, each supplied as a current value, a long-term average, and a percentage anomaly. Distributed through the Humanitarian Data Exchange and browsable via the [WFP Climate Explorer](https://dataviz.vam.wfp.org/). Country coverage is uneven.

- [ACLED](https://acleddata.com/data-export-tool/)

> The Armed Conflict Location & Event Data Project: georeferenced, dated records of political violence, demonstrations and civilian targeting, with fatality counts. Aggregable to district-month. Free registration provides an API key; the licence restricts redistribution, so extracts are better fetched by script than committed.

- [UN Inter-agency Group for Child Mortality Estimation (UN IGME)](https://childmortality.org/all-cause-mortality/data/download)

> Harmonised national estimates of infant, neonatal and under-five mortality, published annually with uncertainty intervals.

- [World Bank Open Data](https://data.worldbank.org/)

> National development indicators including [GNI per capita](https://data.worldbank.org/indicator/NY.GNP.PCAP.PP.CD) and GDP in purchasing-power-parity terms, with a public API and bulk CSV downloads.

- [Our World in Data](https://ourworldindata.org/)

> Reprocessed and harmonised public datasets with CSV downloads per chart, including [average monthly surface temperature](https://ourworldindata.org/grapher/average-monthly-surface-temperature) derived from Copernicus ERA5 reanalysis.

- [Google Trends](https://trends.google.com/trends/)

> Relative search interest over time for a given term and region, available down to subnational (admin 1) level. There is no official API, and the returned index is sampled and rescaled per query, so results are not reproducible between pulls without caching a dated snapshot.
