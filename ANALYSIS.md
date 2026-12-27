# San Francisco Urban Intelligence | Analytical Findings

**Independent research and analytics project · Lina**  
**Snapshot:** December 27, 2026 | **Study period:** 2018–2026

[Explore the interactive dashboard](https://life-in-picture-format.github.io/sf-urban-intelligence/)

## Executive summary

This project integrates nine datasets to examine reported police incidents, housing affordability, inflation, household income, unemployment, population and poverty in San Francisco. The full incident download contains 1,094,042 incident-code records and 904,752 distinct incident IDs.

| Indicator | Comparison period | Change |
|---|---|---:|
| Distinct SF incident IDs, excluding Out of SF | 2018–2025 | −38.1% |
| SF incident IDs per 100,000 residents | 2018–2025 | −34.1% |
| Nominal median household income | 2018–2025 | +26.9% |
| Median household income, approximate 2018 dollars | 2018–2025 | +1.9% |
| Typical market rent (derived annual ZORI index) | 2018–2025 | +7.2% |
| Typical market rent (derived ZORI growth) | Nov 2025–Nov 2026 | +25.9% |
| Distinct incident IDs, all districts including Out of SF | Jan 1–Dec 23, 2025 vs. 2026 | −4.8% |

Reported incidents declined substantially while housing and consumer prices increased. The economic and incident indicators did not move uniformly together, and these descriptive associations do not establish causation.

## 1. Reported incident trends

### Complete calendar years: San Francisco, excluding Out of SF

| Year | Distinct incident IDs | IDs per 100,000 residents |
|---:|---:|---:|
| 2018 | 119,262 | 13,557.5 |
| 2019 | 115,655 | 13,160.2 |
| 2020 | 92,400 | 10,558.3 |
| 2021 | 102,924 | 12,610.6 |
| 2022 | 108,483 | 13,339.2 |
| 2023 | 105,760 | 12,946.1 |
| 2024 | 86,304 | 10,512.8 |
| 2025 | 73,861 | 8,941.2 |

The series declined in 2020, rebounded in 2021–2022, then declined through 2025. Both counts and population-normalized counts fell between 2018 and 2025. These are reported incident measures, not individual victimization risk or a complete count of all crimes. Noncriminal incidents and incidents involving nonresidents can be included.

### Matched year-over-year comparison: January 1–December 23

The incident breakdown includes all districts, including Out of SF. The identical calendar cutoff avoids partial-year comparison bias.

| Metric | 2025 | 2026 | Change |
|---|---:|---:|---:|
| Distinct incident IDs | 75,296 | 71,676 | −3,620 (−4.8%) |

Selected categories illustrate divergent trends:

| Category | 2025 | 2026 | YoY |
|---|---:|---:|---:|
| Larceny Theft | 20,023 | 18,406 | −8.1% |
| Malicious Mischief | 5,888 | 4,746 | −19.4% |
| Burglary | 4,484 | 3,491 | −22.1% |
| Motor Vehicle Theft | 4,083 | 3,249 | −20.4% |
| Drug Offense | 5,010 | 7,404 | +47.8% |
| Warrant | 5,026 | 6,282 | +25.0% |
| Traffic Violation Arrest | 773 | 1,243 | +60.8% |

Category counts are distinct within each category and are not additive. Enforcement-dependent categories may reflect reporting practices, enforcement activity, underlying conditions or a combination; the analysis does not establish attribution.

## 2. Cost of living and purchasing power

| Indicator | 2018 | 2025 | Change |
|---|---:|---:|---:|
| Median household income (nominal) | $110,601 | $140,303 | +26.9% |
| Median household income (approximate 2018 dollars) | $110,601 | $112,648 | +1.9% |
| Typical market rent index (2018 = 100) | 100.0 | 107.2 | +7.2% |
| Market rent-to-income indicator | 37.1% | 31.4% | −5.7 percentage points |
| Regional price parity (U.S. = 100) | 122.34 | 116.51 | −5.83 index points |
| Estimated poverty rate | 10.1% | 11.7% | +1.6 percentage points |

Nominal income growth far exceeded inflation-adjusted income growth. The 2025 regional price parity implies the metro area's price level was approximately 16.5% above the national price level. That is a spatial price comparison, not an inflation measure.

In November 2026, the derived ZORI market rent index reached 141.0 (2018 monthly average = 100), increasing 25.9% year-over-year. The annual rent-to-income indicator uses typical market rent and income of all households; it is not observed rent burden or the percentage of renter households with housing cost burdens.

*Data Provided by Zillow Group. Only rounded derived rental indicators are presented in the public dashboard; the raw Zillow series and source CSV are not redistributed in public exports.*

## 3. Exploratory statistical relationships

Pearson correlations compare monthly year-over-year change in distinct SF incident IDs with changes in economic indicators.

| Economic indicator | Pearson r | Matched months (n) |
|---|---:|---:|
| Typical market rent YoY growth | +0.19 | 91 |
| CPI YoY growth | +0.63 | 45 |
| SF unemployment YoY change (percentage points) | −0.75 | 92 |
| U.S. unemployment YoY change (percentage points) | −0.73 | 93 |

The weak positive rent correlation suggests limited contemporaneous linear association. CPI and unemployment relationships are stronger but exploratory. Pandemic-period disruptions, reporting practices, shared time trends, autocorrelation, geographic differences and omitted variables may influence the coefficients. This analysis does not establish statistical significance or causation.

Future work could test lagged changes, examine sensitivity to pandemic disruption, and model other confounders.

## 4. Data quality and methodology

The preliminary extract contained 176,848 records. Comparison to the official source uncovered incomplete coverage. Its apparent +102.7% YoY increase reversed to −4.8% after validation against the full snapshot. The incomplete extract was excluded from published comparisons.

| Validation | Full snapshot |
|---|---:|
| Source records | 1,094,042 |
| Unique Row IDs | 1,094,042 |
| Distinct incident IDs | 904,752 |
| Distinct incident numbers | 780,416 |
| First incident date | 2018-01-01 |
| Last incident date | 2026-12-23 |

- **Source grain:** One incident-code record. Multiple rows can correspond to one incident ID.
- **Default metric:** Count distinct incident IDs within the selected filters and reporting period.
- **Economic scope:** Excludes the Out of SF district; the incident breakdown retains it.
- **Annual grain:** One row per year, 2018–2025. Annual distinct counts are independently computed and cannot be summed from monthly distinct counts.
- **Monthly grain:** One row per month, January 2018–November 2026. December is incomplete and excluded from the economic series.
- **YoY change:** (Current / same period prior year − 1) × 100.
- **Population-normalized measure:** Distinct incident IDs / resident population × 100,000.
- **Real income:** Nominal income × 2018 mean metro CPI / current-year mean metro CPI.
- **Affordability indicator:** Annual average market rent × 12 / median household income × 100.
- **Missing observations:** No imputation. Annual means use available observations; 2025 has 5 CPI and 11 unemployment observations, so annual comparisons are approximate.
- **Correlations:** Pairwise complete observations of YoY changes; unemployment measured in percentage points.
- **Public data:** Aggregate counts only, without individual incident or case identifiers, street addresses or coordinates. Public CSV exports exclude Zillow-derived rental fields.

## 5. Data sources

| Source | Dataset | Geography / frequency |
|---|---|---|
| DataSF / Data.gov | [Police Department Incident Reports: 2018 to Present](https://catalog.data.gov/dataset/police-department-incident-reports-2018-to-present) | Reported incidents; daily |
| BLS via FRED | [CPI (CUURA422SA0)](https://fred.stlouisfed.org/series/CUURA422SA0) | SF metro; every other month |
| Zillow Economic Research | [Zillow Observed Rent Index](https://www.zillow.com/research/data/) | SF city; monthly |
| BLS via FRED | [SF unemployment (CASANF0URN)](https://fred.stlouisfed.org/series/CASANF0URN) | County/city; monthly, NSA |
| BLS via FRED | [US unemployment (UNRATE)](https://fred.stlouisfed.org/series/UNRATE) | National; monthly, SA |
| Census via FRED | [Resident population (CASANF0POP)](https://fred.stlouisfed.org/series/CASANF0POP) | County; annual |
| Census SAIPE via FRED | [Median household income (MHICA06075A052NCEN)](https://fred.stlouisfed.org/series/MHICA06075A052NCEN) | County/city; annual |
| Census SAIPE via FRED | [Poverty rate (PPAACA06075A156NCEN)](https://fred.stlouisfed.org/series/PPAACA06075A156NCEN) | County/city; annual |
| BEA via FRED | [Regional Price Parities (RPPALL41860)](https://fred.stlouisfed.org/series/RPPALL41860) | SF metro; annual |

DataSF incident data are published under Open Data Commons PDDL; see [DataSF Terms of Use](https://data.sf.gov/terms-of-use). Federal datasets are attributed to the originating agency and FRED. Data Provided by Zillow Group; derived rental metrics are displayed with attribution, and raw Zillow series are excluded from downloadable exports. Consult applicable provider terms before redistributing source data.

## Conclusion

The findings illustrate the importance of validating coverage, aligning reporting periods, choosing the correct grain and separating nominal from real economic measures. The project is a descriptive, exploratory analysis and is not an official city report or causal study.
