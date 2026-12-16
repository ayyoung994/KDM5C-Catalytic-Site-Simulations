
# 5FWJ Metal-Depleted MMK-MD Simulation System

## Overview

This directory is intended to document the revised
seven-fragment 5FWJ metal-depleted simulation system
containing the MMK-derived ligand (MMK-MD).

## System Characteristics

- Protein fragments: 7
- Protein residues: 864
- Protein atoms: 13,820
- Protein net charge: -29 e
- Ligand atoms: 48
- Ligand heavy atoms: 22
- Ligand net charge: 0 e
- Force field: CHARMM36m (July 2022 port)
- Water model: TIP3P
- Nominal NaCl concentration: 0.15 M
- Production replicas: 3
- Production duration: 60 ns per replica

## Receptor Topology

Five intrachain structural discontinuities were identified
in the experimental receptor. The protein was represented
as seven continuous fragments to prevent artificial
peptide connectivity across these discontinuities.

Neutral internal termini and charged outer termini were
implemented.

## Ligand Representation

MMK-MD denotes the computational ligand representation
used in the retained production simulations.

Its chemical representation differs from the deposited
MMK chemical component and should not be interpreted as
a chemically validated representation of the
crystallographic ligand.

## Documentation Status

Simulation inputs, recovered workflow commands, and
quality-control records are being consolidated.

Historical simulation files are retained separately.
