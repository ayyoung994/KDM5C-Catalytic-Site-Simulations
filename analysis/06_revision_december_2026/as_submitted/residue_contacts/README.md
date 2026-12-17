# Historical residue contact occupancy — December 2026 revision

This archive preserves 36 recovered residue-contact plotting exports (18 per-residue minimum-distance series and 18 GROMACS 0.60 nm contact-count series) and two December 15 replica occupancy CSVs. All 36 original plotting exports are byte-identical to their archived calculation outputs, verified through the recorded GROMACS command paths. Local root prefixes in XVG comments were redacted, leaving numeric rows, legend ordering, relative source identifiers and command flags unchanged. Both CSVs retain their full original bytes, including the DOL 20–60 ns rows. Source/released digests are recorded in FILE_MANIFEST.tsv.

## Column mapping and contact definition

DOL raw exports contain 21 legend-labeled residue series plus time. MMK raw exports contain 22 residue series plus time because residue 495 is retained as an extra diagnostic column alongside the intended 21 residues. The original columns are all preserved; residue 495 is not included in the 21-residue table reconstruction. The 0.60 nm GROMACS contact counts are separate observables and are not used as the basis for 0.35 nm proximity occupancy. Occupancy is calculated from 6001 minimum-distance frames as 100 × count(distance ≤ 0.35 nm)/6001, following the 0–60 ns CSV definition. The named XVG legends establish the recorded residue-number mapping; actual atom membership, residue identity, PBC methodology and original figure-generation provenance still require independent validation.

## Submitted label discrepancy

The two tables contain 378 printed replica values. 360 match source residue numbers directly at printed precision; 18 more match when the second printed Cys512 row is mapped hypothetically to residue 515. The original table row order and repeated label are preserved in SUBMITTED_OCCUPANCY_AS_PRINTED.tsv. The CSV sources contain numeric residue identifiers, not independent proof of amino-acid identities. HISTORICAL_OCCUPANCY_COMPARISONS.tsv documents the explicit hypothesis and the 0.35 nm occupancy reconstructed from the corresponding source legend columns.

The December 16 DOL candidate is retained privately and is not substituted here. Its 189 parsed 0–60 ns rows agree exactly with the December 15 version, including the CSV row fields, although the full file hashes differ. No submitted labels, raw numerical rows or historical filenames were changed. Any validated correction should be documented and released separately.
