# Switching barriers of wurtzite Al(Sc,B)N and Ga(Sc)N with universal machine-learning interatomic potentials

Data and code for the manuscript *"Universal machine-learning interatomic potentials reproduce the polarization-switching barriers of wurtzite AlN and GaN but strongly underestimate those of Sc- and B-alloyed nitrides"* (O. Azaroual, submitted).

Author: Oussama Azaroual, independent researcher, Tangier, Morocco. ORCID 0009-0006-8440-4257.

## Contents

| Folder | Content |
|---|---|
| `notebooks/` | Kaggle notebooks (GPU T4 x2) used for every calculation. Each notebook writes its own worker script and job list. |
| `results/part1_validation`, `part1b_validation` | Unit cells of AlN, GaN, ScN and BN (lattice parameters, *u*, wurtzite/hexagonal energy) and first switching paths of AlN and GaN. |
| `results/part1c_alloys`, `part1e_paths` | Tests of the alloy supercells and of the constrained switching path. |
| `results/part1d_paths_superseded` | Early version of the path method, superseded (cation sublattice could slide); kept for completeness, not used in the paper. |
| `results/part2_composition_map` | Main data set: 159 constrained-path calculations (53 cells x 3 potentials: SevenNet-MF-ompa `mpa` and `omat24` heads, MACE-MPA-0). |
| `results/part3_free_neb_first_attempt` | First free-NEB check (collapsed in the Sc alloys; AlN and GaN converged). |
| `results/part3b_robust_neb` | Second, robust free-NEB check (GaN, Ga0.67Sc0.33N, Al0.69Sc0.31N, Al0.89B0.11N; SevenNet `mpa`). |
| `analysis/` | Tables used in the paper (composition means per potential, free-NEB summary). |

Each results folder contains `all_results.csv` (one row per calculation; barriers in eV per formula unit and in meV/Å³, energy profiles along the path, structural descriptors), log files and, where saved, structures in extended XYZ format.

## Method in brief

72-atom wurtzite supercells (3x3x2, 36 cations) with random Sc and B on cation sites, three arrangements per alloy. Constrained collective switching path: every N atom is moved along its *c*-axis column in nine steps, the other coordinates relaxed at fixed cell. The barrier is the energy maximum per formula unit divided by the formula-unit volume. Free NEB (ASE) started from this path checks whether it is a minimum-energy path.

## Software

Python, ASE, SevenNet (`7net-mf-ompa`), MACE (`medium-mpa-0`), run on Kaggle. Package versions are printed at the top of each notebook output.

## License

Code: MIT. Data: CC BY 4.0.
