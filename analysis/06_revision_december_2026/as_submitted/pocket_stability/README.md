# Pocket stability — recovered submission-associated exports

## Dataset coverage

This directory preserves 36 historical pocket time-series exports from the December 2026 revision: 18 pocket C-alpha RMSD profiles and 18 pocket radius-of-gyration (Rg) profiles across six receptor–ligand systems (5FWJ, PAF and CAF with MMK-derived ligand or DOL), each with three replicas. 5FWJ denotes the metal-depleted apo-derived system. Original filenames, including the 5fwj_apo designation, are retained.

## Numerical and source comparisons

All 36 recovered plotting-folder exports are byte-identical to their currently accessible Step 43BC counterparts. All 36 replica means, 12 three-replica means and 12 sample SDs agree with submitted Tables S25 (MMK-derived) and S28 (DOL) at the printed precision. Byte agreement includes all columns, not only the metric column. The original plotting notebook inputs have not been independently established for every figure.

All 36 files contain 6001 rows on a complete 0–60 ns time grid at nominal 10 ps intervals. RMSD files have two columns; Rg files have five columns. Column 2 is the reported total metric in nm. Rg retains the additional three original columns without alteration. These headerless exports do not independently establish all column definitions, units, atom selections or processing commands; units follow the submitted tables and the recovered time values.

## Historical pocket selection

The historical Pocket21 RMSF archive documents a discrepancy between its residue identifiers (Ser495 present, Arg68 absent) and the manuscript-defined common Pocket21. It is not yet established whether the same discrepancy applies to these RMSD/Rg calculations. Step 43BC source names describe C-alpha RMSD and heavy-atom Rg (mass-based or TPR-associated naming), but filenames and numerical agreement alone cannot establish residue membership, actual atom selection, weighting, reference or PBC processing. These are preserved historical results, not validated or corrected Pocket21 calculations.

Any verified correction should be released separately with its selection and analysis provenance. No trajectory processing, numerical edits or residue relabeling were performed during this staging. See FILE_MANIFEST.tsv for source and released digests, numerical comparisons and coverage.
