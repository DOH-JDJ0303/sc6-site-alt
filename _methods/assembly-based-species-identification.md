---
title: Assembly-based species identification
operation: species-identification
requires: [genome-assemblies]
produces: [species-calls]
summary: Assign a species by measuring whole-genome identity between an assembly and reference genomes of known species. The default route.
use_when:
  - Whenever an assembly exists or can be produced. Whole-genome identity is the most accurate species call available, so this is the default.
  - The species boundary decides what follows — the typing scheme, the reference, the resistance database, the distance expected between linked cases.
  - Close relatives are in play, which reads alone often cannot separate.
avoid_when:
  - when: No assembly is available and none can be produced from the data.
    use: read-based-taxonomic-classification
  - when: The sample may contain more than one organism, which an assembly obscures and read-level assignment reveals.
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

Prefer this over read-based classification wherever the choice exists, and
assemble for it if nothing else in the protocol needs an assembly: the extra step
buys a species call that holds up, and the species decides too much downstream to
rest on an approximate one.

This is the same computation as pairwise nucleotide identity, pointed at a
reference set instead of at the other samples. Running one does not give the
other: identity against type strains says what a sample is, identity between
samples says how close they are.
