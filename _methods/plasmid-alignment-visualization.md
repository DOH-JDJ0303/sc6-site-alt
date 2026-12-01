---
title: Plasmid alignment visualization
operation: visualization
requires: [plasmid-sequences, annotations]
produces: [sequence-comparison-figure]
summary: Draw annotated plasmid sequences side by side so nucleotide similarity and gene content differences can be seen directly.
use_when:
  - A group of plasmids has been called closely related and you need to see how they actually differ.
  - Gene gain, loss, or rearrangement is suspected, which numbers alone do not show.
  - The result has to be shown to people who will act on it, such as an infection prevention team.
avoid_when:
  - The comparison involves more plasmids than can be read in one figure, where a network or a distance matrix is the better summary.
combine_with:
  - use: plasmid-network-diagram
    why: Use the network to find the groups worth drawing, then draw the members of each group here.
implementations:
  - name: clinker
    url: https://github.com/gamcil/clinker
  - name: Easyfig
    url: https://mjsull.github.io/Easyfig/
---
Each annotated sequence is drawn as a track of genes, with links between tracks showing regions that align and how similar they are. Reading down the figure shows which genes every plasmid shares, which one has acquired, and where an insertion has interrupted an otherwise identical backbone.

This is the view that distinguishes two plasmids of the same type from two copies of the same plasmid. A shared backbone with one differing cassette tells a different story from two sequences that diverge throughout, and both can produce similar overall identity figures.

Draw sequences in a consistent orientation and starting position. Plasmid assemblies are circular, so the arbitrary linearization point an assembler chose can make identical plasmids look rearranged. Annotate every sequence with the same tool and version, since the gene names in the figure come from the annotation rather than from the alignment.
