# KDM5C Catalytic-Site Simulations Across Distinct Receptor Setups

## Overview

This repository provides molecular dynamics (MD) input files, simulation workflows, post-simulation analysis materials, visualization notebooks, and MM/GBSA-related files associated with a comparative study of KDM5C catalytic-site receptor setups.

The study evaluates three receptor representations:

- Metal-depleted experimental structure (5FWJ)
- Public AlphaFold-derived model (PAF)
- Custom AlphaFold-derived model (CAF)

Pocket mapping and exploratory molecular docking were conducted using these three receptor setups.

The revised primary MD analysis comprises six receptor–ligand systems involving three receptor representations and two computational ligand models:

- MMK-MD, a computationally prepared MMK-derived ligand
- Dolasetron (DOL), an exploratory ligand probe

Each system comprises three 60-ns production replicas, corresponding to 18 trajectories and an aggregate nominal production simulation time of 1,080 ns.

Historical metal-retained 5FWJ simulations were excluded from the revised primary comparison because of limitations associated with metal representation and coordination treatment.

The analyses examine catalytic-pocket definition, receptor-specific docking environments, structural dynamics, and ligand-pose behavior during MD simulations.

Because receptor structural coverage, protonation states, pocket definitions, docking configurations, and preparation conditions were not independently varied, the comparisons represent differences among complete receptor setups rather than the isolated effects of individual variables.

## December 2026 Revision Archive

The December 2026 revision archive contains simulation inputs, recovered analysis datasets, visualization notebooks and command records associated with the revised KDM5C study.

### Revised Simulation Systems

| Receptor | Ligand representation | Replicas | Production duration per replica |
|---|---|---:|---:|
| 5FWJ apo-derived | MMK-MD | 3 | 60 ns |
| 5FWJ apo-derived | DOL | 3 | 60 ns |
| PAF | MMK-MD | 3 | 60 ns |
| PAF | DOL | 3 | 60 ns |
| CAF | MMK-MD | 3 | 60 ns |
| CAF | DOL | 3 | 60 ns |

The designation 5FWJ apo-derived refers to the metal-depleted experimental receptor used in the ligand-bound simulations rather than a ligand-free production system.

### Revision Archive Organization

- `inputs/`: Receptor-specific revised molecular dynamics simulation inputs, including structures, ligand representations, topology files, simulation parameters, and replica preparation materials.
- `analysis/06_revision_december_2026/as_submitted/`: Recovered historical structural, pocket, ligand-behavior, and residue-contact analysis datasets.
- `analysis/06_revision_december_2026/scripts/`: Recovered analysis scripts, visualization notebooks, historical command records, and supporting inputs.
- `MMGBSA/06_revision_december_2026/as_submitted/`: Historical MM/GBSA datasets corresponding to the nominal 0–60 ns analysis window, calculation records, and supporting input files.

Historical materials associated with earlier manuscript versions are retained separately from the December 2026 revision archive.

### Archival Verification

The December 18, 2026 archive audit confirmed:

- The identities of 272 historical numerical data files.
- The archived identities of all 202 required visualization notebook inputs.
- Five reconciled analysis file manifests.
- The presence of historical laboratory command records covering 12 replicas across four receptor–ligand systems.

Historical replica command records are available for all three replicas of the following systems:

- 5FWJ–MMK
- 5FWJ–DOL
- PAF–MMK
- CAF–MMK

These records represent recovered laboratory documentation rather than independently validated executable workflows or complete runtime logs.

Archival verification establishes agreement between reviewed file identities and the corresponding repository files. It does not independently establish the exact original execution history, original figure-generation provenance, scientific validity, or complete computational reproducibility.

Some command-archive manifests retain earlier directory naming conventions. Earlier reconstructed workflow drafts are retained separately and are not included in this revision archive.

### Historical Analysis Datasets

The `as_submitted/` directories preserve recovered datasets associated with the December 2026 manuscript submission.

These materials include:

- JmjC structural stability analyses
- Root-mean-square fluctuation analyses
- Catalytic-pocket structural analyses
- Ligand-pose and pocket-proximity analyses
- Residue-level contact occupancy
- Historical MM/GBSA energy estimates

The historical datasets are retained for transparency and provenance. Known discrepancies in analysis selections, labeling, visualization provenance, periodic boundary condition handling, and reported numerical summaries remain subject to separate scientific review and correction.

The designation `as_submitted` identifies the submission-associated archival record. It does not imply that every archived dataset has been independently established as the exact original figure-generation input or that all reported results have been scientifically validated.

Any subsequent corrections should be documented separately from these historical datasets.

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
- Analysis output identities and historical visualization inputs
- MM/GBSA input provenance and numerical consistency

The MMK-MD representation differs chemically from the deposited MMK reference component. Accordingly, it should not be interpreted as a chemically validated representation of the crystallographic ligand.

The retrospective verification documents the recoverable implementation of the computational workflows but does not independently establish their physical accuracy or full computational reproducibility.

The findings should not be interpreted as experimental evidence of ligand binding, KDM5C inhibition, therapeutic activity, or the general superiority of any receptor representation.

## Repository Structure

- `inputs/` — Receptor-specific structures, ligand representations, topology files, simulation parameters, and MD setup materials.
- `analysis/` — Post-MD analysis workflows, processed outputs, summary tables, figures, and visualization notebooks.
- `MMGBSA/` — MM/GBSA endpoint-energy calculation materials, historical numerical outputs, and associated workflows.
- `CHANGELOG.md` — Methodological revisions, archival updates, known limitations, and pending corrections.
- `README.md` — Repository overview and documentation.
- `LICENSE` — Repository licensing information.

## Trajectory and Binary Data Availability

Production trajectory files and associated binary simulation inputs are intended for separate deposition through Zenodo.

The dataset DOI and access information will be added to this repository after the deposition is completed.

Some external force-field dependencies and large simulation binary files are not included in the GitHub archive. Independent reproduction requires the appropriate software environment, force-field dependencies, simulation inputs, trajectory records, and validated analysis selections.

The GitHub archive alone does not establish complete end-to-end computational reproducibility.

## Repository Status

The December 2026 revision-associated simulation inputs, historical analysis datasets, visualization notebooks, and recovered laboratory command records have been organized and archived.

The repository preserves historical materials separately from subsequent scientific corrections. Remaining methodological limitations and documentation discrepancies are recorded in the [CHANGELOG.md](CHANGELOG.md).

Production trajectories and associated binary simulation inputs remain pending separate deposition through Zenodo.

Historical materials are retained for provenance and should not be interpreted as independently validated or corrected scientific results.
