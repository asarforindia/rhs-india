# Codebook — Rural Health Statistics of India (harmonised, 2005–2025)

A datasheet for the harmonised RHS dataset: what it contains, how it was built,
what the values mean, and how to use it responsibly. This documentation is open
even while the dataset files are shared on request (see *Access*).

**Version 1.1 · 2026 · Association for Socially Applicable Research (ASAR)**

---

## 1. Overview

| | |
|---|---|
| Indicators | 1,121 canonical indicators at state level; 22 facility indicators at district level |
| Domains | 12 (Demographics, Facilities, Workforce Rural, Workforce Urban, Infrastructure, Tribal, Coverage, Training, Five-Year Plan, FRU, HWC, Other) |
| Geography | 36 current States & Union Territories (38 names in the files, including the two territories merged in 2020); districts for 16 of the 21 years |
| Time | 21 annual rounds, 2005 to 2024-25 |
| Observations | 2,71,381 state-level values (one row per Year × State × Indicator) and 71,815 district-level values |
| Source | Rural Health Statistics annual reports (since 2022-23 titled *Health Dynamics of India*), Ministry of Health & Family Welfare, Government of India |

The Rural Health Statistics (RHS) are the Government of India's annual account
of public-health infrastructure and workforce at the sub-national level —
Sub Centres (SCs), Primary Health Centres (PHCs), Community Health Centres
(CHCs), the health workforce staffing them, building status, and separate
tables for tribal areas. This project compiles 21 years of those reports into
one consistent, analysis-ready dataset.

## 2. Files

| File | Shape | Contents |
|---|---|---|
| `RHS_All_Years_Long.csv` | long | `Year, State, Category, Metric, Value` — the master table |
| `RHS_All_Indicators_By_State.csv` | wide | one row per State, every indicator-year as a column (all 12 thematic tables joined) — the horizontal counterpart of the long table |
| `RHS_Combined_Data_Dictionary.csv` | reference | all 1,121 indicators: code, description, domain, year coverage, raw source names |
| `RHS_per_year_tables.zip` | wide | 21 CSVs, one per year, each State × Indicator as published |
| `RHS_thematic_tables.zip` | wide | 12 domain tables, State × (Indicator-Year), plus a column inventory |
| `district/` | long + wide | district-level facility counts, 2005–2025, with their own dictionary, name crosswalk, reconciliation table and codebook (`district/DISTRICTS_README.md`) |

**Year labels.** A year is the 31 March reference date of the report: `2024` is the
2023-24 report and `2025` is the 2024-25 report.

## 3. How to read an indicator code

Most codes follow the pattern **`[CADRE/FACILITY]_[AREA]_[STATUS]`**.

- **Area:** `_R_` rural · `_U_` urban · `_T_` tribal.
- **Status:** `_R` required (per IPHS norms) · `_S` sanctioned · `_P` in position ·
  `_V` vacant · `_SH` shortfall.
- **Facility counts:** `R_SC`/`P_SC`/`SH_SC` (required / in-position / shortfall
  Sub Centres); `F_SC_R` functional rural SCs (2019+ naming).
- **Building position:** `_GB` government building · `_RB` rented ·
  `_RFP` rent-free panchayat/voluntary · `_BRC` buildings required to be
  constructed · `_BUC` buildings under construction.

Examples: `DOC_PHC_R_P` = doctors in position at rural PHCs; `SC_T_R` = required
Sub Centres in tribal areas; `TSP_CHC_R_SH` = shortfall of total specialists at
rural CHCs. The data dictionary gives a plain-English description for every code.

## 4. Special values — never zeroed

Source markers are preserved exactly as reported and are **not** converted to
zero:

| Marker | Meaning |
|---|---|
| `*` | Surplus — in-position meets or exceeds requirement |
| `**` | Surplus (alternate marker used in some tables) |
| `NA` | Not available — the state did not report the figure |
| `N App` | Not applicable — the facility type does not apply to that state/UT |

In the long-format table these appear as the value or as an absent row (the
long table carries numeric values; a `*`/`NA`/`N App` cell is not emitted as a
numeric observation). A blank is meaningful: it is *not* a zero. `N App` is kept in the long table; `*`,
`**` and `NA` are found only in the per-year tables.

A few indicators are text, not numbers: `POP_COV_*` (population-coverage bands and
the names of the states in each band). Convert `Value` to a number with care.

