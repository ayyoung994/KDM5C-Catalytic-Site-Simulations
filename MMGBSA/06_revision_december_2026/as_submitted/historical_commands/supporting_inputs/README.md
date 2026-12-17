# Recovered 601-frame MM/GBSA supporting input candidates

December 2026 revision — retrospective archive of command-referenced input candidates, not a validated executable or corrected workflow.

This directory supplies 18 calculation configuration files and 18 index files, preserving the recovered filenames and exact bytes for the six receptor–ligand systems and three replicas per system. The parent commands/ records identify the original command options; paths in those records were redacted.

## Configuration review

All 18 configurations match their respective previously inventoried candidate SHA-256 digests. Seventeen are exactly byte-identical; PAF–DOL replica 1 has a formatting-only difference. All specify the following settings:

| Namelist | Parameter | Value |
| --- | --- | --- |
| general | startframe / endframe / interval | 1 / 601 / 1 |
| general | verbose | 2 |
| general | PBRadii | 3 |
| gb | igb | 5 |
| gb | saltcon | 0.150 |
| gb | intdiel / extdiel | 1.0 / 78.5 |
| gb | molsurf | 0 |
| gb | surften | 0.0072 |

These are the parameters as written in the recovered files, not independently verified effective runtime settings. The frame indices are consistent with the intended 601-frame, nominal 0–60 ns analysis, but do not independently establish actual trajectory frame times.

## Index review

The archived command records refer to groups -cg 1 2 using zero-based group numbering. Group 0 is System; groups 1 and 2 are named MMGBSA_JmjC151 and MMGBSA_DOL or MMGBSA_MMK. All indices were checked for positive, in-range and nonduplicated atom numbers within each group. System enumerates the contiguous atom IDs 1 through N, and the two selected energy groups are disjoint. The exact ordered selected atom lists match across the three replicas within each receptor–ligand system; the receptor list also matches between ligands for the same receptor.

| Receptor | Selected receptor atoms | DOL atoms | MMK atoms |
| --- | ---: | ---: | ---: |
| 5FWJ apo-derived | 2370 | 44 | 48 |
| PAF | 2367 | 44 | 48 |
| CAF | 2367 | 44 | 48 |

PAF–DOL replica 1 uses the historically named mmpbsa_full_601.in and MMGBSA_pilot_groups.ndx. Its index retains the additional groups Pocket21_Heavy, DOL_Heavy and QC202. Other index files retain QC_POCKET_LIGAND_CA. These diagnostic groups are not the group pair specified by the recovered energy command; they are preserved without correction or reinterpretation.

The 18 configurations have two unique byte hashes and the 18 indices have seven unique byte hashes. Repeated bytes within a system are expected when the same atom selection and parameter settings are reused. This does not establish trajectory duplication or independence.

## Provenance limits

FILE_MANIFEST.tsv records the original collected and released hashes, plus the linked historical command record. INDEX_GROUP_CHECKS.tsv records structural index checks and frame parameters. The index identity check compares the supplied copy with the hash recorded during this collection, not with an independently archived execution-time hash. The command-referenced original path was recovered, but exact historical index identity, actual atom identities/residue mapping, topology compatibility, trajectory/time mapping, selections and calculation execution remain unverified. Atom group names and counts are not proof of a correct matched-151 selection. No energies or trajectories were recalculated. No original simulation files were modified.

See adjacent as_submitted/ data and its documented numerical discrepancies. Complete reproduction will also require the original corresponding TPRs, trajectories, topology and force-field dependencies, and validation of all mappings. These files must not be treated as corrected calculations.
