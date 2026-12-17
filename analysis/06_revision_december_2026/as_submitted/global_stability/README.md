# JmjC global stability — recovered submission-associated exports

## Dataset coverage

This directory contains 54 recovered datasets, comprising 18 complete metric triplets across six receptor–ligand systems: 5FWJ, PAF, and CAF in complex with MMK or DOL, with three independent simulation replicas per system.

The reported metrics comprise JmjC root-mean-square deviation (RMSD), radius of gyration (Rg), and solvent-accessible surface area (SASA). The designation 5FWJ refers to the metal-depleted apo-derived receptor rather than the historical metal-retained system.

## Numerical agreement with the submitted manuscript

Of the 54 replica-level means, 53 reproduce the values reported in submitted Tables S24 and S27 at their printed precision. All 18 three-replica aggregate means and sample standard deviations agree at the reported precision.

The CAF–DOL Rg dataset is included because all three recovered files were independently confirmed by SHA-256 comparison to match the original visualization inputs identified by the author. A discrepancy was identified for replica 2 in Table S27:

| Statistic | Submitted (nm) | Recovered (nm) |
|---|---:|---:|
| Replica 1 | 1.659 | 1.659 |
| Replica 2 | 1.654 | 1.682 |
| Replica 3 | 1.669 | 1.669 |
| Mean | 1.670 | 1.670 |
| Sample SD | 0.011 | 0.011 |

The discrepancy is consistent with a probable table-transcription error. The original visualization data and submitted table record have been preserved without numerical modification.

## Dataset selection and provenance

The PAF–MMK and CAF–MMK SASA datasets were selected from the Matched151-named corrected exports based on numerical agreement with Table S24. The older native-167 SASA series were excluded. The incomplete one-row 5FWJ–MMK SASA candidate was excluded in favor of a complete, numerically matching isolated JmjC SASA triplet.

Exact plotting-file identity was additionally confirmed for 5FWJ–DOL Rg replica 1 by SHA-256 comparison against the author-identified original visualization file.

Of the 54 recovered exports, 39 lack original XVG headers and therefore do not preserve command-line or atom-selection metadata. Fifteen files retain their original GROMACS commands and XVG labels, with only local working-directory information redacted for privacy.

Original plotting provenance, atom selections, and processing details remain subject to independent verification where corresponding metadata are unavailable.

## Data format and integrity

- RMSD and Rg: 6,001 numerical rows per replica, corresponding to nominal 10 ps sampling.
- SASA: 601 numerical rows per replica, corresponding to nominal 100 ps sampling.
- Analysis interval: 0–60 ns, based on the recovered time grids.
- Reported units: nm for RMSD and Rg; nm² for SASA.
- Column 2 was used to calculate replica-level means. Rg exports additionally retain the three original axis-related columns.

All numerical rows and original column counts were preserved. Filenames were harmonized with the visualization workflow where appropriate, and all 54 staged files were successfully verified against their recorded SHA-256 digests.

The `FILE_MANIFEST.tsv` provides file paths, original filenames, source and released SHA-256 digests, numerical comparisons, and available provenance information.

No molecular dynamics trajectories were reprocessed during this collection.
