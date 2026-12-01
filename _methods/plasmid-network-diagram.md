---
title: Plasmid similarity network
operation: visualization
requires:
  - [identity-matrix, snp-distances, gene-presence-absence]   # any one measure of similarity
  - epi-data
produces: [plasmid-network]
summary: Draw genomes or plasmids as nodes joined where their plasmid sequences are closely related, annotated with genomic and epidemiological attributes.
use_when:
  - You need to see which isolates are connected by closely related plasmids across the whole collection at once.
  - Connections between isolates of different sequence types or species are the pattern of interest.
  - The result will be explored interactively alongside metadata rather than read as a static figure.
avoid_when:
  - when: The question is how two or three specific plasmids differ in structure.
    use: plasmid-alignment-visualization
combine_with:
  - use: tree-trait-annotation
    why: Use both, since the tree shows vertical inheritance of a plasmid and the network shows similarity that crosses lineages.
implementations:
  - name: Microreact
    url: https://microreact.org/
  - name: MicrobeTrace
    url: https://microbetrace.cdc.gov/
  - name: Cytoscape
    url: https://cytoscape.org/
---
Each node is a genome or an extracted plasmid, and an edge is drawn between a pair whose similarity passes the stated thresholds. Nodes are then colored or shaped by attributes: sequence type, species, facility, collection period.

The threshold makes the picture. Set it loosely and everything connects; set it tightly and real relationships disappear. State the measure and cut-off used on the figure itself, and check how the groups change when the cut-off moves, because a cluster that dissolves under a small change in threshold is not a robust finding.

Filtering to edges between isolates of different sequence types or species is the most informative view for horizontal transfer, since those connections cannot be explained by clonal spread. Treat them as candidate transfer events to investigate: similarity between plasmids in unrelated hosts is also consistent with both isolates acquiring the plasmid from an unsampled common source.
