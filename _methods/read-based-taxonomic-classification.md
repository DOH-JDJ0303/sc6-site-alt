---
title: Read-based taxonomic classification
operation: species-identification
requires:
  - [raw-reads, clean-reads]   # any one
produces: [species-calls]
summary: Assign a species directly from reads by matching them against a broad reference database.
use_when:
  - You need a species assignment before assembling, for example to choose a reference or an assembly approach.
  - The sample may contain more than one organism, since read-level assignment shows the mixture.
  - You want the same check applied uniformly to every sample on a run, including those that assemble poorly.
avoid_when:
  - when: The species needs resolving between close relatives that share most of their genome.
    use: assembly-based-species-identification
implementations:
  - name: Kraken2
    url: https://github.com/DerrickWood/kraken2
  - name: Mash screen
    url: https://github.com/marbl/Mash
---
Each read, or each k-mer sketch of the read set, is matched against a database spanning many taxa, and the assignments are summarized into a proportion per taxon.

The method is fast and needs no assembly, which makes it the usual first identification and the one that can be run on every sample regardless of how well it sequenced. Its resolution is limited by the database: within genera whose members share most of their genome, reads are often assigned to the genus or split across sibling species rather than resolved. Treat a call as provisional when the top two species are close in proportion, and confirm it from an assembly.

Record the database and version with the call. Species boundaries and database contents both change, so an assignment is only reproducible alongside what it was made against.
