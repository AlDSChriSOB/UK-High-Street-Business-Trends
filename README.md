# High Street Health | Registered Business Churn

UK business demography, retail context and regional benchmarks. Run `python run.py --test` with Python 3.10+ and open `index.html`. The HTML works offline. `observations.csv` provides the validated metrics and individual source links for Power BI or Tableau.

## Interpretation

Business births and deaths represent enterprises on the IDBR, not premises openings and closures. Retail includes online businesses. The regional table covers all industries, while the national sector table covers UK-wide retail and hospitality separately. Neither tracks individual town centres, vacancies or footfall. 2024 and 2025 national death counts are provisional.

- The 2025 UK retail business birth rate exceeded the death rate by 1.5 percentage points (11.8% minus 10.3%). This does not prove town centres improved.
- The same-year UK all-industry gap was 1.9 percentage points; regional gaps use all industries, not retail only.

## Data and reproducibility

The included values are attributed, manually extracted official facts; no synthetic observations or raw individual records. This is a pinned release snapshot, not a live feed. Rebuilds ingest the snapshot reproducibly, calculate percentage-point gaps from the two published rates and validate uniqueness, units and expected coverage, and include an input SHA-256 identifier in the report. Review the source before changing the snapshot. Publisher material is not redistributed.

- [Official source 1](https://www.ons.gov.uk/businessindustryandtrade/business/activitysizeandlocation/bulletins/businessdemography/2025)

