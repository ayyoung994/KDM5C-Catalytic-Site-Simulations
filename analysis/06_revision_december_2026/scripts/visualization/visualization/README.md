# Historical Python/Colab analysis and visualization notebooks

These notebooks preserve the recovered historical analysis and plotting code associated with the December 2026 manuscript revision. They are archived for transparency, not presented as a corrected scientific workflow or as proof of the exact submitted figure provenance.

## Contents

| Notebook | Scope | Original code cells | Required external inputs |
|---|---|---:|---:|
| MD_Analysis_DOL.ipynb | DOL stability, RMSF, pocket and ligand metrics, contact heatmaps | 16 | 91 |
| MD_Analysis_MMK.ipynb | MMK stability, RMSF, pocket and ligand metrics, contact heatmaps | 19 | 93 |
| KDM5C_MMGBSA_MMK_DOL.ipynb | Historical nominal 0–60 ns MM/GBSA summaries and visualization | 5 | 18 |

The MM/GBSA notebook's original recovered filename included a (1) suffix, removed only from the public filename.

## Publication changes and provenance

All 40 original code cells and all 57 original Markdown cells are retained unchanged and in their original order. One clearly identified archive-notice Markdown cell was added to each public copy. Stored cell outputs (including historical figures and numerical displays), execution counters and Colab session metadata were removed to avoid disclosing local metadata, confusing prior results with fresh execution, and inflating archive size. Cell IDs and notebook-format metadata were normalized. Original output-bearing notebooks are retained separately, unchanged. NOTEBOOK_FILE_MANIFEST.tsv records the original and released SHA-256 digests and the ordered original-cell source digest (canonical JSON of ordered cell type/source pairs, UTF-8, keys sorted, compact separators, excluding the new notice).

The notebooks were checked for source integrity, basic JSON structure, source-code syntax, common privacy-related source patterns, and input filename correspondence. They were not newly executed end-to-end. Removing saved outputs is not a numerical correction.

## Input files and execution context

HISTORICAL_NOTEBOOK_INPUT_MAP.tsv lists 202 required external file-name mappings: 180 XVG series, 18 historical MM/GBSA DAT exports, and 4 contact CSVs. The earlier archive audit verified repository identities for 200 mapped files; two subsequently collected support CSVs are under supporting_inputs/ (see its separate manifest for hashes). Their local supporting-input collection passed and upload was reported; remote verification remains separate. These mappings are archive candidates based on recovered filenames and metrics, not proof of the exact historical Colab input bytes. Some repository files were renamed or had metadata redacted while conserving numerical rows. Optional older MMK mean-trace comparison CSVs are not mapped; the notebook permits them to be absent. Generated CSVs and images created within the notebooks are intermediate outputs, not separate required external inputs.

Historical notebooks use /content in Google Colab. For historical-reconstruction review only, place copies of relevant archived files in an isolated Colab working directory, using the names in the Expected_Colab_filename column. Use the repository-relative paths and check hashes against the appropriate manifest. The source code expects filenames with exact case and may reject duplicates. Do not automatically stage or rename the whole alias map: some rows correspond to known mislabeled inputs. Use a separate corrected workflow and independently validated selections/replica identities to produce scientific results.

The imported non-standard packages are NumPy, pandas, Matplotlib, IPython, and Pillow (MD notebooks). Exact original package versions and complete runtime environment were not independently recovered. These notebooks analyze processed numerical exports; they do not run GROMACS or gmx_MMPBSA or reproduce trajectory processing.

## Known issues requiring independent validation/correction

- **CAF–MMK replica 2 ligand behavior:** the three historically identified inputs match PAF–MMK replica 1 byte for byte. The archive retains them under an explicit historical-mislabel directory. Do not interpret these as true CAF replica 2. The historical JmjC RMSD visualization source also differs from the recovered table-associated series; exact figure provenance needs review.
- **Pocket21:** the historical RMSF series used Ser495 rather than intended Arg68. Pocket structural and ligand-distance selections/PBC, and reported panel-label inconsistencies, require independent review. Historical and corrected data must not be conflated.
- **CAF–DOL:** the recovered Rg replica 2 series and some ligand metrics differ from the submitted printed values/aggregates.
- **Residue contacts:** numerical agreement with historical tables does not resolve the duplicate Cys512 row-label hypothesis or confirm amino-acid names. The two extra MMK support CSVs are preserved for historical analysis consistency, not proof of valid selections.
- **MM/GBSA:** the historical nominal 0–60 ns exports contain 601 frames per replica. The notebook's saved summaries agree with most submitted entries, including all 18 replica total means at printed precision. The saved summaries differ from two submitted component means: PAF–MMK EEL (−21.19 vs submitted −21.29) and 5FWJ–MMK GSOLV (14.92 vs submitted 14.29), in kcal/mol. Other aggregate differences were compatible with using rounded replica means. Original trajectory/frame mapping and scientific parameterization remain to be independently verified.

These notices preserve the known distinction between the submission-associated record and subsequent scientific corrections. Neither this release nor a hash match establishes scientific validity, exact original plotting state, or end-to-end reproducibility.
