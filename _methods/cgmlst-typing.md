---
title: Core genome MLST typing
operation: genome-typing
requires: [genome-assemblies]
produces: [typing-calls]
summary: Assign an allele at every locus of a core genome scheme, giving a profile that distinguishes isolates within a lineage.
use_when:
  - You need standardized grouping at a resolution useful for clusters, where isolates share a sequence type.
  - Your program or network defines clusters by allelic distance thresholds in a shared scheme.
  - Results must stay comparable as samples are added over time, without realigning earlier ones.
avoid_when:
  - when: Only the conventional sequence type is needed for reporting.
    use: mlst-typing
  - when: No cgMLST scheme exists for the species, or assemblies are too fragmented to call most loci.
    use: reference-based-snp-calling
combine_with:
  - use: mlst-typing
    why: Run both so results carry the familiar sequence type alongside the finer profile.
implementations:
  - name: chewBBACA
    url: https://github.com/B-UMMI/chewBBACA
  - name: PubMLST and Enterobase schemes
    url: https://pubmlst.org/
---
Each locus in a scheme of typically one to several thousand core genes is matched against its allele database, producing a profile of allele identifiers per isolate. Isolates are compared by counting loci at which their profiles differ.

Allelic profiles are stable and additive, which is their main advantage over SNP distances: a new isolate is typed on its own and immediately comparable with everything typed before under the same scheme, with no realignment and no dependence on which samples happen to be in the batch.

Called loci decide what the numbers mean. Fragmented assemblies leave loci untyped, and untyped loci are excluded from a pairwise comparison, so distances between poorly assembled isolates rest on fewer loci than they appear to. Report the number of loci called per isolate and the scheme version with every profile, and note that one allelic difference is not one SNP: an allele differing at several positions still counts as one.
