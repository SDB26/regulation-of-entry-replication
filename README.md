# The Regulation of Entry Revisited: A Replication and Extension of Djankov et al. (2002)

## Overview

This repository contains a small empirical project in Python. It revisits the main cross-country findings of Djankov, La Porta, Lopez-de-Silanes and Shleifer (2002), "The Regulation of Entry", using more recent data. The project rebuilds the paper's empirical logic, not its original 1999 dataset:

1. **2017 cross-section (170 countries).** Entry regulation (procedures, time and cost of starting a business) is related to income per capita, control of corruption and democracy. All regressions are OLS with HC3 heteroskedasticity-robust standard errors, with region fixed effects as a robustness check.
2. **2010–2017 panel extension (1,305 country-years).** Pooled OLS with year fixed effects is compared with a model using both country and year fixed effects. Standard errors are clustered by country. The panel also decomposes the variation in entry regulation into between-country and within-country parts.
3. **Appendix robustness check.** For economies where Doing Business measures two cities, the country-level composite observation is replaced by the largest-city observation.

The project was carried out at Bocconi University as an independent, additional in-depth project under the supervision of Prof. Carlo Devillanova. The full write-up is in `report.pdf`.

## Why this was challenging and how I dealt with it

- **Constructing a consistent unit of observation.** For the largest economies, Doing Business reports separate city rows: one city at first, and two from 2015. These sit alongside a country-level composite row. I kept the composite row to obtain one observation per country-year. In the appendix I re-estimated the cross-section using the largest-city row instead, and the main coefficients barely change.
- **Merging four sources with inconsistent identifiers.** Doing Business, World Bank GDP, WGI and V-Dem use different country codes and coverage. I built a standardized merge key, explicitly checked unmatched codes (for example Kosovo and Taiwan), and reported the observations lost at each step, rather than letting merges silently drop countries.
- **Data problems before taking logs.** Slovenia's 2017 entry cost is exactly zero, so its log is undefined. I defined log cost only for positive values and reported a positive-cost sample alongside the full one, so that the change in N is visible.
- **Separating correlation patterns from within-country evidence.** The cross-sectional results could reflect persistent country characteristics. I extended the analysis to a 2010–2017 panel, decomposed the variation into between- and within-country parts, and compared pooled OLS with country and year fixed-effects models, clustering standard errors by country. The democracy–regulation association disappears once country fixed effects are included. I interpret this as evidence that it is driven by persistent cross-country differences, given that entry regulation varies little within countries.

## Main findings

- Richer countries regulate entry less. In a regression of log procedures on log GDP per capita the coefficient is −0.092 (s.e. 0.027), and the gradient is steepest for official entry cost.
- Heavier entry regulation is associated with worse control of corruption, which is consistent with the "tollbooth" view. Controlling for log GDP per capita, the coefficient on log procedures is −0.52 (s.e. 0.10). With region fixed effects it is −0.44.
- Democracy is negatively associated with entry regulation in the cross-section (−0.50, s.e. 0.18). With region fixed effects this falls to −0.35 and is significant only at the 10% level.
- In the panel, the democracy coefficient is −0.43 (s.e. 0.14) under pooled OLS with year fixed effects. With country fixed effects it becomes small and insignificant (0.05, s.e. 0.17). Most of the variation in entry regulation is between countries rather than within countries over time.

All estimates are conditional associations, not causal effects. Section 4 of the report discusses reverse causality, omitted variables, measurement error and sample selection.

## Repository contents

| File | Description |
|---|---|
| `replication_main.ipynb` | Complete pipeline: data cleaning, country-code harmonization, merges, summary statistics, figures, cross-sectional regressions, panel models and the appendix robustness check. |
| `report.pdf` | Written report (22 pages) with tables, figures, discussion and references. |
| `data/raw/Historical-data.dta` | World Bank Doing Business historical data (starting-a-business indicators). |
| `data/raw/GDP_pc_WB.csv` | World Bank World Development Indicators: GDP per capita, current US$. Retrieved with last-updated date 2026-04-08. |
| `data/raw/WGI_corruption.csv` | World Bank Worldwide Governance Indicators: Control of Corruption estimate, 2010–2017. Retrieved with last-updated date 2026-03-18. |
| `requirements.txt` | Python package versions used in the tested run. |

The V-Dem file is not included because it is too large (204 MB) to store on GitHub; see the next section.

## Data you must download

The notebook expects **V-Dem Country-Year Core, version 15** at `data/raw/V-Dem-CY-Core-v15.csv`.

