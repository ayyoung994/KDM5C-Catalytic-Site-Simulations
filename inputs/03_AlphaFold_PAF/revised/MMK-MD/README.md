# PAF MMK-MD Simulation System

## Overview

This directory documents the revised public
AlphaFold-derived KDM5C receptor (PAF) simulation
system containing the MMK-derived ligand (MMK-MD).

The final nominal 0.15 M NaCl preparation is
distinguished from the earlier neutralization-only
simulation setup.

## System Characteristics

- Receptor: AF-P41229-F1
- Protein fragments: 1
- Protein residues: 1,560
- Protein atoms: 24,555
- Protein net charge: -43 e
- Ligand atoms: 48
- Ligand heavy atoms: 22
- Ligand net topology charge: 0 e
- Water molecules: 161,932
- Sodium ions: 514
- Chloride ions: 471
- Total system atoms: 511,384
- Nominal NaCl concentration: 0.15 M
- GROMACS version: 2025.3
- Production replicas: 3
- Production duration: 60 ns per replica

## Protein Topology and Protonation

The receptor was represented as a continuous
full-length polypeptide with charged outer termini.

- N-terminus: NH3+
- C-terminus: COO-
- His514: HISD
- His602: HISE

## Ligand Representation

MMK-MD denotes the computational ligand
representation used in the retained production
simulations.

Its molecular formula is C15H26N4O3, which differs
from the deposited MMK chemical component.

Recovered CGenFF records:

- Program version: 4.0
- Parameter-set version: 4.6
- Maximum parameter penalty: 52.700
- Maximum charge penalty: 33.974

Dedicated QM parameter optimization was not
documented.

## Minimization and Equilibration

Final energy minimization satisfied the specified
maximum-force criterion after 2,999 steps.

The final maximum force was 955.89624
kJ mol-1 nm-1.

NVT and NPT equilibration were conducted for
200 ps each.

Harmonic positional restraints were applied to
the 22 ligand heavy atoms during equilibration.

Production MD was performed without positional
restraints.

## Repository Contents

- structures/: recovered receptor, complex and
  ligand coordinate files
- topology/: final topology and ligand parameters
- mdp/: shared preparation parameters
- replicas/: replica-specific MDP and index files
- FILE_MANIFEST.tsv: SHA-256 integrity records

Original filenames are preserved, including
historical filename irregularities.

## External Dependencies

- GROMACS 2025.3
- CHARMM36 July 2022 GROMACS force-field port

Place the corresponding charmm36-jul2022.ff directory
alongside the main topology file when reconstructing
the simulation working environment.

Force-field source:
https://mackerell.umaryland.edu/CHARMM_ff_params.html

## Known Limitations

The MMK-MD representation is not a chemically
validated representation of deposited MMK.

Complete historical ligand-placement provenance
and original salt-correction commands could not
be independently reconstructed.

The archived source files and retrospectively
verified simulation settings do not establish
physical accuracy or parameter validity.

This collection is not an independently tested
standalone execution package.

Large production files are not included in this
GitHub collection.
