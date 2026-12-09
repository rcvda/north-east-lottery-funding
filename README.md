# north-east-lottery-funding

Open data behind RCVDA's **"30 Years of the National Lottery"** North East funding dashboard —
every National Lottery good-cause grant awarded to organisations whose registered region is the
North East of England, 1995–2026, with the population and deflator series needed to express it per
resident and in real terms.

Read live by the [`rcvda-lottery`](https://github.com/rcvda/rcvda-lottery) WordPress plugin over the
jsDelivr CDN, with a bundled fallback in the plugin.

## Contents

`data/north-east-lottery.json` — the full aggregate the dashboard reads:

| Key | What it holds |
| :-- | :-- |
| `themes` | the five good-cause areas (Community/NLCF, Arts, Heritage, Millennium, Sport) |
| `las` | the 12 North East local authorities |
| `recs` | recipient-organisation names |
| `funders` | the 14 distributors (the four NLCF-era names merged into one "all eras") |
| `funderTheme` | the good-cause theme index for each funder |
| `rows` | one row per award: `[laIdx, themeIdx, year, amount, recIdx, funderIdx]` (28,119 awards) |
| `pop` | ONS mid-year population by authority and year, 1995–2025 |
| `factor` | HM Treasury GDP deflators, year → factor to 2025-26 real £ |
| `popYears` | the year span population is available for `[1995, 2025]` |
| `meta` | generation date, region and real-terms base year |

## Sources

- **Grants** — DCMS National Lottery grants database (data.gov.uk), export 26/08/2026, all five Good
  Cause Areas. Awards are attributed by the recipient organisation's **registered region** (not
  application data, not spend by delivery location). Excludes the Olympic Lottery Distributor by
  design. Contains public sector information licensed under the Open Government Licence v3.0.
- **Population** — ONS mid-year estimates by local authority on current boundaries (Nomis), 1995–2025.
- **Real terms** — HM Treasury GDP deflators (June 2026 update), rebased to 2025-26 = 100.

## A one-off historical dataset, not a feed

This is a point-in-time export, not a weekly-rebuilt series — there is no runner. It changes only
when the DCMS data is re-pulled and a new aggregate is committed. jsDelivr caches a branch for up to
~12 hours; to force an out-of-cycle refresh live, purge the file:

```
https://purge.jsdelivr.net/gh/rcvda/north-east-lottery-funding@main/data/north-east-lottery.json
```

## Licence and citation

The aggregated dataset in this repo is released under **CC BY 4.0** (see `LICENSE`); the underlying
DCMS grants data is Open Government Licence v3.0, ONS and HM Treasury data likewise. Please cite as
in `CITATION.cff`: Peter Neal (author, ORCID 0009-0005-8101-5785), RCVDA (publisher).

The CC BY 4.0 licence is derived from the source, not chosen independently: the underlying DCMS,
ONS and HM Treasury data are all Open Government Licence (OGL), which is attribution-only (commercial
use permitted, no share-alike) and expressly compatible with CC BY 4.0. The compiled dataset
therefore reflects its source as CC BY 4.0, with no added NonCommercial or ShareAlike restriction -
the same basis as the sister dataset `tees-valley-vcse-sector`.
