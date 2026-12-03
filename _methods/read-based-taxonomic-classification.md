---
title: Read-based taxonomic classification
operation: species-identification
requires:
  - [raw-reads, clean-reads]   # any one
produces: [species-calls]
summary: Assign a species directly from reads by matching them against a broad reference database. The fallback where no assembly is available.
use_when:
  - No assembly is available or can be produced, which is the main reason to choose this route.
  - The sample may contain more than one organism, since read-level assignment shows the mixture and an assembly hides it.
  - A screen is needed across every sample on a run before assembly, including those that will assemble poorly.
avoid_when:
  - when: An assembly exists or can be produced. Whole-genome identity resolves what reads leave ambiguous.
    use: assembly-based-species-identification
implementations:
  - name: Kraken2
    url: https://github.com/DerrickWood/kraken2
  - name: Mash screen
    url: https://github.com/marbl/Mash
---
Each read, or each k-mer sketch of the read set, is matched against a database spanning many taxa, and the assignments are summarized into a proportion per taxon.

The method is fast and needs no assembly, so it can be run on every sample regardless of how well it sequenced. It is less accurate than identification from an assembly, and that is the trade it makes: resolution is limited by the database, and within genera whose members share most of their genome, reads are often assigned to the genus or split across sibling species rather than resolved.

Treat a call from reads as provisional wherever an assembly is available or could be produced, and confirm it there. Where it is the only route — no assembly, or a mixture to characterize — report the call with the evidence behind it, and say that it rests on read-level assignment rather than whole-genome identity.

Record the database and version with the call. Species boundaries and database contents both change, so an assignment is only reproducible alongside what it was made against.
