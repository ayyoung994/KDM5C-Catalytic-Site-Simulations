# PAF–MMK replica 2 and replica 3 laboratory command records

Supplement to the December 2026 revision archive. These are the supplied November laboratory command notes, not reconstructed executable scripts and not runtime logs. The source note bytes are preserved except for substitution of the local path prefix with <MD_REVISION_ROOT>. FILE_MANIFEST.tsv records the input and released hashes, and the redaction count.

Each note records replica preparation, a distinct intended NVT seed (22222 for replica 2 and 33333 for replica 3), NVT and NPT grompp/mdrun commands, and creation and launch of the planned 60-ns production run. A distinct seed written in a command is not proof of the effective NVT velocity state. The notes include commands to inspect runtime logs and check existing outputs; such commands are not actual completion or convergence evidence.

These notes cover replicas 2 and 3. No replica-1 command record is included in this supplemental archive. The replica-3 NPT note names npt_PAF_015M_rep3_mdout.mdp, whereas the earlier verified GitHub archive contains npt_PAF_015M_rep3_mdout.md.mdp. This is a filename difference; file identity or historical renaming is not established. The existing archive is left unchanged.

COMMAND_INPUT_LINKS.tsv cross-references the recorded MDP, topology and index filenames to files in the previously verified December GitHub input archive. These are filename/path associations only; the exact historical TPR dependencies, processed parameter contents, and input-to-output mapping require independent verification. No original files have been edited, no GROMACS commands were executed and no new simulations or analysis results are claimed.

Do not execute the notes directly or overwrite archived input files. A new validated reproduction workspace must resolve the original file layout and check the actual effective parameters, trajectory duration, replica initialization and scientific selections.
