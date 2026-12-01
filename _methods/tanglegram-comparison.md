---
title: Tanglegram comparison
operation: visualization
requires: [tree]
produces: [sequence-comparison-figure]
summary: Place two trees face to face with their shared tips connected, to compare the histories of host genomes and the plasmids they carry.
use_when:
  - Trees exist for both the bacterial genomes and the plasmid sequences of the same isolates.
  - You need to assess whether a plasmid's history matches its hosts' history or departs from it.
  - Enough plasmid sequence is conserved across the group for a plasmid tree to be meaningful.
avoid_when:
  - The plasmids differ mainly by gene gain and loss rather than by substitution, where a tree of them has little support.
  - The question can be answered by showing plasmid presence on one tree.
combine_with:
  - use: tree-trait-annotation
    why: Start there, since showing presence on a single tree answers the question for most investigations. Add a tanglegram when the plasmid's own phylogeny matters.
implementations:
  - name: phytools (cophylo)
    url: https://github.com/liamrevell/phytools
  - name: Dendroscope
    url: https://software-ab.cs.uni-tuebingen.de/download/dendroscope3/welcome.html
---
Two trees built from the same isolates, one from their genomes and one from their plasmids, are drawn facing each other with lines joining the same isolate in both.

Lines that run straight across indicate that the plasmid's relationships mirror its hosts', which is what vertical inheritance within a lineage looks like. Crossing lines indicate that closely related plasmids sit in distantly related hosts, which is the signature of horizontal transfer.

Read the figure against the support for each tree. Plasmid trees are often built from short, conserved backbones with few informative sites, so apparent incongruence can reflect poorly supported branches rather than transfer. Check branch support on both trees before drawing conclusions, and treat this comparison as a complement to the presence-and-absence view rather than a replacement for it.
