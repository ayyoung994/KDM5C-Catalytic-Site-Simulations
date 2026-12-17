# Recovered MM/GBSA command records — nominal 0–60 ns / 601 frames

December 2026 revision — historical evidence, not an executable or scientifically validated workflow.

The 18 command records cover the six receptor–ligand systems (5FWJ, PAF, CAF × DOL/MMK), three replicas each. They were recovered from the directories associated with the archived 601-frame results, whose 18 replica TOTAL means agree with the submitted values at printed precision. The commands retain their original options (including group pair `-cg 1 2`); only local path prefixes are replaced. For PAF–DOL replica 1, the historical configuration filename is `mmpbsa_full_601.in`; for the other records it is `gb_full601.in`.

Six additional earlier PAF/CAF DOL preparation audit records are provided in `preparation_context/`. They document nominal 601-frame preparation and recorded distance/overlap checks; they are not asserted to be the exact preparation inputs consumed by the later energy commands.

The original and released hashes and path substitutions are recorded in `FILE_MANIFEST.tsv`. No energy values were recalculated or modified. Historical 20–60 ns energy result sets and pilot input files are not included as submitted 0–60 ns results. Some historical full-window commands refer to trajectories or selection files with pilot-related names; their names and arguments are preserved rather than relabeled.

The named calculation configuration files and command-referenced index files are not included in this release. Their candidate paths require a separate identity and group review. Original TPRs, XTCs, topology dependencies, force-field files and actual frame/time mapping also remain necessary for independent reproduction. Command records do not establish that these exact commands were executed, nor validate selections or parameterization. Read the adjacent historical-data README for the submitted table discrepancies.
