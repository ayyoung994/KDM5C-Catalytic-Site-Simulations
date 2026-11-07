# KDM5C Catalytic-Site Simulations Across Distinct Receptor Setups

## Overview

This repository provides molecular dynamics (MD) input files, simulation workflows, post-simulation analysis materials, and MM/GBSA-related files associated with a comparative study of KDM5C catalytic-site receptor setups.

The study evaluates an experimental 5FWJ-derived receptor alongside public and custom AlphaFold-derived KDM5C models. Pocket mapping and exploratory molecular docking were conducted using three receptor setups: 5FWJ metal-depleted, public AlphaFold (PAF), and custom AlphaFold (CAF). Subsequent replicate MD simulations evaluated four receptor conditions: 5FWJ metal-retained, 5FWJ metal-depleted, PAF, and CAF.

The analyses examine differences in catalytic-pocket definition, receptor-specific docking environments, and ligand-pose behavior during MD simulations.

Because receptor coordinates, pocket definitions, docking configurations, and metal treatment were not independently varied, the comparisons represent differences among complete receptor setups rather than the isolated effects of individual preparation variables.

The repository is intended to support methodological transparency, workflow traceability, and reproducibility of the computational analyses. The findings should not be interpreted as experimental evidence of ligand binding, KDM5C inhibition, therapeutic activity, or the general superiority of any receptor representation.

## Repository Structure

- `inputs/` — receptor-specific structures, topology files, simulation parameters, and MD setup materials.
- `analysis/` — post-MD analysis workflows, processed outputs, summary tables, and figures.
- `MMGBSA/` — MM/GBSA endpoint-energy calculation materials and associated workflows.
- `README.md` — repository overview and documentation.
- `LICENSE` — repository licensing information.

## Systems Included

The repository contains materials associated with four receptor conditions:

| Directory | Receptor condition |
|---|---|
| `01_5FWJ_holo` | 5FWJ metal-retained |
| `02_5FWJ_apo` | 5FWJ metal-depleted |
| `03_AlphaFold_PAF` | Public AlphaFold-derived KDM5C model (PAF) |
| `04_AlphaFold_CAF` | Custom AlphaFold-derived KDM5C model (CAF) |

The terms `holo` and `apo` are retained as internal workflow labels for compatibility with the existing directory structure. In the associated manuscript, these conditions are referred to as **5FWJ metal-retained** and **5FWJ metal-depleted**, respectively. These folder labels refer to metal treatment and should not be interpreted as ligand-bound and ligand-free states.

## Repository Contents

The repository is organized to document the computational workflows and their associated outputs, including:

- receptor-specific MD input structures and topology files;
- simulation parameter files (`.mdp`);
- replica-level simulation organization;
- post-MD analysis scripts and workflows;
- processed trajectory-analysis outputs;
- system-level and cross-system comparison tables and figures;
- MM/GBSA-related input and analysis materials;
- folder-specific README documentation.

The availability of individual file types and outputs may differ among receptor conditions and analysis workflows.

## Manuscript and Citation

This repository accompanies a computational study comparing distinct receptor setups for KDM5C catalytic-site modeling.

Publication and citation information will be updated following public availability of the associated manuscript.

## Notes

- The repository documents computational analyses rather than experimental validation of ligand binding or inhibitory activity.
- Receptor-specific MD setup materials are organized under `inputs/`.
- Post-MD analyses and cross-system comparisons are organized under `analysis/`.
- MM/GBSA-related workflows and supporting files are organized under `MMGBSA/`.
- Internal directory names are preserved for consistency with the original computational workflows.
- Comparisons involving multiple preparation differences should be interpreted at the receptor-setup level rather than as controlled assessments of individual variables.
