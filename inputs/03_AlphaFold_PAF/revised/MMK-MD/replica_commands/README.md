# PAF–MMK: historical laboratory command records

This directory supplements the December 2026 revision archive with recovered laboratory command notes for all three replicas of the public AlphaFold-derived receptor (PAF)–MMK system. These are historical laboratory notes rather than validated executable scripts or runtime logs. Source notes are preserved except for substitution of the local directory prefix with `<MD_REVISION_ROOT>`. No simulation or numerical analysis was rerun to prepare this archive.

## Replica coverage

| Replica | File | Coverage |
| --- | --- | --- |
| 1 | [rep1_lab_commands_full.txt](rep1_lab_commands_full.txt) | Full recovered note: model/topology inspection, pre-ionization topology adjustment, ionization, minimization, preparation of index and temperature-coupling groups, equilibration and intended production |
| 2 | [rep2_lab_commands.txt](rep2_lab_commands.txt) | Replica preparation, intended NVT seed 22222, NVT/NPT equilibration and intended production |
| 3 | [rep3_lab_commands.txt](rep3_lab_commands.txt) | Replica preparation, intended NVT seed 33333, NVT/NPT equilibration and intended production |

The replica 1 note records nominal 0.15 M NaCl ionization with neutralization, 200-ps NVT/NPT equilibration, and planned 60-ns production. Its recorded equilibration and production launch options specify GPU PME. The NVT seed is not explicitly stated in this note. Replicas 2 and 3 also document planned 60-ns production. Intended seeds do not establish effective initial velocities or completed simulations.

## Provenance and input associations

- [FILE_MANIFEST.tsv](FILE_MANIFEST.tsv) records the original and released SHA-256 hashes, byte sizes and local path substitution counts for all three notes.
- [COMMAND_INPUT_LINKS.tsv](COMMAND_INPUT_LINKS.tsv) links nine NVT, NPT and production stages to the MDP, topology and index filenames in the previously verified December revision archive. Eight processed-MDP names agree literally. The replica 3 NPT note names `npt_PAF_015M_rep3_mdout.mdp`, whereas the archived candidate is named `npt_PAF_015M_rep3_mdout.md.mdp`. This documented filename difference does not establish identical contents or historical renaming; the archived input remains unchanged.
- [PREPARATION_INPUT_LINKS.tsv](PREPARATION_INPUT_LINKS.tsv) records nine replica 1 ion-preprocessing and minimization input/processed-MDP filename associations, including the minimization restraint-reference coordinate.
- [CROSS_SYSTEM_EM_INPUT_IDENTITY.tsv](CROSS_SYSTEM_EM_INPUT_IDENTITY.tsv) documents that the replica 1 PAF minimization command explicitly references the CAF_MMK/em.mdp path. The corresponding previously verified CAF and PAF archived EM MDP files share the same SHA-256 hash and size (798 bytes). This supports archived byte correspondence, but does not establish execution-time identity, suitability, compiled parameters, or active restraints.

## Reproduction limitations

The input links are filename/path associations, not proof of the commands executed, actual historical compiled TPR dependencies, or processed parameter contents. Commands to inspect restraints, velocities, logs or settings are not their actual outputs. Do not execute the historical notes directly or overwrite archived simulation files. Independent reproduction requires a validated workspace with resolved dependencies, actual TPRs and trajectories, and verified frame and selection mappings. No original files or numerical results were changed.
