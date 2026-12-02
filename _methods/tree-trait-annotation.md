---
title: Tree and trait annotation
operation: visualization
requires:
  - tree
  - [plasmid-typing-calls, typing-calls, amr-gene-calls, specimen-roster, epi-data]   # any one trait set
produces: [annotated-tree]
summary: Display a phylogeny alongside per-sample traits, so the distribution of a trait across lineages can be read directly.
use_when:
  - You need to see whether a plasmid, resistance gene, or clade follows the phylogeny or is scattered across it.
  - The pattern of gain and loss within a closely related group is the question.
  - You want one figure that carries both the genomic relationships and the metadata for a report.
  - The traits are epidemiological rather than genomic, such as facility, unit, or collection period against the tree.
avoid_when:
  - when: Similarity between the traits themselves is the subject, rather than their distribution across a tree.
    use: plasmid-network-diagram
combine_with:
  - use: plasmid-network-diagram
    why: The tree shows inheritance within lineages; the network shows similarity across them. Together they separate vertical from horizontal spread.
implementations:
  - name: Microreact
    url: https://microreact.org/
  - name: iTOL
    url: https://itol.embl.de/
  - name: Phandango
    url: https://jameshadfield.github.io/phandango/
---
The tree is drawn with one or more columns of per-sample traits aligned to its tips: plasmid presence, sequence type, resistance gene calls, facility, sample type.

The shape of the distribution is the result. A trait confined to one clade is consistent with inheritance from a common ancestor, so its spread is the spread of that lineage. The same trait appearing in distant parts of the tree needs another explanation: independent acquisition, horizontal transfer, or repeated introduction. Within a clade, a trait present in most members and missing in a few points to loss, which for plasmids is common and expected.

Distinguish absence from missing data in the display. A sample where a plasmid or a mutation could not be evaluated must not be drawn the same way as one where it was looked for and not found, or the figure will show a pattern of loss that is really a pattern of coverage.
