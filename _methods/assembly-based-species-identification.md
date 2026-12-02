---
title: Assembly-based species identification
operation: species-identification
requires: [genome-assemblies]
produces: [species-calls]
summary: Assign a species by measuring whole-genome identity between an assembly and reference genomes of known species.
use_when:
  - Read-based classification returned a genus, or split a sample between close relatives.
  - The species boundary matters for what follows, such as choosing a typing scheme or a resistance database.
  - An assembly already exists from an earlier step.
avoid_when:
  - when: No assembly is available, or the sample may contain more than one organism.
    use: read-based-taxonomic-classification
implementations:
  - name: FastANI
    url: https://github.com/ParBLiSS/FastANI
  - name: skani
    url: https://github.com/bluenote-1577/skani
  - name: GAMBIT
    url: https://github.com/jlumpe/gambit
---
Average nucleotide identity (ANI) is calculated between the assembly and reference genomes of known species, and the closest match above a species-level identity threshold gives the assignment. Identity around 95 to 96 per cent is the conventional species boundary for bacteria, though it is not uniform across all genera.

Because the comparison uses the whole genome rather than individual reads, it separates close relatives that read-based classification leaves ambiguous. It assumes a single genome, so a mixed sample produces an assembly that matches nothing well; screen for contamination before trusting an unexpected result.

Compare against curated type-strain genomes rather than any available assembly, since public databases contain misidentified entries, and record the reference set and its version with the call.

This is the same computation as pairwise nucleotide identity, pointed at a
reference set instead of at the other samples. Running one does not give the
other: identity against type strains says what a sample is, identity between
samples says how close they are.
