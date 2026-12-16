
# KDM5C Catalytic-Site Simulations Across Distinct Receptor Setups

## Overview

This repository provides molecular dynamics (MD) input files, simulation workflows, post-simulation analysis materials, and MM/GBSA-related files associated with a comparative study of KDM5C catalytic-site receptor setups.

The study evaluates three receptor representations:

- Metal-depleted experimental structure (5FWJ)
- Public AlphaFold-derived model (PAF)
- Custom AlphaFold-derived model (CAF)

Pocket mapping and exploratory molecular docking were conducted using these three receptor setups.

The revised primary MD analysis comprises six receptor–ligand systems involving three receptor representations and two computational ligand models:

- MMK-MD, a computationally prepared MMK-derived ligand
- Dolasetron (DOL), an exploratory ligand probe

Each system comprises three 60-ns production replicas, corresponding to 18 trajectories and an aggregate production simulation time of 1,080 ns.

Historical metal-retained 5FWJ simulations were excluded from the revised primary comparison because of limitations associated with metal representation and coordination treatment.

The analyses examine catalytic-pocket definition, receptor-specific docking environments, structural dynamics, and ligand-pose behavior during MD simulations.

Because receptor structural coverage, protonation states, pocket definitions, docking configurations, and preparation conditions were not independently varied, the comparisons represent differences among complete receptor setups rather than the isolated effects of individual variables.

## Methodological Transparency

Retrospective methodological audits were conducted to improve workflow traceability and identify limitations associated with the recovered simulation inputs and analysis procedures.

The audits addressed:

- Protein fragment organization and topology connectivity
- Protein protonation and histidine tautomer assignments
- Ligand chemical representation and parameter provenance
- System solvation and ion composition
- Energy minimization and equilibration protocols
- Compiled production simulation parameters
- Replica initialization and trajectory continuity
- Periodic boundary condition handling
- Common residue and catalytic-pocket selections
- Ligand–pocket distances and residue contact occupancy

The MMK-MD representation differs chemically from the deposited MMK reference component. Accordingly, it should not be interpreted as a chemically validated representation of the crystallographic ligand.

The retrospective verification establishes the recoverable implementation of the computational workflows but does not independently establish their physical accuracy.

The findings should not be interpreted as experimental evidence of ligand binding, KDM5C inhibition, therapeutic activity, or the general superiority of any receptor representation.

## Repository Structure

- `inputs/` — receptor-specific structures, topology files, simulation parameters, and MD setup materials.
- `analysis/` — post-MD analysis workflows, processed outputs, summary tables, and figures.
- `MMGBSA/` — MM/GBSA endpoint-energy calculation materials and associated workflows.
- `CHANGELOG.md` — methodological corrections, known limitations, and pending updates.
- `README.md` — repository overview and documentation.
- `LICENSE` — repository licensing information.

## Repository Status

The repository is undergoing consolidation following manuscript revision. Updated simulation inputs, analysis scripts, and methodological verification records are being organized for consistency with the revised manuscript and Supporting Information.

Completed corrections and outstanding tasks are documented in the [CHANGELOG.md](CHANGELOG.md).

Historical materials are retained for provenance and should be distinguished from the revised primary analysis.
