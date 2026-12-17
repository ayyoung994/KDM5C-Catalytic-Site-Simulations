# JmjC and historical pocket RMSF — recovered submission-associated exports

## Coverage

36 residue-indexed RMSF profiles are retained for the December 2026 submission: 18 matched JmjC profiles (151 residue identifiers within the 468–634 interval) and 18 historical 21-residue pocket profiles, one per replica for each of the six receptor–ligand systems. 5FWJ denotes the metal-depleted apo-derived system, not the historical holo system. All files retain their recovered filenames and exact bytes.

## JmjC RMSF

All 18 replica-level mean RMSF values and all six aggregate means and three-replica sample SDs match submitted Tables S24 and S27 at their shown precision. Each selected file is also byte-identical to its currently accessible Step 44B counterpart. Two author-supplied 5FWJ Rep1 JmjC RMSF files (MMK and DOL) have matching hashes with the recovered exports.

## Historical pocket RMSF — selection discrepancy

The pocket21_as_plotted subdirectories preserve the historical 21-residue profiles associated with the submitted figures. All 18 profiles match corresponding Step 44B exports at the exact decimal-value and residue-order level. Different formatting prevents exact byte matches; the original recovered bytes are preserved. Two author-supplied 5FWJ Rep1 pocket profiles (MMK and DOL) have matching hashes with these recovered files. Direct original plotting-file identity has not been independently established for all replicas.

The recovered profiles contain residue numbers:
440, 442, 443, 495, 496, 501, 503, 510, 511, 512, 514, 515, 516, 517, 522, 524, 532, 534, 602, 614, 616.

The common pocket defined by the submitted manuscript Section 2.2.3 and the intersection of the three selected pockets listed in submitted Supplementary Table S7 instead contains:
68, 440, 442, 443, 496, 501, 503, 510, 511, 512, 514, 515, 516, 517, 522, 524, 532, 534, 602, 614, 616.

Thus historical profile identifiers include Ser495 rather than Arg68. This discrepancy is disclosed here; the files must not be interpreted as validated RMSF profiles of the manuscript-defined common Pocket21. Corrected data are a separate pending post-submission analysis. No residue labels or numerical values have been changed.

## Format and provenance limitations

All 36 recovered exports lack original XVG headers. Their 0–60 ns association is supported by source-directory naming and Step 44B correspondence; the RMSF rows themselves represent residues, not time frames, and do not independently establish trajectory coverage, fitting, PBC processing or atom selections. RMSF units are nm as reported in the submitted manuscript. See FILE_MANIFEST.tsv for the ordered identifiers, source/release hashes, comparison results and provenance status.

No trajectory processing or recalculation was performed while preparing this archive.
