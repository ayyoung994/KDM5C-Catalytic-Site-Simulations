# CAF DOL Simulation System

## Overview

This directory documents the custom AlphaFold-derived
KDM5C receptor (CAF) simulation system containing
dolasetron (DOL).

Dolasetron was investigated as an exploratory ligand
probe rather than an experimentally validated
KDM5C inhibitor.

## System Characteristics

| Parameter | Value |
|---|---|
| Protein fragments | 1 |
| Protein residues | 1,560 |
| Protein atoms | 24,555 |
| Protein net charge | -43 e |
| Ligand formula | C19H20N2O3 |
| Ligand atoms | 44 |
| Ligand heavy atoms | 24 |
| Ligand net topology charge | 0 e |
| Water molecules | 149506 |
| Sodium ions | 480 |
| Chloride ions | 437 |
| Total system atoms | 474034 |
| Nominal NaCl concentration | 0.15 M |
| Force field | CHARMM36m, July 2022 port |
| Water model | TIP3P |
| GROMACS version | 2025.3 |
| Production replicas | 3 |
| Retained production duration | 60 ns per replica |

## Protein Topology and Protonation

The receptor was represented as a continuous
full-length polypeptide with charged outer termini.

- N-terminus: NH3+
- C-terminus: COO-
- His514: HISD
- His602: HISE

## Ligand Representation and Parameterization

- CGenFF program version: 4.0
- CGenFF parameter-set version: 4.6
- Maximum parameter penalty: 75.500
- Maximum charge penalty: 24.736
- Dedicated QM optimization: Not documented

The original recovered ligand parameterization files
are preserved without modification.

## Energy Minimization and Equilibration

Energy minimization terminated at available machine
precision after 2,792 steps.

The recorded final maximum force was approximately
5,932.17 kJ/mol/nm, exceeding the specified target
of 1,000 kJ/mol/nm.

The maximum-force criterion was not satisfied.

The historical simulations subsequently underwent
200 ps NVT and 200 ps NPT equilibration.

All 44 ligand atoms were positionally restrained
during equilibration.

Production MD was performed without positional
restraints.

Completion of equilibration and production does not
establish that the unsuccessful minimization was
adequately resolved.

## Production and Extension

The original 20-ns production simulations were
extended to a total duration of 60 ns per replica.

Original production MDP files retain their
historical settings.

The corresponding extended production TPR files
are identified in BINARY_INVENTORY.tsv and require
separate archival.

Generic mdout.mdp files are retained without
assigning an unverified simulation stage.

## Directory Structure

- mdp/: recovered preparation parameters
- replicas/: replica-specific parameters and indices
- structures/: recovered coordinate files
- topology/: protein and ligand topology files
- quality_control/: original minimization logs
- FILE_MANIFEST.tsv: SHA-256 integrity records
- BINARY_INVENTORY.tsv: production TPR identifiers
- COLLECTION_NOTES.txt: missing and external dependencies

## External Dependencies

- GROMACS 2025.3
- CHARMM36 July 2022 GROMACS force-field port

Force-field source:
https://mackerell.umaryland.edu/CHARMM_ff_params.html

The corresponding charmm36-jul2022.ff directory
is required alongside the main topology file.

## Known Limitations

- The specified energy minimization maximum-force
  criterion was not achieved.
- The ligand restraint selection differed from
  that used for the experimental 5FWJ-DOL system.
- High-penalty CGenFF parameters were not independently
  validated by this retrospective procedure.
- Complete historical docking-pose provenance
  could not be independently reconstructed.

These limitations restrict interpretation of the
observed trajectory behavior.

## Archive Status

The recovered simulation inputs are being organized
and uploaded in batches.

The file manifest describes the staged collection.
Large simulation binaries require separate archival.

This collection is not an independently tested
standalone execution package.
