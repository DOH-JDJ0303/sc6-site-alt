---
title: Threshold and epi interpretation
operation: summary-and-interpretation
requires: [tree, snp-distances, epi-data]
produces: [case-linkage-assessment]
summary: Read the phylogeny and the SNP distances together with the epidemiological data to assess which cases are linked.
use_when:
  - You need to state whether cases are genomically consistent with a common source.
  - Both a tree and pairwise distances are available for the selected samples.
implementations:
  - name: Interpretation recorded with the analysis
---
Work from both results at once. The tree shows which samples form a group and whether that group excludes everything else; the distances show how close the members of the group are. Cases that cluster in the tree and fall within the distance expected for the species over the sampling period are genomically consistent with a common source. Cases that fall outside it are not, however suggestive the epidemiology.

Genomic results cannot establish direct transmission, direction, or an intermediate host. A pair of identical genomes is consistent with transmission in either direction and with both cases acquiring the organism from an unsampled third source.

### Establishing a distance threshold

Do not take a SNP cut-off from another investigation without checking that it applies. Derive the distance you expect between linked cases from the organism and the sampling window:

- Start from a published substitution rate for the species, in substitutions per site per year, and scale it by the size of the core alignment this analysis actually produced to get expected SNPs per year.
- Multiply by the period the cases span, and allow for divergence accumulated before the first case was sampled, since cases in one chain share an ancestor that predates them.
- Widen the range to account for within-host diversity and for the uncertainty in the rate itself, which is often large for slowly evolving organisms.
- Compare the result against the distances seen among your contextual samples. If unrelated background isolates fall inside the range, it does not discriminate, and the tree topology carries more weight than the distance.

State the threshold, the rate it came from, and the alignment size with the conclusions, so the reasoning can be reviewed and reused.

> **Placeholder.** Species-specific rates, agreed cluster distances, and the wording used to report linkage are still to be defined locally. Nothing in this section is a threshold to apply as given.