1. Open the V-Dem v15 Core page: https://v-dem.net/data/the-v-dem-dataset/country-year-v-dem-core-v15/ (older versions are listed in the [V-Dem dataset archive](https://v-dem.net/data/dataset-archive/)).
2. Download the CSV version and unzip it.
3. Put `V-Dem-CY-Core-v15.csv` in `data/raw/`. The tested copy had SHA-256 `cddf8f43ad4b453bd0ad24fae713438302a9b7727b45c8e49e3edc6ed01cb7f2`.

Newer versions of any of the four sources may revise past values, so they can produce slightly different numbers.

## Running the code

Requirements: Python 3.11 or later with the packages in `requirements.txt`.

```bash
pip install -r requirements.txt
jupyter notebook replication_main.ipynb    # then run all cells from top to bottom
```

To run without opening Jupyter:

```bash
jupyter nbconvert --to notebook --execute replication_main.ipynb --output replication_main_executed.ipynb
```

Run the notebook from the repository's root folder, because all paths are relative to it. The run creates three folders:

- `data/cleaned/`: intermediate and final analysis datasets.
- `output/`: regression and summary tables as CSV files.
- `figures/`: histograms and scatter plots.

## Reproducibility check

On 4 December 2026 the unmodified notebook was run from top to bottom (a fresh kernel, then all cells) in a folder containing only the notebook and the four raw data files. The run used Python 3.13.9, pandas 2.3.3, numpy 2.3.5, statsmodels 0.14.5 and matplotlib 3.10.6.

- It finished without errors in about 30 seconds.
- Every regenerated cleaned dataset and every cross-sectional and appendix table was byte-identical to the outputs behind the report.
- The panel tables matched to within 3e-13, which is floating-point noise.
- The figures were regenerated and match those in the report.

The run prints three kinds of warnings. None of them affects the reported results:

- **Division by zero when taking logs.** Slovenia's 2017 entry cost is zero. Its log cost is set to missing, so Slovenia drops out of log-cost regressions (N = 169).
- **A pandas deprecation notice** about `observed=False` in a `groupby`.
- **A statsmodels rank warning** for the model with country fixed effects. With standard errors clustered by country, the joint test of all country dummies cannot be computed at full rank. The coefficient standard errors reported in the tables are unaffected.

## Notes and limitations

- **Scope.** This study uses the paper's hypotheses on newer data. It does not reproduce Djankov et al.'s 1999 dataset, sample or tables.
- **Democracy measure.** The 2017 cross-section and the appendix use V-Dem's Liberal Democracy Index (`v2x_libdem`). The 2010–2017 panel uses V-Dem's Electoral Democracy Index (`v2x_polyarchy`). The report describes the democracy variable only as the Liberal Democracy Index, so panel and cross-section democracy coefficients are not strictly comparable.
- **Doing Business data.** The World Bank discontinued the Doing Business project in 2021 after an investigation into data irregularities in the 2018 and 2020 reports. The indicators also measure official requirements, not firms' actual experience.
- **Identification.** The analysis is observational. The panel's country fixed effects absorb time-invariant country characteristics, but within-country variation in entry regulation over 2010–2017 is limited.
- **Code style.** The notebook is shared as it was used for the report. Some cells re-import packages or reload saved intermediate files, so that sections can be re-run independently.

## Attribution

- **Data:**
  - World Bank Doing Business, World Development Indicators and Worldwide Governance Indicators, all licensed CC BY 4.0.
  - V-Dem Country-Year Core v15, licensed CC BY-SA 4.0. Cite: Coppedge, M., et al. (2025), V-Dem Country-Year Dataset v15, Varieties of Democracy (V-Dem) Project.
- **AI assistance:** AI assistants (ChatGPT and Claude) were used during development: to help draft and debug parts of the code, to check analysis choices, and to audit the outputs. I set the research design and approach, directed the work, and reviewed and verified the final code and results.
- **Repository preparation:** this repository and README were prepared with help from Claude Code (Anthropic). The notebook was not modified.

## References

Djankov, S., La Porta, R., Lopez-de-Silanes, F., & Shleifer, A. (2002). The Regulation of Entry. *Quarterly Journal of Economics*, 117(1), 1–37. https://doi.org/10.1162/003355302753399436

Stigler, G. J. (1971). The Theory of Economic Regulation. *Bell Journal of Economics and Management Science*, 2(1), 3–21.

Shleifer, A., & Vishny, R. W. (1993). Corruption. *Quarterly Journal of Economics*, 108(3), 599–617.
