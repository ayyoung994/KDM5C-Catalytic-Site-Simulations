# 5FWJ Metal-Depleted DOL Simulation System

## Overview

This directory documents the revised seven-fragment
5FWJ metal-depleted simulation system containing
dolasetron (DOL).

## System Characteristics

- Protein fragments: 7
- Protein residues: 864
- Protein atoms: 13,820
- Protein net charge: -29 e
- Ligand atoms: 44
- Ligand heavy atoms: 24
- Ligand net topology charge: 0 e
- Water molecules: 41,254
- Sodium ions: 156
- Chloride ions: 127
- Total system atoms: 137,909
- Nominal NaCl concentration: 0.15 M
- GROMACS version: 2025.3
- Production replicas: 3
- Production duration: 60 ns per replica

## Receptor Topology

Five intrachain discontinuities were represented
by seven continuous protein fragments.

Neutral internal termini and charged outer termini
were implemented. A local terminal-proline parameter
patch was retained as used in the historical workflow.

## Minimization and Equilibration

The final matched energy minimization superseded
the earlier minimization trial.

NVT and NPT equilibration were conducted for
200 ps each.

Positional restraints were applied to the 24
ligand heavy atoms during equilibration.
Production MD was performed without positional
restraints.

## Repository Contents

- structures/: recovered coordinate files
- topology/: final topology and ligand parameters
- mdp/: shared preparation parameters
- replicas/: replica-specific MDP and index files
- FILE_MANIFEST.tsv: SHA-256 file integrity records

## External Dependencies

- GROMACS 2025.3
- CHARMM36 July 2022 GROMACS force-field port

Place the corresponding charmm36-jul2022.ff directory
alongside the main topology file when reconstructing
the simulation working environment.

Force-field source:
https://mackerell.umaryland.edu/CHARMM_ff_params.html

## Known Limitations

The original CGenFF stream file for this DOL system
was not recovered. Converted ligand parameter files
have been retained.

The complete historical docking-pose provenance
and early coordinate-assembly procedure could not
be independently reconstructed.

Dedicated QM parameter optimization was not documented.

Dolasetron was used as an exploratory ligand probe,
not an experimentally validated KDM5C inhibitor.

This archive preserves recovered simulation inputs
and does not constitute an independently tested
standalone execution package.

Large production files are not included in this
GitHub collection.