Where a report prints a sentence in place of a number (for example "Telangana State came
in to being during 2014-15"), the value is `NA`.

**Two numbers printed as one (2010).** For a few states the 2010 report prints one joint
number for rented and rent-free buildings. Both columns are `NA`. The joint numbers are:
Karnataka CHC (tribal areas) 17; Madhya Pradesh SC (tribal areas) 819; Madhya Pradesh PHC (tribal areas) 34; Madhya Pradesh CHC (tribal areas) 36; Maharashtra CHC 56; Maharashtra CHC (tribal areas) 9; Rajasthan SC (tribal areas) 60; Rajasthan PHC (tribal areas) 11; Tripura SC (tribal areas) 148; All India CHC 299.

## 5. Two reporting eras (harmonisation)

The RHS report was redesigned in 2019, changing many column names and adding
Health & Wellness Centre (HWC) tables. This dataset mapped **943 raw column
names → 888 canonical indicators** for 2005–2023 so a single indicator can be followed across
the break:

- **2005–2018 (Era 1):** e.g. `DOC_PHC_S`, `F_SC`.
- **2019–2025 (Era 2):** e.g. `DOC_PHC_R_S`, `F_SC_R`, plus HWC-integrated names.

**2024 and 2025.** The 2023-24 and 2024-25 reports changed several definitions. An
existing code is continued only where the meaning is the same. Otherwise a new code
was created (233 new codes), so a series never mixes two definitions:

- **District hospitals:** `F_DH_SA` counts *standalone* district hospitals only.
  Hospitals linked to a medical college are counted separately (`F_MC_DH` in 2024,
  `F_DH_MC` in 2025). Do not append `F_DH_SA` to `F_DH` (to 2023).
- **Sub-divisional hospitals:** 2025 prints `F_SDH_SA` and `F_SDH_MC` instead of `F_SDH`.
- **Labour rooms and operation theatres** at PHCs are now counted when *functional*
  (`PHC_W_FLR`, `PHC_W_FOT`).
- **148 indicators** of the 2022-23 report are no longer printed (area, population,
  birth and death rates and others). Their series end in 2023.

**2019 facility counts.** The 2019 report prints Sub Centres and PHCs twice: without the
ones upgraded to Health & Wellness Centres (`F_SC_NONHWC_*`, `F_PHC_NONHWC_*`) and with them
(`P_SC_HWCSC`, `P_PHC_HWCPHC`, `PHC_HWCPHC_U_P`, `SC_HWCSC_T_P`, `SC_HWCPHC_T_P`). The totals with
HWCs are also stored as the 2019 value of `F_SC_R`, `F_PHC_R`, `F_PHC_U`, `F_SC_T` and `F_PHC_T`,
because they continue those series. Other 2019 facility tables may leave out HWCs. `F_HWCSC`
in 2019 repeats the HWC-PHC count in the report; use `F_HWC_SC_R` + `F_HWC_SC_U`.

**Series to compare with care**

- `HWF_ANM_SC_PHC_*` counts ANMs at Sub Centres and PHCs together (2005–2019). `HWF_ANM_SC_R_*`
  counts Sub Centres only (from 2008) and `HWF_ANM_PHC_R_*` counts PHCs only (from 2019).
- `ANM_SC_PHC` is the number of vacant ANM posts, not of ANMs.
- `N*_PLAN10_TARGET` and `TPT_*` are Tenth Plan targets, not centres in place.
- `N*_FIVEYEAR_11` in 2008–2011 and `N*_FIVEYEAR_12` in 2013–2016 are counts as on March of the report year, before the plan
  ended. They are end-of-plan counts only from the 2012 and the 2017 report. The 2016 report heads the PHC and CHC
  columns "31st March, 2015", but the numbers are its March 2016 counts.
- Required surgeons, obstetricians, paediatricians and total specialists at CHCs in 2024 and 2025 (`SUR_`, `OBGY_`, `PAED_`,
  `TSP_CHC_*_R`): the report heads these columns "Total Number of CHCs functioning". They hold one specialist of each
  kind per CHC, and four per CHC for the total.
- Staff of district and sub divisional hospitals and medical colleges (`DOC_DH_*`, `PARAMED_*`, `SPE_*`, `SN_*` and similar) are
  filed under the domain Workforce Rural, but they are totals for all areas, not rural figures.
- `PARAMED_DH_*` and `PARAMED_SDH_*` (2014–2023) include staff nurses and ANMs, according to the note in the 2022-23 report.
  Earlier reports print no definition. The 2024 and 2025 codes leave out staff nurses, which are in `SN_*`. In the same way,
  the 2023 table behind `DOC_DH_*` and `DOC_SDH_*` is headed "Doctors and Specialists"; the 2024 and 2025 codes count doctors without specialists.
- `HWF_PHC_U_*`: the 2019–2023 reports say the ANM figures of urban PHCs include the ANMs at Sub Centres under them. The 2024 and
  2025 reports do not print this note, and 2025 lists ANMs at urban Sub Centres separately.
- `NB_DH` and `NB_SDH` (2020, 2021) include hospitals serving as medical colleges. From 2022 these have their own column, so the
  fall in beds to `NB_DH_R_U` and `NB_SDH_R_U` is not real.
- `ANM_L_SC_R_P` is the percent of Sub Centres *with an ANM quarter*, not of all Sub Centres.
- `PHC_W_4BED_R_*` is "4-6 beds" in the 2006–2010 reports and "at least 4 beds" from 2011.
- `TS_ANM_HW` and `TS_LHV_HA` count only schools funded or established by the Government of India.
- Average rural population covered (`AVG_RPC_*`) uses Census 2001 up to 2010, Census 2011 in 2011–2018 and the mid-year estimate of
  the year from 2019. Tables 40–42 of the 2011 report are headed "[2001]", but the numbers use Census 2011. The 2017 report
  prints the 2016 All India averages again in Tables 40–42 (5,377, 32,884 and 1,51,316); its own population and centre
  counts give 5,337, 32,505 and 1,48,248.
- Urban PHCs in 2025: Table 27 prints 6,300 for All India, Table 23 prints 6,525, which is also the sum of the states. The
  dataset uses 6,525.
- `PHC_W_3PLUS_DOC`, `PHC_W_2PLUS_DOC` and `PHC_W_1PLUS_DOC` mean exactly 3, 2 and 1 doctors, in spite of the code.
- Average area and distance (`AVG_RA_*`, `AVG_RD_*`) cover rural centres up to 2022. From 2023 the
  report covers rural and urban centres, stored as `AVG_RA_*_ALL` and `AVG_RD_*_ALL`.
- Community Health Officers: the report takes the 2024 requirement from the 2022-23 report and gives no basis for
  the 2025 one. The fall in shortfall from 49,264 to 12,124 is not a real comparison.
- Buildings required to be constructed (`*_BRC`): the report changes its formula in 2020.
- `CHC_W_AFS_R` (rural CHCs with all four specialists): the 2022-23 report prints 913 for All India, but its states add up to
  540. The same report prints 913 as the number of rural surgeons. Do not use the 2023 national figure. Uttar Pradesh goes
  from 184 in 2023 to 20 in 2024, although its number of each specialist is the same in both years.
- `POT_R` in 2012 is the rural tribal population of Table 49 (8,75,00,780 for All India). Table 11 of the same report prints
  16,87,36,000, but that figure also covers hilly and desert areas.
- `P_R` in 2023 for Punjab is printed as 4.99. The areas in the same row give 95.01 percent rural; 4.99 is the urban share.
- `GDMO_AY_CHC_R_P` goes from 2,971 (2022) to 7,288 (2024), `PHY_CHC_R_P` from 992 (2023) to 1,862 (2024) and
  AYUSH doctors at PHCs from 13,347 to 7,459. The numbers match the report, which gives no reason.

**Data repeated from an earlier year.** Between 2010 and 2014 some states did not send new
data, and the report repeats their older numbers under a footnote mark. The values are kept,
and the files do not flag them. The longest cases: Rajasthan 2013 (nearly all workforce and facility
tables are 2012 data), Gujarat 2014 (mostly 2013 data), West Bengal 2014 tribal workforce (2013 data), Bihar 2013 and
2014 (many tables are 2010 or 2011 data). Check the footnotes of the report before reading a flat line in these years as no change.

## 6. Requirement basis (IPHS)

"Required" figures follow the Indian Public Health Standards (IPHS) population
norms (broadly: one SC per ~3,000–5,000 people, one PHC per ~20,000–30,000, one
CHC per ~80,000–1,20,000, varying by rural/tribal/hilly area). Requirements are
recalculated as census population estimates are updated, so the required counts
step up at census transitions rather than drifting yearly. The 2005 report
prints two requirement tables (1991- and 2001-census basis); this dataset uses
the **2001-census** table for internal consistency with the following years.

**Requirements are worked out differently from the 2023-24 report on**, so 2024–2025 requirements and shortfalls
have their own codes and must not be joined to the earlier series:

- Required SCs, PHCs and CHCs use the plain-area population norm for every state (codes ending
  `_PLAIN`). The 2021-22 and 2022-23 reports print the tribal population of each state in this table and count it at the
  tribal norm (one SC per 3,000 people, PHC per 20,000, CHC per 80,000). From 2023-24 that column is gone. Both new
  reports still print the tribal norm in their text, but their requirement table does not use it, and they give no reason.
  Fewer centres are therefore required, and the shortfall falls even where no centre was added.
- Nurses: 1 → 2 per PHC (`_NORM2`) and 7 → 10 per CHC (`_NORM10`).
- Laboratory technicians: 1 → 2 per CHC (`_NORM2`).

## 7. Boundary and entity changes (tracked explicitly)

- **Andhra Pradesh / Telangana:** Telangana was formed from Andhra Pradesh in
  2014. Rows before 2015 are the **undivided** Andhra Pradesh.
- **Jammu & Kashmir / Ladakh:** reorganised in 2019-20. J&K figures before 2020
  include present-day Ladakh; Ladakh appears separately from 2020.
- **Jammu & Kashmir and Ladakh, birth, death and infant mortality rates 2020 and 2021:** the report
  prints one joint rate for both. The same rate is stored for each; it is not a separate figure for Ladakh.
- **Dadra & Nagar Haveli and Daman & Diu:** one Union Territory since 26 January 2020
  (Act 44 of 2019). The dataset has two rows up to 2019 and one row from 2020. For a longer
  series, add the two earlier rows; do not add rates. The 2020 and 2021 reports still print the two parts
  separately in two places. First Referral Units are added together. Rates cannot be
  added, so they are `NA`. The printed rates are:

| Indicator | D&NH 2020 | D&D 2020 | D&NH 2021 | D&D 2021 |
|---|---|---|---|---|
| `CBR_T` | 22.9 | 19.6 | 21.9 | 18.6 |
| `CBR_R` | 20.1 | 15.8 | 19.3 | 15.2 |
| `CBR_U` | 25.1 | 20.4 | 24.0 | 19.3 |
| `CDR_T` | 3.8 | 4.5 | 3.7 | 4.1 |
| `CDR_R` | 4.6 | 5.5 | 4.4 | 5.9 |
| `CDR_U` | 3.3 | 4.3 | 3.1 | 3.7 |
| `IMR_T` | 13 | 16 | 11 | 17 |
| `IMR_R` | 19 | 19 | 17 | 18 |
| `IMR_U` | 9 | 16 | 8 | 17 |

- The files therefore hold 38 state and UT names, plus All India.

## 8. Provenance and verification

Built PDF-first: the printed report is treated as ground truth.

1. **Source** — 21 annual RHS reports (2005 to 2024-25). The figures of 2015–2019 were checked
   against the Ministry's own Excel files, all other years against the PDF reports. 2012 (a scan),
   2022-23 and 2023-24 have no usable text layer and were read from the page images.
2. **Extraction** — tables parsed per report; OCR artefacts corrected against
   the printed page.
3. **Harmonisation** — raw columns mapped to canonical indicators; state names
   and boundary changes reconciled.
4. **Verification** — 1,300+ automated checks including structural integrity,
   arithmetic identities, cross-year consistency, and **value-by-value
   comparison of headline facility figures against the source tables** (v1.0).
5. **2024 and 2025** — every number (35,483 state-level cells) was read twice by
   independent methods, and every difference was settled by eye on the page image.
   District tables were read the same way (17,611 numbers); all district sums equal
   the printed state totals and the state-level tables.

6. **Full check of every year (December 2026)** — every filled state-level cell of 2005–2023, and
   every district value, was compared with the report again. Each report was read twice, cell by cell, by two
   separate methods, and differences were settled on the page image or in the ministry's workbook.
   The errors found were corrected (section 9), and all years were compared again. Every value in the
   long table was then traced back to its printed cell.

**Errors in the reports themselves** are kept as printed. Known cases in the two new
reports: 2023-24 Table 71 repeats Table 72 for Haryana, Karnataka and Nagaland;
West Bengal's 2023-24 laboratory-technician figures differ between tables; and a few
All India totals differ from the sum of states by 1 or by 1,000.

Each distribution includes a `CHECKSUMS.txt` manifest with the SHA-256 of every
file, so recipients can verify integrity (`shasum -a 256 -c CHECKSUMS.txt`). The
SHA-256 of the distribution archive itself is recorded with each release and in
the access record.

## 9. Changelog

**v1.1 (2026)** — adds two years and the district level.

- **2023-24 and 2024-25 reports** added (years 2024 and 2025): 233 new indicators and
  34,171 new state-level values.
- **District-level facility counts, 2005–2025** added for the 16 years whose district
  table is available (`district/`).
- **2023 rows of two union territories completed.** In v1.0 most 2023 values were missing
  for Andaman & Nicobar Islands (202 values added) and Dadra & Nagar Haveli and Daman &
  Diu (306 added). They were checked by eye against the report.
- **Values of 2005–2023 corrected.** v1.0 had wrong, missing and misplaced numbers in most years. Do not
  use v1.0 any more. Cells changed in the per-year tables:

| Year | Number changed | Number added | Number removed | Symbol or text |
|---|---|---|---|---|
| 2005 | 102 | 62 | 17 | 638 |
| 2006 | 1,044 | 958 | 922 | 735 |
| 2007 | 0 | 70 | 0 | 413 |
| 2008 | 0 | 65 | 0 | 1,063 |
| 2009 | 94 | 55 | 11 | 898 |
| 2010 | 97 | 51 | 22 | 807 |
| 2011 | 98 | 40 | 14 | 888 |
| 2012 | 129 | 158 | 3 | 1,466 |
| 2013 | 104 | 14 | 13 | 1,191 |
| 2014 | 122 | 81 | 13 | 1,253 |
| 2015 | 342 | 142 | 44 | 625 |
| 2016 | 114 | 145 | 2 | 1,324 |
| 2017 | 422 | 146 | 10 | 1,341 |
| 2018 | 106 | 180 | 4 | 1,947 |
| 2019 | 136 | 294 | 13 | 3,263 |
| 2020 | 420 | 80 | 32 | 2,083 |
| 2021 | 304 | 77 | 28 | 325 |
| 2022 | 0 | 0 | 0 | 113 |
| 2023 | 18 | 126 | 0 | 651 |
| **Total** | **3,652** | **2,744** | **1,148** | **21,024** |

  "Symbol or text" is mostly `*`, `**`, `NA` and `N App` marks that v1.0 had left out or replaced. 2006 had
  the most wrong numbers: in several tables the values stood beside the wrong states.
- **Series that joined different things were separated.** ANMs at Sub Centres and PHCs; centres with and
  without toilets; Tenth Plan targets; tribal population estimates of 2019; AYUSH specialists of 2020 and 2022; 2019
  counts without HWCs; 2019 population growth; area and distance from 2023; ANMs living at the Sub Centre in 2019.
  `S_PHC` and `S_PHC_P` of 2019 were the CHC shortfall and are now `SH_CHC` and `SH_CHC_P`.
- **Descriptions corrected** for 266 indicators in the data dictionary.
- The label "D & N Haveli and Daman & Diu" (2020, 2021) now has the same name as in later years.

**v1.0 (2026)** — first public release. Includes three source-corrections made
during verification and confirmed against the original reports:

- **2006** — three consecutive workforce tables (Pharmacists / Lab Technicians /
  Nursing staff) were rotated in an earlier extraction; re-extracted from the
  source PDF (e.g. nursing in-position corrected to 28,930).
- **2015** — every workforce table was shifted one column in an earlier
  extraction; re-extracted from the Ministry spreadsheets (e.g. doctors in
  position corrected to 27,421), and 75 previously-empty tribal workforce
  columns were filled.
- **2022-23** — OCR-damaged state-name cells had dropped several rows from the
  digital annexes; restored via verified alias mapping, including the full
  Nagaland column and a blank-name Chhattisgarh row.

## 10. Known limitations

- **Granularity** — workforce, infrastructure and coverage indicators are state/UT level
  only. The reports print facility counts, and nothing else, by district.
- **Presence, not quality** — a facility counted as functional is not
  necessarily adequately staffed, equipped, or utilised.
- **Reporting gaps** — some state-years are reported "Not Applicable" or "Not
  Available" in the source; these are preserved as such, not imputed.
- **Boundary transitions** — reorganisations (Telangana, Ladakh) may create
  step changes in a state's series independent of real infrastructure change.
- **No imputation** — missing values are left missing throughout.

## 11. Access

The dataset files are shared on request while the collection is prepared for
formal release. Request access via the Explorer or by email
(surajbhor.lkml@gmail.com) with a line on intended use. This documentation, the
indicator dictionary, and the interactive Explorer are openly available.

## 12. License and citation

Licensed **CC BY-NC-ND 4.0** (Attribution-NonCommercial-NoDerivatives). See `LICENSE`.

> Bhor, S., & Zadey, S. (2026). *Rural Health Statistics of India — harmonised
> dataset, 2005–2025* (Version 1.1) [Data set]. Zenodo.
> https://doi.org/10.5281/zenodo.21966745

This is an independent research compilation, not an official publication of the
Ministry of Health & Family Welfare. For policy or academic use, cross-check
figures against the original report of the relevant year.

The DOI above covers all versions of the dataset.

## 13. Acknowledgements

We thank Yash Jawale for valuable feedback on the release of the dashboard.
