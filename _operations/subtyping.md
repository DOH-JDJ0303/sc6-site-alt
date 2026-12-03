---
title: Subtyping
order: 4
selection: multiple   # a distance-based grouping and a scheme label answer different needs
summary: Group samples into subtypes, either by sequence distance or by a defined scheme.
inputs: [Clean reads, genome assemblies, or consensus genomes; a typing scheme for the scheme-based route]
outputs: [A subtype per sample, with the basis of the grouping recorded]
---
Subtyping sorts a collection into groups of samples that are similar enough to be analyzed together. In a phylogenomic analysis that is what makes the next steps valid: reference-based SNP calling compares samples against one reference, and a reference only maps well across a group of closely related samples, so subtyping comes first and the groups it forms decide which reference each group is analyzed against. Run on a mixed collection without that step, a single reference maps poorly to the outlying samples, the shared core shrinks, and distances between distant samples are drawn from whatever sequence happened to map.

There are two ways to form the groups, and they answer different needs:

- **By distance.** Sequence similarity is measured between all samples and the groups fall out of the distances. This needs no scheme, works for any organism, and adapts to whatever diversity the collection contains, but the group labels are local to the analysis.
- **By a defined scheme.** Each sample is assigned a label from a published scheme, such as MLST, cgMLST, or a clade or lineage dataset. The label means the same thing to other laboratories and in historical records, at the resolution the scheme was designed for.

Both can be used together: a scheme label for reporting and continuity, a distance-based grouping to bin the samples for analysis when the scheme is too coarse to separate them.

Subtyping is coarser than a phylogeny and is not a substitute for one. Samples in one subtype are not thereby part of a transmission chain. Record the basis of every grouping — the scheme and its version, or the distance measure and the threshold — since a subtype is only comparable with others formed the same way.
