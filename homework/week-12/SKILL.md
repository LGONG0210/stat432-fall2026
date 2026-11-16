---
name: compare-clustering
description: >-
  Compare clustering methods on numeric measurements and report one selected
  solution. Use only on explicit request.
---

# Compare clustering

Open this file only when the user explicitly invokes this skill. Get the data
path, unit of observation, feature columns, and any ID or reference columns
from the invocation.

## Prepare the features

Keep only the intended measurements for fitting, tuning, and selection.
Set IDs and reference labels aside. Check dimensions, missing values,
nonfinite values, constant columns, and any preprocessing already performed.
Use a common feature representation for all methods. Scale features if their
units or ranges warrant it. If reducing dimensions before fitting, choose
the representation without labels and use it for every candidate.

## Compare and choose

Fit K-means with multiple starts, Ward hierarchical clustering, and spectral
clustering. Use a fixed seed for randomized fits. For spectral clustering,
check that the affinity graph is connected and record the affinity setting.
Try a practical range of k values, such as 2 through 5 for small data. Use
mean silhouette with Euclidean distances on the common feature matrix to
compare cluster separation. Set a minimum meaningful cluster size before
comparing scores. Pick the eligible method and k with the highest score.
If scores are nearly tied, check stability across repeat fits or prefer the
simpler solution and state the reason.

## Report one solution

Limit the analysis report to one printed page, including all text, figures,
and tables. Briefly name the methods tried and state the selection criteria.
Show clustering results only for the selected method. Include a labeled
plot and report the selected k, cluster sizes, and enough evidence to explain
the choice. If using a two-dimensional projection for the plot, name the
projection and distinguish it from the fitting space.

Only after fixing the method and k, use any reference labels supplied by the
user to describe how the groups align with known categories. Mention overlap
or mixed membership and one substantive limitation. Check that cluster counts
match the number of observations and that the report fits on one printed page.
