---
title: Clade, lineage, or subtype assignment
operation: genome-typing
requires:
  - [consensus-genomes, genome-assemblies]   # any one: a genome sequence per sample
  - typing-scheme
produces: [typing-calls]
summary: Label each sample with the clade, lineage, or subtype defined by a recognized scheme for the organism.
use_when:
  - The organism has an established nomenclature readers expect, such as viral lineages or fungal clades.
  - You need a label per sample without building a tree, including for samples added later.
  - Reporting has to be comparable with national or international surveillance using the same scheme.
avoid_when:
  - when: The organism is a bacterium and the expected label is a sequence type.
    use: mlst-typing
  - when: The samples fall outside the scheme's defined groups, or the grouping itself is the question.
    use: maximum-likelihood-phylogeny
implementations:
  - name: Nextclade
    url: https://github.com/nextstrain/nextclade
---
Each sequence is compared against a reference dataset carrying the scheme's defining mutations or reference sequences, and assigned to the group it matches best. Assignment is per sample, so adding samples does not change the labels of existing ones.

Scheme and version are part of the result. Clade and lineage definitions are revised as new diversity appears, and the same genome can carry different labels under two versions of one scheme, so a call without its scheme version cannot be compared or reproduced.

Coverage sets the limits. A sequence with missing data at the positions a scheme relies on may be assigned to a parent group or left unassigned, and an unassigned call should be reported as such rather than counted as negative. A sample that fits no group may be genuinely novel, or may be a poor-quality sequence; check the sequence before concluding the former.
