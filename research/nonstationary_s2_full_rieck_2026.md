# Follow-up: nonstationary atlas scale systems and full Rieck cohort (14 November 2026)

This is an **application-level cross-reference** to the mathematically developed article and experimental benchmark in the companion research repository. It supplements rather than replaces the existing HIG image-topology interpretation.

## Main theoretical advance

For a declared incidence matrix A and invertible scale-dependent matrices L_s and R_s, the two-term chain complexes with d_s = L_s A R_s have exact ascending chain maps (L_{s+1} L_s^{-1}, R_{s+1}^{-1} R_s) and inverse descending chain maps. Every admissible path between fixed levels gives the same chain isomorphism by telescoping. Choosing L_s and R_s as positive diagonal functions of shortest-distance atlas-masked correlation energies makes the maps scale- and participant-dependent.

**Limitation:** This is a weighted, nonstationary *gauge-transported* chain system. Its homology is constant up to isomorphism, so no changes in Betti numbers follow. It is not equivalent to HIG homology of the pixel/voxel layout of a correlation matrix. A strictly binary hypergraph-incidence category may require a separate verification of permissible coefficients.

See the formal [theory section](https://github.com/volumetrica/alternating-hypergraph-scales-amai/blob/research/atlas-geometric-tsf-s2-20261113/sections/nonstationary_atlas_s2.tex) and [full manuscript](https://github.com/volumetrica/alternating-hypergraph-scales-amai/blob/research/atlas-geometric-tsf-s2-20261113/manuscript/atlas_geometric_s2_draft.tex) in the linked (private) repository.

## Full-cohort benchmark, first exploratory run

A GitHub Actions run on the 144-participant / 432-matrix public Rieck Schaefer-100 dataset finished successfully on 2026-11-14: [execution and aggregated output](https://github.com/volumetrica/alternating-hypergraph-scales-amai/actions/runs/43635415554). The response to classify was three *task conditions* (0/1/2-back), not a clinical diagnosis.

Using participant-grouped nested 5x3 CV (two outer repetitions) and ridge classification, mean balanced accuracies were:

| Feature set | BACC |
| --- | ---: |
| Global mean/RMS | 0.358662 |
| Anatomical-distance shells | 0.448235 |
| Global + shells | 0.447085 |
| Geometry-weight transport summaries | 0.361494 |
| Degree-preserving randomized anatomical shells | 0.334360 |

This does not constitute a statistically significant advantage, a broad randomization null distribution, or clinical performance evidence. The frozen anatomy, ROI mapping, basic data QC and grouped splits are documented in the companion runner. The outcome reports task classification only, and does not imply that these descriptors improve HIG classification.

## Next discriminating experiments

Compare HIG matrix-image descriptors against atlas shell descriptors and mixed HIG+shell features under **identical participant-grouped splits** and training-only preprocessing. Explicitly test ROI-order sensitivity for HIG matrix-image topology and invariance under simultaneous row/column atlas permutations for graph-based shell descriptors. Use multiple anatomy randomizations and independent cohorts before claims of added predictive value.

**No raw participant matrices or clinical identifiers have been committed to either research repository.**

## 15 November extension: noninvertible s² transitions and stronger anatomy controls

The companion research manuscript now includes an exact [rank-varying theorem](https://github.com/volumetrica/alternating-hypergraph-scales-amai/blob/research/atlas-geometric-tsf-s2-20261113/sections/rank_varying_noninvertible_s2.tex): nonzero noninvertible projection transitions satisfy the algebraic scale-path identities while a two-term complex's differential changes rank, permitting genuinely varying Betti numbers. The construction requires a declared hypergraph incidence and a **noncanonical** choice of an invariant rank subspace; these Betti numbers must not be presented as order-independent HIG features of a correlation matrix. The theorem has passed [exact synthetic checks](https://github.com/volumetrica/alternating-hypergraph-scales-amai/blob/research/atlas-geometric-tsf-s2-20261113/experiments/atlas_geometric_s2_extension/test_rank_varying_s2.py).

A new full-cohort [five-rewiring matched benchmark](https://github.com/volumetrica/alternating-hypergraph-scales-amai/actions/runs/43658223336) examined additional anatomical null graphs. For 144 participants and three task conditions, the shell descriptor obtained pooled OOF BACC 0.447917, versus global mean/RMS 0.358796. The subject-level paired contrast was +0.089120 (conditional 4,000-draw bootstrap interval [0.040509,0.137731]); against the **mean of five independently rewired degree-preserving anatomical graphs**, +0.071065 ([0.028472,0.114583]). These intervals are conditional on fitted exploratory models; they are **not confirmatory significance evidence** or independent cohort validation. Source and aggregates: [MULTINULL_RESULTS.md](https://github.com/volumetrica/alternating-hypergraph-scales-amai/blob/research/atlas-geometric-tsf-s2-20261113/experiments/atlas_geometric_s2_extension/MULTINULL_RESULTS.md).

This extension does not report that any new rank-varying s² descriptor has been evaluated on participants; the robustness result concerns the **anatomical distance-shell features**, not the new theorem's Betti features.

## 15 November: canonical spectral Betti negative control

The [canonical spectral model](https://github.com/volumetrica/alternating-hypergraph-scales-amai/blob/research/atlas-geometric-tsf-s2-20261113/sections/canonical_spectral_betti_s2.tex) uses complete adjacency eigenspace projectors to remove arbitrary eigenvector-basis choices and is equivariant under simultaneous atlas ROI permutations. Its Betti vector is a **deterministic transform of cumulative atlas-shell energy fractions**, and therefore cannot add independent information beyond those fractions.

The [full-cohort Rieck grouped evaluation](https://github.com/volumetrica/alternating-hypergraph-scales-amai/actions/runs/43707176430) found mean out-of-fold task-state BACC 0.342593 for Betti alone, 0.388889 for normalized energy fractions and 0.447917 for full anatomical shells. Adding Betti to the full shells decreased BACC to 0.435185 (paired -0.012731, exploratory conditional interval [-0.039352, 0.013918]). The negative incremental finding is documented in the [research report](https://github.com/volumetrica/alternating-hypergraph-scales-amai/blob/research/atlas-geometric-tsf-s2-20261113/experiments/atlas_geometric_s2_extension/SPECTRAL_BETTI_RESULTS.md). These are **not HIG matrix-image homology measurements**, nor clinical-label classification results.

Next HIG-specific validation should compare HIG incidence-image descriptors, anatomy-shell features and their combination on identical grouped folds. No such HIG + spectral Betti real-data run is claimed here.

## 15 November: direct functional H0/H1 (distinct from HIG image homology)

The companion project has now defined **direct signed functional-connectome flag complexes** from each 100x100 correlation matrix, separately thresholding positive and negative connections at fixed strengths 0.35, 0.50 and 0.65. Vertices represent atlas ROIs; edges represent significant *by predeclared magnitude threshold*, not a hypothesis-test significance claim; triangles are filled as 2-simplices. Ordinary H0 and H1 over F2 are computed on those clique-complex 2-skeleta. These topological invariants are **of the functional graph**, not the HIG image resulting from pixel-level matrix embedding and not of the anatomical atlas contact graph.

[Successful full 144-subject/432-matrix grouped experiment](https://github.com/volumetrica/alternating-hypergraph-scales-amai/actions/runs/43740567282):
- anatomical shells alone: pooled out-of-fold BACC **0.447917**;
- direct signed functional Betti alone: **0.349537**;
- anatomical shells plus direct Betti: **0.466435**;
- anatomical shells plus nonhomological graph counts: **0.456019**;
- shells plus graph counts plus Betti: **0.461806**.

The paired shells+Betti minus shells delta is **+0.018519** (participant-cluster conditional interval [-0.016204, 0.052083]). Incremental Betti beyond shells and combinatorial counts is **+0.005787** (interval [-0.017361, 0.028935]). Both intervals include zero. Thus **the observed improvement is not confirmatory**, and no intrinsic contribution of HIG image homology has been measured.

The source code, predeclared thresholds, synthetic topological checks, and [research report](https://github.com/volumetrica/alternating-hypergraph-scales-amai/blob/research/atlas-geometric-tsf-s2-20261113/experiments/atlas_geometric_s2_extension/FUNCTIONAL_FLAG_RESULTS.md) are available in the companion private repository.

The next scientifically discriminating experiment should compare HIG image homology, direct graph flag homology, and atlas-geometric shells with identical participant-grouped data splits and controls. Care is needed: ROI permutation is a simplicial relabeling for graph homology, but changing the matrix image layout can change HIG image homology.

## 16 November: complete functional persistent homology, not HIG matrix-image homology

The companion manuscript now defines [complete signed H0/H1 flag persistence](https://github.com/volumetrica/alternating-hypergraph-scales-amai/blob/research/atlas-geometric-tsf-s2-20261113/sections/direct_functional_persistence.tex) directly on the functional connectome, separately for positive and negative threshold edges. It records finite positive-duration lifetimes (including finite-only persistent entropy), and `right-censored` essential bars as **separate counts**. This is a genuine persistence-module construction for signed functional graphs, but it is **not** the HIG homology of the correlation-matrix image or the anatomy-contact graph.

A complete public Rieck experiment (144 participants, 432 matrices) has been [verified in GitHub Actions](https://github.com/volumetrica/alternating-hypergraph-scales-amai/actions/runs/43775110798). Pooled participant-grouped out-of-fold BACC: global 0.358796, anatomical shells **0.447917**, full signed persistence 0.344907, anatomical shells plus full persistence **0.402778**, shell features plus combinatorial controls 0.456019, all three 0.425926. Adding full persistence to shells gave paired **−0.045139**, conditional subject-cluster bootstrap interval **[−0.086806, −0.005787]**. This result is exploratory, not an independent confirmatory test and not a clinical diagnosis.

The earlier fixed-threshold direct flag Betti snapshots yielded a *positive but inconclusive* shells+Betti difference of +0.018519. These are different feature representations, and complete barcode aggregate summaries may suppress threshold-local structure. This contrast provides a useful negative result and motivates future persistence curves/landscapes, harmonized feature dimensions and an external cohort. Full report: [FULL_PERSISTENCE_RESULTS.md](https://github.com/volumetrica/alternating-hypergraph-scales-amai/blob/research/atlas-geometric-tsf-s2-20261113/experiments/atlas_geometric_s2_extension/FULL_PERSISTENCE_RESULTS.md).

No HIG image-topology classification outcome is claimed by either experiment.
