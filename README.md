<p align="center"><img src="banner.svg" alt="Rural Health Statistics of India data explorer. Map of India coloured by Sub Centre adequacy in 2022-23, with the size of the dataset." width="100%"></p>

# Rural Health Statistics of India: Data Explorer

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21966745.svg)](https://doi.org/10.5281/zenodo.21966745)
[![License: CC BY-NC-ND 4.0](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-nd/4.0/)

An interactive page on India's rural health centres and their staff. It is built from the
Government of India's Rural Health Statistics annual reports, 2005 to 2024-25. Since 2022-23
the report is called Health Dynamics of India.

**Open the explorer:** https://asarforindia.github.io/rhs-india/

## Version 1.1 replaces version 1.0

Version 1.0 had wrong, missing and misplaced numbers in many years. Every number has since been checked
against the government reports again and corrected. If you have version 1.0, please stop using it and ask
for version 1.1. The [codebook](CODEBOOK.md) lists how many values changed in each year (section 9).

Version 1.1 also adds:

- the 2023-24 and 2024-25 reports
- the number of health facilities in each district, for 16 of the 21 years

## About the dataset

- 21 years, 2005 to 2025. A year means 31 March, so 2025 is the 2024-25 report.
- 1,121 indicators under 12 topics, and 2,71,381 state-level values.
- All 36 States and Union Territories. The files have 38 names, because two territories merged in 2020.
- 71,815 district-level values. There is no usable district table for 2006, 2010, 2011, 2013 and 2018.
- Special marks are kept as the reports print them and are never changed to zero: `*` and `**` mean
  surplus, `NA` means not available, and `N App` means not applicable.
- Mistakes in the reports themselves are kept as printed. The main ones are listed in the codebook.

**Take care with 2024 and 2025.** The last two reports work out the required number of Sub Centres, PHCs and
CHCs in a different way and do not say why. Do not compare adequacy or shortfall in these years with earlier
years. The codebook explains this in section 6.

## Getting the data

The dataset is shared on request for non-commercial research. Fill in the
[request form](https://forms.gle/nTs7S2qjqMCrHDpn9) with your details and how you plan to use the data.
We read every request, and if it is approved we email you a download link.

The [codebook](CODEBOOK.md) is open to everyone. It explains the indicator names, the special values,
boundary changes, how the data was checked, and its limits.

## Checking your copy

The version 1.1 file `RHS_dataset_v1.1.zip` has this SHA-256:

```
ffe30ce20d00ca0d915448c97f4d188ff562b5723ad552c22c92e7cb60b7f7c1
```

The zip also contains `CHECKSUMS.txt`, which lists the SHA-256 of the files inside it.

## License

The compiled dataset, documentation and Data Explorer are licensed
[**CC BY-NC-ND 4.0**](https://creativecommons.org/licenses/by-nc-nd/4.0/): credit us, non-commercial use
only, no modified versions. See [`LICENSE`](LICENSE). The figures themselves come from the Ministry of Health
& Family Welfare, Government of India, and this project claims no rights over them.

## How to cite

Plain text:

```
Bhor, S., & Zadey, S. (2026). Rural Health Statistics of India — harmonised dataset, 2005–2025 (Version 1.1) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.21966745
```

BibTeX:

```bibtex
@dataset{bhor_zadey_2026_rhs,
  author    = {Bhor, Suraj and Zadey, Siddhesh},
  title     = {{Rural Health Statistics of India --- harmonised dataset, 2005--2025}},
  year      = {2026},
  version   = {1.1},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.21966745},
  url       = {https://doi.org/10.5281/zenodo.21966745}
}
```

## Acknowledgements

We thank Yash Jawale for valuable feedback on the release of the dashboard.

This is an independent research compilation, not an official publication of the Ministry of Health &
Family Welfare. If you use a figure for policy, check it against the original report of that year.
