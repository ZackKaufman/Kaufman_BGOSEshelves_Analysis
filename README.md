# Code and data for "Melting Within Ice-Shelf Cavities Shapes Ocean Circulation Along West Antarctica"

Authors: Zachary Kaufman, Rebecca Beadling, Matthew Mazloff, Ruth Moorman, Kirstin Petzer

Code by Zachary Kaufman

Manuscript Submitted to *Journal of Geophysical Research: Oceans*

Version Date: December 22, 2026

This repository contains Python notebooks that reproduce the five main figures of the manuscript, and the processed model output they need. The figures compare two simulations of the 1/6° Biogeochemical Southern Ocean State Estimate (B-GOSE, iteration 42) for 2013–2025:

- ***Shelves_On***: ice-shelf cavity thermodynamics active; meltwater enters the ocean within the cavities
- ***Shelves_Off***: cavity thermodynamics disabled; the same meltwater flux is applied at the ocean surface

## Contents

| Notebook (`Analysis/`) | Figure | Input (`Source_Data/`) |
|---|---|---|
| `Fig1_ualong.ipynb` | 1. Along-slope velocity in West Antarctica | `Fig1_ualong.nc`, `WestAntarctica_grid.nc` |
| `Fig2_ualong_circumpolar.ipynb` | 2. Along-slope velocity around Antarctica | `Fig2_ualong_circumpolar.nc` |
| `Fig3_TS.ipynb` | 3. Salinity and temperature differences | `Fig3_TS.nc`, `WestAntarctica_grid.nc` |
| `Fig4_heatbudget.ipynb` | 4. Continental-shelf heat budget | `Fig4_heatbudget.nc`, `Fig1_ualong.nc`, `WestAntarctica_grid.nc` |
| `Fig5_correlations.ipynb` | 5. Along-slope velocity and shelf heat supply | `Fig5_correlations.nc` |


## Running the notebooks

```bash
conda env create -f environment.yml
conda activate bgose_shelves
cd Analysis
jupyter lab
```

Each notebook runs on its own, in any order, in under a minute. Paths are relative, so run the notebooks from inside `Analysis/` (the default in Jupyter and VS Code).


## Contact

Zachary Kaufman, zackkaufman@temple.edu
