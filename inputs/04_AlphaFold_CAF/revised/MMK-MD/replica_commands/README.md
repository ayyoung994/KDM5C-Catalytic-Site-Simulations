# CAF–MMK replica 1: full recovered laboratory command note

December 2026 retrospective historical record. This is the original fuller laboratory command note supplied after the earlier November reconstructed CAF–MMK workflow archive. Local path prefixes are replaced with <MD_REVISION_ROOT>; the remaining original note bytes are retained. FILE_MANIFEST.tsv records source and released SHA-256 digests and path substitutions.

## What is documented

The note covers inspection of the existing CAF preparation; restoration of water/ion molecule counts in a separate pre-ionization topology; nominal 0.15 M NaCl and neutralization with ion-placement seed 20261105; ionization verification commands; corrected energy minimization; restraint and index inspection and preparation; 200-ps NVT and NPT equilibration; and preparation and initial launch of the planned 60-ns production run.

This source includes the initial production launch with -pme cpu (and -nb gpu). The earlier reconstructed protocol includes a recorded -pme gpu checkpoint continuation; the latter refers to the same replica, not an independent run. Preserve the two command records rather than substituting one for the other. Neither command note establishes successful execution or the precise historical runtime settings.

## Input associations

COMMAND_INPUT_LINKS.tsv links the recorded NVT, NPT and production MDPs, processed MDPs, topology and index names to paths in the previously verified December input archive. PREPARATION_INPUT_LINKS.tsv separately links the recorded ion preprocessing and minimization input filenames. All associations are filename/path checks rather than proof of historical byte-level inputs, actual molecule counts, TPR selections or completed trajectories.

The earlier reconstructed protocol and helpers remain additional context; the original initial launch was missing from that earlier draft, which this note supplements. Replica 2 and replica 3 original laboratory notes are stored in the parent historical_replica_commands directory. The ion placement seed is not the NVT random velocity seed; distinct actual replica velocities must be established from separate effective input/TPR evidence.

This is reference material, not executable instructions. Do not run the source notes against existing or active simulation directories. No original input or output was modified, no simulation command was executed and no new numerical dataset was generated.
