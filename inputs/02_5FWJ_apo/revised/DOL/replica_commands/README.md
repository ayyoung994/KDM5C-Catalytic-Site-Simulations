# Corrected seven-fragment 5FWJ apo-derived–DOL historical laboratory command records

December 2026 revision — recovered laboratory notes for all three replicas. Here apo-derived denotes the metal-depleted receptor used in the DOL complex, not ligand-free production MD.

The three supplied original notes retain their original content and line endings, except that the local path prefixes are replaced by <MD_REVISION_ROOT> and <MD_ROOT>. They are stored as reference text, not executable workflows or runtime logs. Original and released SHA-256 hashes are in FILE_MANIFEST.tsv.

## Coverage

- Replica 1: checks of the historical DOL pose against the corrected receptor, ligand coordinate/order handling, seven-fragment topology setup, solvation, ion placement, restraint/index preparation, initial energy minimization and the later matched energy minimization, NVT/NPT and planned 60-ns production.
- Replicas 2 and 3: shared matched-minimized starting structure and intended independent NVT initialization, then NVT/NPT and planned 60-ns production. The notes specify the intended NVT seeds 11111, 22222 and 33333 for replicas 1, 2 and 3 respectively.

The initial and matched EM stages remain distinct. The notes include an earlier EM parameter example and a later copy/check of the MMK EM parameter input; the latter checks for 2.0 nm electrostatic and van der Waals cutoff values. These are EM-stage note assertions, not verified production settings. Refer to the actual archived MDP and independently validated TPR for effective parameters; do not substitute settings from this narrative.

All nine NVT, NPT and production grompp commands reference the MDP, topology, fixed index and processed MDP filenames present in the previous verified archive. COMMAND_INPUT_LINKS.tsv records filename/path associations and recorded TPR/run prefixes. PREPARATION_INPUT_LINKS.tsv separately identifies the ion-placement and initial/matched minimization candidates and earlier intermediate files not present in that previous verified archive. The matched stage's MDP variable was resolved from the recorded assignment in the note; the note itself is unchanged. No earlier exploratory files were added or substituted for actual archived final inputs.

## Limitations

Commands to inspect convergence, completion, warnings or trajectories are not their outputs. Intended seed assignments are not proof of the effective initialized velocities. The recovered command notes do not establish actual execution, successful completion, terminal chemistry, exact TPR dependencies, scientific validity, or full computational reproducibility. The corrected preparation should not be conflated with post-submission corrected analysis results, which require separate validation. No simulation commands were executed, no original files changed and no new numerical results generated.

Do not run the source notes against existing simulation directories. A separate reproduction workspace must verify the actual input dependencies and compiled simulation settings.
