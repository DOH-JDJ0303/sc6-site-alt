---
title: Scheme-based subtyping
operation: subtyping
requires:
  - [genome-assemblies, consensus-genomes, clean-reads]   # any one, depending on the scheme
  - typing-scheme
produces: [typing-calls]
summary: Assign each sample a label from a published scheme, such as MLST, cgMLST, or a clade or lineage dataset.
use_when:
  - The organism has an established nomenclature readers expect, such as a sequence type, clade, or lineage.
  - Results have to be comparable with other laboratories or with your own historical records.
  - You want labels assigned per sample, so adding samples later does not change the labels already given.
avoid_when:
  - when: No scheme exists for the organism, or every sample shares one label so the scheme cannot separate them.
    use: distance-based-subtyping
combine_with:
  - use: distance-based-subtyping
    why: Add a distance-based grouping when the scheme is too coarse to bin the samples for analysis.
implementations:
  - name: mlst
    url: https://github.com/tseemann/mlst
  - name: PubMLST schemes
    url: https://pubmlst.org/
  - name: chewBBACA (cgMLST)
    url: https://github.com/B-UMMI/chewBBACA
  - name: Nextclade (clade and lineage datasets)
    url: https://github.com/nextstrain/nextclade
---
The sample's sequence is compared against the scheme's reference material — allele databases, or a dataset of clade-defining mutations — and the matching label is assigned. Assignment is per sample, so labels already given do not change when samples are added.

Which scheme to use is a choice about resolution, and it decides what the label can do:

- **Seven-locus MLST** gives the sequence type that reports and the literature use, and can be called from reads without an assembly. It is coarse by design: isolates in one outbreak usually share a sequence type, so it confirms the lineage but does not separate its members.
- **Core genome MLST** calls an allele at each of hundreds to thousands of loci, which separates isolates within a lineage. It needs assemblies, and the number of loci successfully called decides what a comparison means, because untyped loci are excluded from it. Profiles are additive: a new isolate is typed on its own and is immediately comparable with everything typed before under the same scheme, with no realignment.
- **Clade and lineage datasets** are the counterpart for viruses and for fungal species with named clades, and work from consensus genomes.

Record the scheme and its version with every call. Definitions are revised as new diversity is described, and the same genome can carry different labels under two versions of one scheme. Report what could not be called as unassigned rather than as negative: an incomplete profile, a novel allele, or missing data at scheme-defining positions are findings in themselves, and a sample that fits no group may be genuinely novel or may simply be poor-quality sequence.

One allelic difference is not one SNP. An allele differing at several positions still counts as one difference, so allelic distances and SNP distances are not interchangeable.

> **Placeholder.** The schemes used per species, which are considered reportable, and the number of loci required for a cgMLST call to stand are still to be defined locally.
