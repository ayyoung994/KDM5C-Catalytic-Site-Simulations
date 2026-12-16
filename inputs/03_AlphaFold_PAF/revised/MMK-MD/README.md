
# PAF MMK-MD Simulation System

## Overview

This directory documents the revised public
AlphaFold-derived KDM5C receptor (PAF) simulation
system containing the MMK-derived ligand (MMK-MD).

The archived inputs correspond to the final nominal
0.15 M NaCl preparation rather than the earlier
neutralization-only simulation setup.

## System Characteristics

| Parameter | Value |
|---|---|
| Receptor | AF-P41229-F1 |
| Protein fragments | 1 |
| Protein residues | 1,560 |
| Protein atoms | 24,555 |
| Protein net charge | -43 e |
| Ligand atoms | 48 |
| Ligand heavy atoms | 22 |
| Ligand net topology charge | 0 e |
| Water molecules | 161,932 |
| Sodium ions | 514 |
| Chloride ions | 471 |
| Total system atoms | 511,384 |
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

The recovered protein topology definitions were
consistent between the corresponding MMK-MD
and DOL systems.

## Ligand Representation and Parameterization

MMK-MD denotes the computational ligand representation
used in the retained production simulations.

Its molecular formula (C15H26N4O3) differs from
the deposited MMK chemical component.

| Parameter | Value |
|---|---|
| CGenFF program version | 4.0 |
| CGenFF parameter-set version | 4.6 |
| Maximum parameter penalty | 52.700 |
| Maximum charge penalty | 33.974 |
| Dedicated QM optimization | Not documented |

The MMK-MD representation should not be interpreted
as a chemically validated representation of the
crystallographic ligand.

## Energy Minimization and Equilibration

- Minimization algorithm: Steepest descent
- Target maximum force: 1,000 kJ/mol/nm
- Completed minimization steps: 2,999
- Final maximum force: 955.89624 kJ/mol/nm
- NVT equilibration: 200 ps
- NPT equilibration: 200 ps
- Temperature: 300 K
- Reference pressure: 1 bar
- Ligand restraints: 22 heavy atoms
- Restraint force constant: 1,000 kJ/mol/nm^2
  along each Cartesian direction

## Production MD

- Duration: 60 ns per replica
- Integration time step: 2 fs
- Thermostat: V-rescale
- Barostat: Parrinello-Rahman
- Electrostatics: PME
- Coulomb cutoff: 1.2 nm
- van der Waals cutoff: 1.2 nm
- van der Waals modifier: Potential-switch
- Switching region: 1.0-1.2 nm
- Trajectory output interval: 10 ps
- Positional restraints: None detected

## Directory Structure

- `mdp/` — shared preparation parameters
- `replicas/` — replica-specific parameters and index files
- `structures/` — recovered receptor and ligand coordinates
- `topology/` — protein and ligand topology files
- `FILE_MANIFEST.tsv` — SHA-256 integrity records

## Retrospective Verification

The local file collection included 43 original files.

- File checksum verification: PASS
- Local topology dependencies: 8/8 PASS
- Missing topology dependencies: 0
- External force-field references: 6
- Replica topology and index comparisons: 12/12 PASS

These checks establish file integrity and consistency,
rather than independent physical validation.

## External Dependencies

- GROMACS 2025.3
- CHARMM36 July 2022 GROMACS force-field port

Force-field source:

https://mackerell.umaryland.edu/CHARMM_ff_params.html

The corresponding charmm36-jul2022.ff directory
is required alongside the main topology file
when reconstructing the working environment.

## Known Limitations

- Chemical representation discrepancy between
  MMK-MD and deposited MMK.
- Incomplete historical ligand-placement provenance.
- Incomplete original salt-correction command records.
- High-penalty CGenFF parameters without documented
  dedicated QM optimization.

## Archive Status

This collection is being uploaded in multiple batches
because of the size of the recovered simulation inputs.

The local file manifest describes the complete staged
collection. Individual GitHub files and externally
archived materials will be reconciled upon completion.

Historical files are preserved separately.

This archive does not constitute an independently
tested standalone execution package.
