# CAF–MMK: historical laboratory command records

This directory supplements the December 2026 revision archive with recovered laboratory command notes for all three replicas of the custom AlphaFold-derived receptor (CAF)–MMK system. These are historical command notes, not validated executable scripts or runtime logs. The notes are preserved except for substitution of the local directory prefix with `<MD_REVISION_ROOT>`. No simulation or numerical analysis was rerun to prepare this archive.

## Replica coverage

| Replica | File | Coverage |
| --- | --- | --- |
| 1 | [rep1_lab_commands_full.txt](rep1_lab_commands_full.txt) | Full recovered note: preparation inspection, pre-ionization topology adjustment, ionization, minimization, restraint and index preparation, equilibration and initial production launch |
| 2 | [rep2_lab_commands.txt](rep2_lab_commands.txt) | Replica preparation, intended NVT seed 22222, NVT/NPT equilibration and intended production |
| 3 | [rep3_lab_commands.txt](rep3_lab_commands.txt) | Replica preparation, intended NVT seed 33333, NVT/NPT equilibration and intended production |

Two supplied replica 3 attachments were byte-identical in the prior recovery audit; one copy is retained. The replica 1 note records nominal 0.15 M NaCl ionization with neutralization, ion-placement seed 20261105, 200-ps NVT and NPT equilibration, and planned 60-ns production. Its ion-placement seed is not an NVT velocity seed, which is not explicitly stated in the replica 1 note. Replicas 2 and 3 also document planned 60-ns production. Intended seed values do not establish effective velocity arrays.

## Initial production and checkpoint continuation

The recovered replica 1 note documents initial production launch using `-nb gpu -pme cpu`. The earlier [reconstructed workflow](../reconstructed_workflow/) includes a recorded checkpoint continuation with `-pme gpu` for the same replica, not an independent simulation. Both records remain available as distinct historical evidence; neither proves execution, successful completion or the precise historical runtime settings.

## Provenance and input associations

- [FILE_MANIFEST.tsv](FILE_MANIFEST.tsv) records original and released SHA-256 hashes, byte sizes, local path substitution counts and duplicate-attachment decisions for the three notes.
- [COMMAND_INPUT_LINKS.tsv](COMMAND_INPUT_LINKS.tsv) links nine NVT, NPT and production stages to the MDP, topology and index filenames in the previously verified December revision archive. All nine recorded processed-MDP filenames agree literally with the archived candidates.
- [PREPARATION_INPUT_LINKS.tsv](PREPARATION_INPUT_LINKS.tsv) records seven replica 1 ion-preprocessing and minimization input/processed-MDP filename associations with the previously verified archive.

## Reproduction limitations

The input associations are filename/path checks, not proof of actual execution, historical byte-level inputs, molecule counts, compiled TPR dependencies, or actual processed parameters. Commands to inspect restraints, logs, velocities or settings do not establish their outputs. Do not execute these historical notes directly or overwrite archived simulation files. Independent reproduction requires a validated workspace, resolved dependencies, actual TPRs and trajectories, and verified frame and selection mappings. No original inputs or numerical outputs have been modified.
