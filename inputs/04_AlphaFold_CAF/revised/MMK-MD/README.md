# CAF MMK-MD Simulation System

## Overview

This directory documents the revised custom
AlphaFold-derived KDM5C receptor (CAF) simulation
system containing the MMK-derived ligand (MMK-MD).

The archived inputs correspond to the final nominal
0.15 M NaCl preparation rather than the earlier
neutralization-only simulation setup.

## System Characteristics

| Parameter | Value |
|---|---|
| Protein fragments | 1 |
| Protein residues | 1,560 |
| Protein atoms | 24,555 |
| Protein net charge | -43 e |
| Ligand formula | C15H26N4O3 |
| Ligand atoms | 48 |
| Ligand heavy atoms | 22 |
| Ligand net topology charge | 0 e |
| Water molecules | 149,507 |
| Sodium ions | 480 |
| Chloride ions | 437 |
| Total system atoms | 474,041 |
| Nominal NaCl concentration | 0.15 M |
| Force field | CHARMM36m, July 2022 port |
| Water model | TIP3P |
| GROMACS version | 2025.3 |
| Production replicas | 3 |
| Production duration | 60 ns per replica |

## Protein Topology and Protonation

The receptor was represented as a continuous
full-length polypeptide chain.

- N-terminus: NH3+
- C-terminus: COO-
- His514: HISD
- His602: HISE

## Ligand Representation and Parameterization

MMK-MD denotes the computational ligand
representation used in the retained production
simulations.

Its chemical representation differs from the
deposited MMK chemical component.

- CGenFF program version: 4.0
- CGenFF parameter-set version: 4.6
- Maximum parameter penalty: 52.700
- Maximum charge penalty: 33.974
- Dedicated QM optimization: Not documented

## Minimization and Equilibration

Final energy minimization satisfied the specified
maximum-force criterion after 2,495 steps.

The reported final maximum force was approximately
938.66 kJ/mol/nm.

NVT and NPT equilibration were performed for
200 ps each.

Positional restraints were applied to the
22 ligand heavy atoms during equilibration.

Production MD was performed without positional
restraints.

## Production MD

- Duration: 60 ns per replica
- Integration time step: 2 fs
- Temperature: 300 K
- Pressure: 1 bar
- Thermostat: V-rescale
- Barostat: Parrinello-Rahman
- Electrostatics: PME
- Coulomb cutoff: 1.2 nm
- van der Waals cutoff: 1.2 nm
- van der Waals modifier: Potential-switch
- Switching region: 1.0-1.2 nm
- Trajectory output interval: 10 ps

## Directory Structure

- mdp/: shared preparation parameters
- replicas/: replica-specific parameters and indices
- structures/: recovered coordinate files
- topology/: final topology and ligand parameters
- FILE_MANIFEST.tsv: SHA-256 integrity records

The pre-ionization topology is distinguished
from the final ionized topology.

## External Dependencies

- GROMACS 2025.3
- CHARMM36 July 2022 GROMACS force-field port

Force-field source:
https://mackerell.umaryland.edu/CHARMM_ff_params.html

The corresponding charmm36-jul2022.ff directory
is required alongside the main topology file
when reconstructing the working environment.

## Known Limitations

The MMK-MD representation is not a chemically
validated representation of deposited MMK.

Complete historical ligand placement and
complex assembly provenance could not be
independently reconstructed.

Dedicated QM optimization of high-penalty
parameters was not documented.

Retrospective file verification does not
independently establish physical accuracy.

## Archive Status

The recovered simulation inputs are being
organized and uploaded in batches.

The file manifest describes the staged collection.
Large simulation binaries require separate archival.

Historical materials are preserved separately.

This collection is not an independently tested
standalone execution package.
