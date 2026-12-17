# Recovered GROMACS analysis command and script evidence

December 2026 revision — historical recovery archive, not a corrected executable workflow.

This directory contains four recovered analysis source candidates and four recovered audit/command records. Source-code candidates are deliberately stored as non-executable text (`.sh.txt` or `.py.txt`). Local path prefixes were replaced with explicit placeholders only. All other original bytes, including selections, numeric parameters, and historical comments, were preserved. Original and released SHA-256 digests and substitution counts are in `FILE_MANIFEST.tsv`. Do not execute these files directly.

## Selection and provenance limitations

- Step 42C Pocket21 RMSF candidates (MMK and DOL) specify a historical residue set containing Ser495 and excluding Arg68; their default window is 20–60 ns, with a selectable 0–60 ns window. They do not implement the intended Arg68-containing corrected set.
- Step 44B documents the 0–60 ns JmjC Matched151 RMSF workflow and reads historical pocket RMSF profiles from Step 42C. The historical pocket selection is distinct from the JmjC selection.
- The recovered Step 43 pocket RMSD/Rg candidate also specifies Ser495 rather than Arg68. It retains `PILOT_ONLY = True`, so the recovered text alone is not proof that this exact script was used in the full 18-replica analysis. The recovered published historical profile exports and this candidate must not be represented as corrected Pocket21 results.
- Step 4A and 4C records are recovered command/parameter audit material for the 5FWJ apo MMK system, not installation-ready simulation workflows.
- Step 41H2 is legacy RMSF provenance evidence; Step 42C's six-system audit record describes the earlier 20–60 ns window and is supplied for context only, not as a submitted 0–60 ns result.

`XVG_HEADER_COMMAND_CANDIDATES.tsv` preserves 64 command lines from the GH11B frozen plotting-input candidate collection, with local path prefixes replaced. These are header-reported commands from mixed candidate exports, not an asserted one-to-one mapping to the released datasets or submitted figures. The separate later-analysis snapshot was excluded from this table. Headerless exports cannot supply original command evidence.

The privately retained broad directory/file listing was excluded because it is unnecessary for reproduction and contains local account metadata. Third-party software and unverified later corrected workflows are not redistributed here.

## Reproduction status

These historical records document methods and discrepancies and are not proof of scientifically correct selection, actual command execution, or end-to-end reproducibility. Consult the submission-associated data and visualization notebooks alongside their documented limitations. Corrected selections, verified input mappings, and runnable workflows must be released separately after validation. Original simulation binaries and trajectory-dependent atom selections remain necessary for independent reruns.
