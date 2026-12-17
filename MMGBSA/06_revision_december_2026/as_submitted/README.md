# Historical MM/GBSA energy datasets — December 2026 revision

This archive contains recovered 0–60 ns MM/GBSA outputs for six receptor–ligand systems (metal-depleted apo-derived 5FWJ, PAF and CAF, each with MMK-derived ligand or DOL), three replicas per system. For each replica, the original total-energy timeline CSV, gmx_MMPBSA summary DAT and four-section per-frame energy CSV are retained. The timeline labels cover 0–60 ns at 100 ps intervals (601 frames). The 20–60 ns historical analysis is not included because this archive is limited to the submitted 0–60 ns results.

The archived timeline and per-frame delta totals agree for all 18 replicas. The complex minus receptor minus ligand total and gas/solvation component identities agree to the precision of the stored energies (maximum residual approximately 0.01 kcal/mol). REPLICA_ENERGY_MEANS.tsv contains arithmetic means across the 601 stored delta-energy records. For Tables S31–S33, the aggregate means and sample SDs are calculated across the three replica means, rather than pooling frames. Energy values are expressed in kcal/mol.

## Comparison with the submitted supplementary tables

All 18 individual replica total-energy values agree with Table S31 at printed precision. Of the 114 compared printed values, 95 match directly, including the 18 replica totals; 17 additional values are compatible with rounding the individual replica means to two decimals before calculating the three-replica aggregate. This compatibility is a numerical observation, not proof of the original rounding procedure. SUBMITTED_TABLE_COMPARISONS.tsv preserves the submitted values, recovered values and explicit rounded-first comparisons. No submitted values were overwritten.

Two Table S32 component means remain discrepant beyond that rounding hypothesis:

| System | Component | Submitted | Recovered from historical per-frame exports |
| --- | --- | ---: | ---: |
| PAF–MMK | EEL | -21.29 | -21.19 |
| 5FWJ–MMK | GSOLV | 14.29 | 14.92 |

These are documented as discrepancies requiring review, not silently repaired. Any correction to the supplementary tables should be documented separately with the corresponding author/editor.

## Scope of verification

All stored energy records are historical exports, not new MM/GBSA calculations. No cross-replica exact duplicate delta-total profiles were detected. The source file identities, archived frame labels and internal energy checks do not independently establish the actual trajectory-to-frame mapping, original figure inputs, receptor/ligand and atom selections, parameterization, GB settings or scientific validity. The archive does not claim an experimental binding affinity or a complete stand-alone rerun package. Additional simulation and analysis provenance should be supplied separately where required.

## File integrity

All 54 source hashes matched the frozen snapshot, live files and previous GH10D audit. 36 files retain their full original bytes; 18 files have only local path root redactions in metadata. All archived numerical energy records remain unchanged. See FILE_MANIFEST.tsv for original and released hashes and relative source identifiers.
