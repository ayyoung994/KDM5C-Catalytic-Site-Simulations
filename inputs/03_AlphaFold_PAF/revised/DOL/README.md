# PAF DOL Simulation System

## Overview

This directory documents the public AlphaFold-derived
KDM5C receptor (PAF) simulation system containing
dolasetron (DOL).

Dolasetron was investigated as an exploratory ligand
probe rather than an experimentally validated
KDM5C inhibitor.

## System Characteristics

| Parameter | Value |
|---|---|
| Receptor | AF-P41229-F1 |
| Protein fragments | 1 |
| Protein residues | 1,560 |
| Protein atoms | 24,555 |
| Protein net charge | -43 e |
| Ligand formula | C19H20N2O3 |
| Ligand atoms | 44 |
| Ligand heavy atoms | 24 |
| Ligand net topology charge | 0 e |
| Sodium ions | 514 |
| Chloride ions | 471 |
| Total system atoms | 511,350 |
| Nominal NaCl concentration | 0.15 M |
| Force field | CHARMM36m, July 2022 port |
| Water model | TIP3P |
| Production replicas | 3 |
| Retained production duration | 60 ns per replica |

## Protein Topology and Protonation

The receptor was represented as a continuous
full-length polypeptide with charged outer termini.

- N-terminus: NH3+
- C-terminus: COO-
- His514: HISD
- His602: HISE

## Ligand Parameterization

- CGenFF program version: 4.0
- CGenFF parameter-set version: 4.6
- Maximum parameter penalty: 75.500
- Maximum charge penalty: 24.736
- Dedicated QM optimization: Not documented

## Minimization and Equilibration

Energy minimization satisfied the specified
maximum-force criterion.

The recorded final maximum force was
802.63147 kJ/mol/nm after 2,745 steps.

NVT and NPT equilibration were performed
for 200 ps each.

All 44 DOL atoms were positionally restrained
during equilibration. This differs from the
heavy-atom restraint selection used for
the 5FWJ-DOL system.

Production MD was performed without positional
restraints.

## Production and Extension

The original 20-ns production simulations
were extended to a total duration of 60 ns.

Original production MDP files are preserved
with their historical filenames and settings.

The final extended production TPR files
(md_rep1_60.tpr, md_rep2_60.tpr, and
md_rep3_60.tpr) provide the corresponding
extended run-input records.

These binary files are not bundled in this
GitHub collection and require separate archival.

Generic mdout.mdp files are preserved as
historical records without assigning an
unverified preparation stage.

## Directory Structure

- mdp/: shared preparation parameters
- replicas/: replica-specific parameters and indices
- structures/: recovered coordinate files
- topology/: protein and ligand topology files
- FILE_MANIFEST.tsv: SHA-256 integrity records

## External Dependencies

- GROMACS 2025.3
- CHARMM36 July 2022 GROMACS force-field port

Force-field source:
https://mackerell.umaryland.edu/CHARMM_ff_params.html

The corresponding charmm36-jul2022.ff directory
is required alongside the main topology file.

## Known Limitations

The complete historical docking-pose provenance
could not be independently reconstructed.

Differences in ligand restraint selections
represent a potential preparation-dependent
confounding variable.

High-penalty CGenFF parameters were not
independently validated by this retrospective
file-collection procedure.

## Archive Status

The recovered simulation inputs are being
organized and uploaded in batches.

The file manifest describes the staged collection.
Large simulation binaries require separate archival.

This collection is not an independently tested
standalone execution package.
