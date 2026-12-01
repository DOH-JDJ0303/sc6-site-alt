---
title: Alignment-based plasmid typing
operation: plasmid-typing
requires:
  - genome-assemblies
  - [plasmid-references, amr-database]   # a curated plasmid database, or your own reference set
produces: [plasmid-sequences, plasmid-typing-calls]
summary: Compare each assembly against a database of known plasmids to identify plasmid contigs and call which plasmid types are present.
use_when:
  - You need to know which isolates carry a plasmid of concern, with a type label that can be counted and reported.
  - Assemblies are available and plasmid content has to be assessed consistently across many isolates.
  - Extracted plasmid sequences are needed for the comparisons that follow.
implementations:
  - name: MOB-suite
    url: https://github.com/phac-nml/mob-suite
  - name: ACCIO
    url: https://doi.org/10.1099/mgen.0.001843
  - name: PlasmidFinder
    url: https://cge.food.dtu.dk/services/PlasmidFinder/
---
Contigs are matched against a curated database of plasmid sequences and their typing markers. Contigs that match are reported as plasmid-derived and grouped into replicon types, mobility types, or whole-sequence clusters, depending on the tool. The output is tabular, one row per genome and plasmid, which is what a presence or absence call is made from.

A call is a statement about a type, not about a molecule. Two genomes carrying the same replicon type do not necessarily carry the same plasmid, which is why typing is followed by direct sequence comparison before any conclusion about shared plasmids. Treat the type as the grouping that decides which sequences are worth comparing in detail.

Assembly contiguity is the main limit. Short-read assemblies fragment plasmids and interleave their contigs with chromosomal ones, so some plasmids are missed and others are reported from partial evidence; hybrid assemblies resolve plasmids as circular contigs and make the calls far more reliable. Record which assembly type each call came from, along with the database and version, and treat absence in a fragmented assembly as unresolved rather than negative.

> **Placeholder.** The plasmid database and version, the identity and coverage required to call a type present, and the handling of partial matches are still to be defined locally.
