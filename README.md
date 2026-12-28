# SpudCell Minimal CRISPR-Cas Simulation

Code, data, and figures supporting the manuscript:
**Structure-Guided Design of Minimal CRISPR-Cas Systems for Plasmid Maintenance and Gene Regulation in Bottom-Up Synthetic Cells (SpudCell)**

Author: James Rabe-Hoy (Eastern Washington University, Cheney, WA, USA)  
ORCID: https://orcid.org/0009-0008-6183-9682  
Email: jrabehoy@ewu.edu

## Contents
- `spudcell_dcas_ode.py` — Deterministic ODE simulation script (SciPy `solve_ivp`) modeling PURE-system resource burden across 5 serial mechanical division cycles.
- `spudcell_gen5_comparison.csv` — Generation 5 summary comparison table across all 8 variants (matches Table III in the paper).
- `spudcell_ode_trajectories.csv` — Full time-series trajectory data (`ribosomes`, `energy_pct`, `cumulative_aHL`, `cumulative_Cas`).
- `figures/` — AlphaFold 3 model 0 renders (Fig. 1) and ODE simulation plots (Fig. 2).
- `alphafold_models/` — Raw AlphaFold 3 `.cif` coordinates and `.json` confidence data files.

## License
Creative Commons Attribution 4.0 International (CC-BY 4.0)
