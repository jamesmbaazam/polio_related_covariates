# A collection of covariates and datasets for modelling polio

A catalogue of open datasets and covariates relevant to polio modelling. It records where
each dataset lives, what it covers, and how to get it. It does not hold the data itself.

## Contents

- [`covariates/`](covariates/README.md) — datasets used or considered as model covariates.
  The WorldPop harmonised covariate stack, with nighttime lights documented in detail, plus
  environmental, demographic, health system, conflict, development, co-circulating disease,
  immunisation and search-activity datasets grouped by theme.

- [`open_datasets/`](open_datasets/README.md) — the publishers and portals those datasets
  come from, including WorldPop, the WHO AFRO Rapid Response Team dashboards, the WHO
  Global Health Observatory, the World Food Programme, ACLED, the World Bank, UN IGME and
  Our World in Data.

Not everything listed is openly downloadable — some sources need registration or an
account. Access constraints are noted per entry.

## Contributing

Additions and corrections are welcome — a catalogue is only useful while it stays current.
You can [raise an issue](https://github.com/jamesmbaazam/polio_related_covariates/issues),
open a pull request, or email <james.m.azam@gmail.com>.

If you are sending a pull request:

- Put model covariates in [`covariates/`](covariates/README.md), and the portals or
  publishers they come from in [`open_datasets/`](open_datasets/README.md).
- Follow the surrounding format: a linked name, then a short description covering what the
  dataset holds, its native spatial level, and how often it updates.
- Describe the dataset itself rather than one particular use of it.
- Note any access constraint — registration, a login, or a licence that limits
  redistribution.
- Check the link resolves before opening the pull request.

## Licence

[MIT](LICENSE). This covers the catalogue itself; the datasets it points to carry their
own licences.
