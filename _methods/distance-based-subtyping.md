---
title: Distance-based subtyping
operation: subtyping
requires:
  - [clean-reads, genome-assemblies, consensus-genomes]   # any one
produces: [typing-calls]
summary: Measure sequence similarity between all samples and let the groups fall out of the distances.
use_when:
  - No scheme exists for the organism, or the samples fall outside the groups a scheme defines.
  - You need to bin a mixed collection into closely related groups before choosing a reference for each.
  - The scheme available is too coarse to separate the samples, as when every isolate shares one sequence type.
  - The collection spans several lineages and you do not yet know how it divides.
avoid_when:
  - when: The result has to carry a label other laboratories and historical records use.
    use: scheme-based-subtyping
combine_with:
  - use: scheme-based-subtyping
    why: Use the scheme label for reporting and continuity, and the distance-based grouping to bin samples for analysis when the scheme cannot separate them.
implementations:
  - name: Mash
    url: https://github.com/marbl/Mash
  - name: sourmash
    url: https://github.com/sourmash-bio/sourmash
  - name: skani
    url: https://github.com/bluenote-1577/skani
  - name: PopPUNK
    url: https://github.com/bacpop/PopPUNK
---
Each sample is reduced to a sketch of its sequence content, distances are calculated between every pair, and samples are grouped where the distances fall below a threshold. No reference and no scheme are needed, and the calculation is fast enough to run across a whole collection.

Sketching tools take reads or assemblies, which is what makes this route available before any assembly exists. Some implementations are assembly-only, and a model-based tool such as PopPUNK expects assembled genomes, so check what the chosen tool accepts before placing this step.

The threshold is the method. Set it loosely and distinct lineages merge into one group that no single reference will map well; set it tightly and a group splits into fragments too small to analyze. Check how the groups change as the threshold moves, and judge them against what the next step needs: a group is the right size when one reference maps well across all of its members.

The labels are local to the analysis. A group numbered 3 here is not group 3 in another laboratory's run or in your own next run, unless the grouping comes from a shared model such as a published PopPUNK database. Where labels have to travel, pair this with a scheme-based call.

Distances between sketches are not SNP distances and must not be reported as though they were. They are a fast approximation used to decide which samples belong together, after which the SNP analysis measures the differences within each group properly.

> **Placeholder.** The distance measure and the grouping threshold per species are still to be defined locally.
