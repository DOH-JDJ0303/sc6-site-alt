---
title: Acquired resistance gene detection
operation: amr-gene-detection
requires:
  - [genome-assemblies, clean-reads]   # any one: from assemblies, or directly from reads
  - amr-database
produces: [amr-gene-calls]
summary: Search each isolate's sequence against a curated database of acquired resistance genes.
use_when:
  - The question is which resistance genes are present in the isolates under investigation.
  - A validated workflow and curated database are available for the confirmed species.
  - Results have to be reportable, which means identity and coverage per hit rather than a yes or no.
avoid_when:
  - when: Resistance in this species is conferred mainly by mutations in chromosomal genes rather than acquired genes.
    use: point-mutation-resistance-detection
combine_with:
  - use: point-mutation-resistance-detection
    why: Run both when the species has both acquired determinants and known resistance mutations, keeping the two sets of findings separate.
implementations:
  - name: AMRFinderPlus
    url: https://github.com/ncbi/amr
  - name: ResFinder
    url: https://cge.food.dtu.dk/services/ResFinder/
  - name: ABRicate
    url: https://github.com/tseemann/abricate
  - name: CARD
    url: https://card.mcmaster.ca/
---
The sequence is searched against a curated set of resistance gene references, and each hit is reported with its identity to the reference, the proportion of the reference covered, and the gene's class. Reportability rules then decide which hits are stated as findings.

Partial hits are the common difficulty and usually reflect assembly rather than biology: a gene split by a contig boundary appears as two partial matches, and a gene at a contig end appears truncated. Review partial hits against the assembly before reporting or dismissing them, and record which isolates could not be evaluated so that an absent gene is not confused with an untested one.

A gene detection describes sequence, and the gene must be present and expressed to affect treatment. Resistance can also arise by mutation, loss of a porin, or increased expression, none of which this method detects. Record the workflow version and the database version with every result; databases are revised frequently, and a re-analysis months later can report different genes from the same assembly.

> **Placeholder.** The validated workflow, database and version, reportable gene list, and identity and coverage rules for reporting a hit are still to be defined locally.
