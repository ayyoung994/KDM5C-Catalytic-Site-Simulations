
# Changelog

All changes to the KDM5C computational research
workflow and associated reproducibility materials are
documented in this file.

This changelog updates methodological corrections,
analysis revisions and remaining limitations.

## [Unreleased]

### Added

- MMK-derived ligand simulation systems for the
  5FWJ metal-depleted, PAF, and CAF receptor setups.
- Documentation of three production replicas per
  receptor–ligand system.
- Protein topology and protonation audits.
- Ligand chemical representation and CGenFF
  parameterization records.
- Production TPR and equilibration parameter audits.
- Replica-specific periodic box dimensions and volumes.
- Trajectory timestamp and continuity verification.
- Initial velocity fingerprint verification.
- Full 0–60 ns trajectory analysis materials.
- Supplementary methodological quality-control records.

### Changed

- Restricted the primary comparative analysis to
  three metal-depleted receptor setups:
  5FWJ, PAF, and CAF.
- Differentiated the deposited MMK chemical component
  from the computationally prepared MMK-MD ligand.
- Adopted a common matched-residue selection comprising
  151 Cα atoms for comparative JmjC-domain analysis.
- Updated the catalytic-pocket analysis using a common
  21-residue selection.
- Distinguished full-production time-series analyses
  (0–60 ns) from summary analyses (20–60 ns).
- Revised the interpretation of receptor-dependent
  differences to reflect complete simulation setups
  rather than isolated receptor structural effects.

### Fixed

- Corrected artificial peptide connectivity across
  five structural discontinuities in the experimental
  5FWJ receptor.
- Represented the experimental receptor as seven
  continuous protein fragments with appropriate
  internal and outer terminal treatments.
- Corrected chain-specific pocket atom selections.
- Improved periodic boundary condition handling
  for ligand–pocket distance calculations.
- Corrected inconsistent trajectory reference
  and residue-selection definitions where identified.

### Removed from Primary Analysis

- Metal-retained 5FWJ simulations were excluded
  from the primary comparative analysis because
  of limitations in metal representation and
  coordination treatment.

Historical simulation records should be preserved
separately from the revised primary analysis.

### Retrospective Verification

- Inspected 18 production MD run-input files.
- Verified production trajectory timestamp continuity
  across all 18 replicas.
- Inspected 36 NVT and NPT run-input files.
- Verified distinct initial velocity arrays for
  all 18 replicas.
- Confirmed protein topology equivalence between
  MMK-MD and DOL within each receptor setup.
- Verified compiled positional restraint membership
  and force constants in 12 representative
  equilibration run-input files.
- Verified selected high-penalty ligand parameter
  terms in the compiled production inputs.

### Known Limitations

- The MMK-MD ligand differs chemically from the
  deposited MMK reference component.
- Complete historical starting-pose provenance
  could not be independently reconstructed.
- Dedicated quantum-mechanical optimization of
  high-penalty CGenFF parameters was not documented.
- The CAF–DOL energy minimization did not satisfy
  the specified maximum-force criterion.
- Ligand positional restraint selections differed
  between receptor setups during equilibration.
- Receptor structural coverage and histidine
  tautomer assignments were not identical.
- The computational comparisons do not establish
  experimental binding affinity, inhibitory activity,
  or superiority of a receptor representation.

### Pending

- Consolidation of revised simulation input files
  and analysis scripts.
- Verification of repository documentation against
  the revised manuscript and Supporting Information.
- Further investigation of MMK chemical identity
  and ligand preparation.
- Independent assessment of ligand parameter quality.
- Versioned archival of reproducibility materials
  through Zenodo.
