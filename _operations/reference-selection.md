---
title: Reference selection
order: 6
summary: Choose the reference genome that reads will be compared against.
inputs: [Candidate reference genomes, Species assignment, Raw sequencing reads (method-dependent)]
outputs: [Reference genome (FASTA)]
---
Reference-based steps report every difference relative to one genome, so the choice of reference decides how much of each sample can be compared. This operation is only needed when a later step uses a reference, such as site masking or reference-based SNP calling.

The choice follows from the species, and from the subtype where the collection has been grouped, so confirm both before choosing and record the reference accession with the results.
