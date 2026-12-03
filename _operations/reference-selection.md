---
title: Reference and typing scheme selection
order: 6
summary: Choose the reference genome that reads will be compared against, or the recognized scheme that types will be assigned from.
inputs: [Candidate reference genomes, Species assignment, Raw sequencing reads (method-dependent)]
outputs: [Reference genome (FASTA), or typing scheme]
---
Reference-based steps report every difference relative to one genome, so the choice of reference decides how much of each sample can be compared. This operation is only needed when a later step uses a reference, such as site masking or reference-based SNP calling.

Choosing a typing scheme is the same decision in a different form: a scheme fixes what the resulting calls mean and which other results they can be compared against. Both choices follow from the species, so confirm the species first and record the reference accession or the scheme version with the results.
