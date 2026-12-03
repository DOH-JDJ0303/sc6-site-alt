---
title: Are these cases related to each other?
order: 1
summary: Find out whether cases share a recent common source or belong to the same transmission chain, using whole-genome relatedness.
aliases: [linked cases, connected cases, cluster, outbreak, same strain, same source, common source, transmission, relatedness, epidemiological link, SNP distance]
routes:
  - organisms: Viruses
    protocols: [viral-phylogenomic-surveillance]
    note: >-
      Look for cases that cluster closely in the phylogeny. During fast spread,
      unrelated cases can carry identical genomes, so interpret closeness
      together with collection dates and epidemiological data.
  - organisms: Bacteria
    protocols: [bacterial-phylogenomic-surveillance]
    note: >-
      The protocol produces both a phylogeny and a pairwise SNP distance
      matrix, and its final step reads them together with the epi data. Subtype
      first where the collection spans more than one lineage, and analyze each
      group against a reference matched to it: distances from groups analyzed
      against different references are not comparable with each other. Filter
      recombination so imported regions do not inflate distances, and establish
      the distance you expect between linked cases from your species and
      sampling window rather than borrowing a cut-off from elsewhere.
  - organisms: Fungi
    protocols: [fungal-phylogenomic-surveillance]
    note: >-
      Use SNP distances and the phylogeny together. Thresholds for linked cases
      vary widely between fungal species, so use published values for your
      species where they exist. The protocol's final step reads them together
      with the contextual isolates and the epi data.
---
Genomic relatedness can support or argue against a link between cases, but it cannot prove direct transmission on its own. Combine it with epidemiological information such as dates, locations, and contacts.

Each protocol starts by selecting contextual samples, because closeness is only
meaningful relative to something: without background isolates of the same
organism, there is no way to tell whether the cases of interest are closer to
each other than to the wider population. Report uncertainty where sampling is
sparse or little sequence is comparable, and state the grouping criteria used.
