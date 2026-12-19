# Where in France do industrial accidents happen more often than expected?

Data science project, MScT Complex Systems Engineering, Centrale Méditerranée, 2026–2027.
Author: Walid Hadouchane.

Public repository: https://github.com/whadouchane/industrial-accidents-france

## Research question

Which French departments record more industrial accidents than their number of industrial installations would predict, and are the causes of accidents different there?

The project compares the accidents of the ARIA database (BARPI, 2010–2025) with the number of active industrial classified installations (ICPE) listed by Géorisques in each metropolitan department.

## Main findings

- The national rate is **57.5 accidents per 100 industrial installations** over 2010–2025. Department rates range from about 18 to 194.
- **Bouches-du-Rhône** is an outlier, with a rate 3.4 times the national rate. Six other departments (Jura, Ariège, Yvelines, Cher, Vienne, Loiret) are at least 1.5 times above it.
- In most of these departments, accidents are concentrated in two or three towns (for example Fos-sur-Mer, Martigues and Berre-l'Étang), which points to a **site effect** rather than a department effect. Their main sectors are not only chemistry: grain silos, waste and wastewater treatment also appear.
- The share of Seveso sites is positively correlated with the accident rate (Spearman ρ = 0.52).
- In Cher and Vienne the first accident sector is the grain trade (silos). Grain-trade accidents peak in October–November, not during the summer harvest.
- The direct causes of accidents in these departments are close to the rest of France, except in Bouches-du-Rhône, where equipment failures and leaks are more frequent, with a profile close to Seine-Maritime, the other petrochemical department.

## Data sources

| File in `data/raw/` | Source | Version |
|---|---|---|
| `accidents-tous-req10905.csv` | ARIA database, BARPI, https://www.data.gouv.fr/en/datasets/extraction-de-la-base-de-donnees-au-31-10-2019/ (resource "Base ARIA dans son intégralité au 21/10/2026") | 21/10/2026 |
| `icpe_georisques_2026-12-18.csv` | Géorisques, industrial installations, national CSV, https://www.georisques.gouv.fr/donnees/bases-de-donnees/installations-industrielles (section "Echelle nationale") | downloaded 18/12/2026 (renamed from `result.csv`, content unchanged) |
| `departements.geojson` | france-geojson project, https://github.com/gregoiredavid/france-geojson (`departements-version-simplifiee.geojson`) | downloaded 18/12/2026 |

The raw files are stored in the repository and are not modified: all cleaning is done in the notebook. The Géorisques file is updated every day, so a new download will give slightly different numbers; use the file stored in this repository to reproduce the results exactly. ARIA data must be cited as "Source: BARPI" and cannot be used for commercial purposes.

## How to run the project

Requirements: [uv](https://docs.astral.sh/uv/) and Git.

```bash
git clone https://github.com/whadouchane/industrial-accidents-france.git
cd industrial-accidents-france
uv sync
uv run jupyter lab notebooks/analysis.ipynb
```

Then run all cells (Kernel → Restart Kernel and Run All Cells). No account or API key is needed. If `data/raw/departements.geojson` is missing, the notebook downloads it automatically.

## Repository structure

```
industrial-accidents-france/
├── data/raw/                 original datasets (unchanged)
├── notebooks/analysis.ipynb  full analysis
├── pyproject.toml            project and dependencies
├── uv.lock                   locked dependency versions
├── .gitignore
└── README.md
```
