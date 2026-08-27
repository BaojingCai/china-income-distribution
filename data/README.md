# Data

Seven tidy CSVs, all derived from publicly redistributable sources. The notebook reads
only from this directory — no downloads or licensed databases are required.

| File | Contents | Source | Terms |
|---|---|---|---|
| `china_income_gini_nbs_vs_worldbank.csv` | China income Gini, 1990–2020, both series | NBS China; World Bank `SI.POV.GINI` | Public statistics; World Bank CC BY 4.0 |
| `wid_top10_bottom50_ratio.csv` | Top 10% / bottom 50% pre-tax income ratio, 1978–2021 | World Inequality Database | Free use with attribution |
| `wid_income_wealth_shares.csv` | Income and wealth shares by percentile group | World Inequality Database | Free use with attribution |
| `wid_wealth_gini.csv` | Wealth Gini coefficient, 1990–2021 | World Inequality Database | Free use with attribution |
| `nbs_urban_rural_income.csv` | Per-capita disposable income, urban vs rural, 2001–2020 | NBS China | Public statistics |
| `nbs_income_by_quintile.csv` | Per-capita disposable income by quintile, urban and rural | NBS China | Public statistics |
| `oecd_income_gini.csv` | Income Gini for 40 OECD members, latest available year | OECD | Public statistics |

## Not included

Two sources cited in the dissertation are copyrighted publications and are **not**
redistributed here:

- Credit Suisse, *Global Wealth Report 2021*
- China Merchants Bank & Bain, *2021 China Private Wealth Report*

Four extracts originally taken from Statista were also dropped: Statista's terms restrict
redistribution, and the underlying figures come from NBS in any case.

## Notes on the series

- The **WID wealth series is extrapolated backwards before 1996** — values are constant from
  1990 to 1995. The notebook plots wealth from 1995 onward for that reason.
- **NBS and World Bank Gini figures are not interchangeable.** They differ by 4 to 8 points in
  every overlapping year; see section 1 of the notebook.
- China is **not an OECD member**. The international comparison places the NBS figure alongside
  OECD members' own numbers; the definitional caveat above applies to that comparison too.
