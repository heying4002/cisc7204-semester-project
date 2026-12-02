# CISC7204 Class A · Team 05 — final project archive

Crime and house prices in London boroughs.

**Research question.** In London, do administrative areas with more recorded crime have lower average house prices? On the 2016–2018 means of 32 boroughs, the rank correlation is positive (Spearman ρ = 0.47). The common-sense claim does not hold in this cross-section.

**GitHub.** This repository is HE YING's (MC631173) public copy of the Team 05 project archive.
The team's shared repository is <https://github.com/DeoxysD/cisc7204-london-boroughs>.

**Team.** CISC7204 Class A · Team 05: FAN ZI QIAN (MC635822), WONG SI IEONG (MC632743),
HE YING (MC631173), LI LU SHI (MC639271), WANG WEI CHENG (MC644348), LI SI WEI (MC638482).
Maintained here by HE YING for the individual portfolio submission.

## What is in this folder

| Path | What it is |
| --- | --- |
| `README.md` | This file: contents, data notes, and how to run the notebook |
| `CODEBOOK.md` | Sample rules, variable definitions, and the hand-written statistics |
| `requirements.txt` | Packages for a clean test run |
| `CISC7204-Team05-Analysis.ipynb` | The analysis. Storytelling figures are followed by markdown cells on Cairo’s checks (truthful, functional, beautiful, insightful) |
| `data/` | Full working tables and a short description of each file |
| `figures/analysis/` | The six figures, written when the notebook runs |

## Data sets

Full tables are in `data/`. Short descriptions are in `data/DESCRIPTION.md`.

- `housing_in_london_monthly.csv` — monthly borough prices, sales, and total recorded crime.
- `housing_in_london_yearly.csv` — annual earnings, population, jobs, and housing stock.
- `MPS_Borough_Level_Crime_Historical.csv` — Metropolitan Police major and minor offence counts by borough and month.
- `borough_summary_2016_2018.csv` — the 32-borough summary built from the monthly and yearly tables. The notebook rebuilds this cross-section; the file is included so the summary can be read without re-running.

House prices, earnings, population, and jobs are London Datastore tables released under the [UK Open Government Licence](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). The monthly and yearly files are the public extract packaged as [Housing in London](https://www.kaggle.com/datasets/justinas/housing-in-london). The offence file is the historical borough extract from [MPS Recorded Crime: Geographic Breakdown](https://data.london.gov.uk/dataset/mps-recorded-crime-geographic-breakdown-exy3m). The live “Historical” download on the Datastore now starts in November 2020, so this archive uses the earlier public extract that still contains January 2016–December 2018 (columns `MajorText`, `MinorText`, `BoroughName`, and `YYYYMM`).

## Install and test-run

From this folder (the folder that contains `data/` and the notebook):

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace CISC7204-Team05-Analysis.ipynb
```

To inspect it instead of executing in place:

```bash
jupyter notebook CISC7204-Team05-Analysis.ipynb
```

Use **Run All**. The kernel’s working directory should be this folder. The notebook also walks parent folders until it finds `data/housing_in_london_monthly.csv`, so a kernel that starts in the folder above still locates the files.

A finished run prints the panel size, the six baseline correlations, the denominator curve, the inner/outer split, and the offence table. It writes:

- `figures/analysis/fig1_baseline.png`
- `figures/analysis/fig2_bars.png`
- `figures/analysis/fig3_heatmap.png`
- `figures/analysis/fig4_denominator_curve.png`
- `figures/analysis/fig5_inner_outer.png`
- `figures/analysis/fig6_offence.png`

No extra packages are required. Rank correlations, permutation p values, and the partial Spearman correlation are written out in the notebook so the numbers can be checked without SciPy.
