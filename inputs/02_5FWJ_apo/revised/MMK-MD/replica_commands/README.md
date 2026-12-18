# 5FWJ apo-derived–MMK: historical laboratory command records

This directory supplements the December 2026 revision archive with recovered laboratory command notes for all three replicas of the seven-fragment, metal-depleted 5FWJ apo-derived receptor–MMK system. The notes are historical command records, not validated executable workflows or runtime logs. They are preserved except for substitution of the local directory prefix with `<MD_REVISION_ROOT>`. No simulations or numerical analyses were rerun to prepare this archive.

## Replica coverage

| Replica | File | Coverage |
| --- | --- | --- |
| 1 | [rep1_lab_commands_full.txt](rep1_lab_commands_full.txt) | Full recovered note: fragment and topology preparation, ligand addition, solvation, ionization, parameter patch, minimization, equilibration and planned production |
| 2 | [rep2_lab_commands.txt](rep2_lab_commands.txt) | Replica preparation, intended NVT seed 22222, NVT/NPT equilibration and planned production |
| 3 | [rep3_lab_commands.txt](rep3_lab_commands.txt) | Replica preparation, intended NVT seed 33333, NVT/NPT equilibration and planned production |

The replica 1 note records 200-ps NVT and NPT equilibration and the intended 60-ns production run. Its original size is 20,363 bytes (912 lines), distinct from the earlier 17,021-byte (742-line) note in the separate reconstructed workflow draft. The earlier draft remains archived for historical context. Its SHA-256 is `c22a44a343af3b07e17dca15e0b977704a8e8b3d8c6597919e10d7a3ce10d953`.

Replicas 2 and 3 also document planned 60-ns production. Written seed values do not establish effective initial velocities. The replica 1 note does not explicitly state its NVT seed; this directory does not infer it from other replicas.

## Provenance and input associations

- [FILE_MANIFEST.tsv](FILE_MANIFEST.tsv) records the original and released SHA-256 hashes, byte sizes and local path substitution counts of all three notes.
- [COMMAND_INPUT_LINKS.tsv](COMMAND_INPUT_LINKS.tsv) links nine NVT, NPT and production stages to the MDP, topology and index filenames in the previously verified December revision input archive. These are filename/path associations, not proof of executed commands, exact historical compiled TPR dependencies or actual processed parameters. Replica 1 processed-MDP associations were not independently established in the source link table.
- [PARAMETER_TEXT_IDENTITY.tsv](PARAMETER_TEXT_IDENTITY.tsv) records two independently reconstructed text identities from the full replica 1 note: the local THR463–PRO464 proper-dihedral patch and the final ion-placement MDP. The recorded patch literal and final ion MDP heredoc with the recorded subsequent text substitution were decoded without running source commands. Both match the corresponding previously verified archived parameter files in SHA-256 and byte size. These findings do not validate their scientific appropriateness; the archived simulation inputs have not been replaced.

The separate [reconstructed workflow](../reconstructed_workflow/) is retained as historical context. It is not a replacement for the original command notes.

## Reproduction limitations

Do not execute these historical notes directly or overwrite archived simulation files. A validated reproduction workspace must resolve the original directory layout, effective parameters and TPR dependencies, replica initialization, trajectory duration, and analysis selections. Commands that inspect logs or check outputs do not establish successful execution or convergence. This archive does not independently establish original plotting provenance or scientific validity.
