---
title: What species and clades were identified in what sample types and facilities?
order: 7
summary: Describe which organisms and which clades or subtypes were found, broken down by specimen type and collection facility.
aliases: [species identification, clade, clades, lineage, subtype, subtyping, sequence type, typing, MLST, cgMLST, what organisms, distribution, sample type, facility, by site, characterization, surveillance summary, counts by group]
routes:
  - organisms: Bacteria
    protocols:
      - protocol: bacterial-phylogenomic-surveillance
        role: Select from the specimen roster, identify the species, subtype, and summarize counts by sample type and facility.
    note: >-
      Take the descriptive route through the protocol: select every specimen
      meeting the inclusion criteria, subtype by a scheme where the label has to
      travel, and choose the group summary in the final step rather than the
      relatedness interpretation. The protocol builds a tree and distances on the
      way there, which is what resolves a specimen that subtyping cannot place.
  - organisms: Fungi
    protocols:
      - protocol: fungal-phylogenomic-surveillance
        role: Identify the species, assign clades where a scheme exists, and summarize counts by group.
    note: >-
      Confirm the species before applying a clade scheme, since the species
      boundary decides which scheme applies and close relatives are common in
      the genera of concern.
  - organisms: Viruses
    protocols:
      - protocol: viral-phylogenomic-surveillance
        role: Generate consensus genomes, assign clade or lineage, and summarize counts by group.
    note: >-
      Clade and lineage datasets are revised often, so a call is only comparable
      alongside the dataset version it was made under. Specimens with missing
      data at scheme-defining positions may be assigned to a parent group or
      left unassigned.
---
This is a descriptive question, and the answer is a table with denominators. Counts of what was sequenced describe sequencing practice; counts against the eligible specimens in each group describe the specimens.

It is answered by the same protocol as the relatedness question for each organism, taking the descriptive route through it: roster-based selection at the start, subtyping in the middle, and the group summary chosen in the final step rather than the relatedness interpretation. The rest of the path is the same, so the analysis produces a tree and distances whether or not the answer needs them. Shared subtypes do not imply linked cases — for that, continue through the relatedness interpretation instead.

The roster-based selection, subtyping, and group summary steps come from a protocol outline contributed by Andrew Lang.
