---
title: Visualization
order: 16
selection: multiple   # each view shows a different relationship; several may be needed
summary: Draw the results so that patterns across samples, sequences, and metadata can be seen and shared.
inputs: [Trees, distances, typing or plasmid calls, extracted sequences, Epi data]
outputs: [Figures and interactive views used for interpretation and reporting]
---
Some patterns are only visible when results are drawn together: a plasmid present in isolates scattered across a tree, two plasmids that match except for one inserted gene, a group of genomes joined by sequence similarity that crosses species. These views are the working surface for interpretation, not decoration added at the end.

Each view answers a different question, so more than one is usually needed, and each is only as trustworthy as the data behind it. A figure drawn from a distance matrix inherits that matrix's limits, so the alignment, the threshold, and the filtering behind every view are recorded with it.
