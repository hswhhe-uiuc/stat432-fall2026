---
name: concise-clustering
description: >-
  Compare clustering methods and write a one-page report when explicitly
  invoked by name with a dataset and feature roles.
---

# Concise clustering

Use this skill only when explicitly invoked. Receive the data path, observation
unit, numerical features, identifiers, and optional interpretation labels in the
invocation; do not hard-code them here. Use Python and record a random seed.

## Fit and select

1. Check dimensions, missing or nonfinite values, duplicates, and constant
   features. Exclude identifiers and known class labels from every fitting,
   preprocessing, tuning, and selection step. Explain any imputation or removal.
2. Respect existing preprocessing; do not log-transform processed measurements
   again. Standardize numerical features across observations. For many correlated
   features, use unwhitened PCA retaining at least 90% variance. Use the same
   representation and Euclidean silhouette metric for all methods; a two-axis
   visualization is not the fitting space.
3. Try K-means, hierarchical clustering, and spectral clustering. Search cluster
   counts 2 through min(6, floor(n/3)). Use 50 starts for K-means. For hierarchical
   clustering compare Ward, complete, and average linkage. For spectral clustering
   compare RBF affinities exp(-c*d^2/median(d^2)) with c in {0.5, 1, 2, 4, 8},
   using positive off-diagonal squared distances, and 50 label-assignment starts.
   Record settings, warnings, and scores in working files.
4. Treat a solution with fewer than three observations in any cluster as
   ineligible; disclose if this leaves no candidate. Retain the highest-silhouette
   candidate from each algorithm family, breaking exact ties by fewer clusters
   and then a fixed settings order. Among these, consider candidates within 0.01
   of the best silhouette. Assess their stability over 50 random subsets of 80%
   of features: refit scaling, PCA, and the fixed clustering settings each time;
   compare all observation assignments with the original using adjusted Rand
   index (ARI). Choose highest mean stability, then higher silhouette, fewer
   clusters, and simpler method. Do not use class labels to resolve ties.

## Report

Limit the generated analysis report to ONE PRINTED PAGE, including all text,
figures, and tables. Present clustering results from ONLY ONE selected method.
Briefly name the other methods considered and the selection rule, but do not
present their assignments, scores, plots, or cluster summaries.

State preprocessing, fitting dimensions, selected settings, silhouette,
stability, seed, and group sizes. Include a readable visual of the selected
partition, with labeled axes and explained colors. Use optional known labels
only after selection to interpret the final groups. Distinguish post-hoc label
agreement from predictive validation; avoid unsupported biological or causal
claims. Mention sample size, projection loss, metric preferences, and sensitivity
to preprocessing as relevant limitations.

Keep code and comparisons in working files. Render and inspect the printed
report for clipping and legibility. If requested, append the complete skill
verbatim after a page break; the appendix is outside the one-page report limit.
