# Historical ligand behavior — recovered submission-associated exports

**Important: three historical exports labeled CAF–MMK Rep2 are actually identical to the archived PAF–MMK Rep1 exports. They are not valid independent CAF measurements.**

## Coverage and selection of historical versions

This archive contains 54 recovered XVG exports (18 each for receptor-aligned ligand RMSD, ligand-fitted RMSD and minimum ligand–pocket distance). Pocket occupancy is derived from each distance series as 100 × count(distance ≤ 0.35 nm)/6001. 5FWJ refers to the metal-depleted apo-derived receptor. The coherent nested ligand-analysis plotting folder was selected because it reproduces 71/72 printed replica-level entries and 46/48 aggregate mean/sample-SD entries in submitted Tables S26/S29, including the erroneous CAF–MMK Rep2 entries. The other plotting-folder version and later corrected-pocket series are not substituted.

For 51 exports, the original recovered files are byte-identical to the currently accessible earlier Step 44BR/44BV archive under the same system and replica identity. The other three, historically labeled CAF–MMK Rep2, are byte-identical to PAF–MMK Rep1 (including the original headers attributing the source to PAF–MMK Rep1). They are isolated in CAF/MMK/historical_mislabeled_rep2_DO_NOT_USE_AS_CAF/ as documentary evidence only. The historical filenames are preserved. A distinct CAF–MMK Rep2 export set with CAF provenance exists and is retained separately for correction review; it is not released here as a validated correction.

## Known discrepancies

- CAF–MMK Rep2: all three underlying historical exports duplicate PAF–MMK Rep1, resulting in four affected reported replica metrics and their CAF aggregates. Matching the submitted table does not make these valid independent CAF results.
- CAF–DOL receptor-aligned RMSD Rep2: historical value 0.5376879466 nm versus the printed 0.5438 nm; aggregate mean and sample SD still agree at printed precision.
- CAF–DOL minimum distance: recovered three-replica mean 0.3141871212 nm and sample SD 0.0082629646 nm versus printed 0.284 ± 0.006 nm. The three printed replica means individually agree with the recovered exports.
- Historical pocket identity, atom selection and periodic-boundary processing require independent verification. Later corrected-pocket distance candidates are separate.

See HISTORICAL_TABLE_COMPARISONS.tsv for all submitted versus recovered comparisons; CAF–MMK aggregates are historical reconstructions only, not valid scientific CAF estimates.

## Format and privacy

All data series contain 6001 time points from 0 to 60 ns (nominal 10 ps interval). The two numerical columns are time (ns) and RMSD or minimum distance (nm) as labeled. Only the local root prefix in one header source-path comment per file has been redacted. Relative source identifiers, system/replica evidence and all numerical rows remain unchanged. FILE_MANIFEST.tsv records original recovered, reference and released SHA-256 hashes, including the cross-system identity warning. No trajectories were processed, and no numerical values or historical filenames were changed. The exact original plotting notebook provenance and full scientific analysis method remain to be established. Corrections and editor communication should be handled separately.
