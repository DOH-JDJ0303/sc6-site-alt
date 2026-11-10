---
title: Reference selection
order: 2
summary: Choose the reference genome that reads will be compared against.
inputs: [Candidate reference genomes, Raw sequencing reads (method-dependent)]
outputs: [Reference genome (FASTA)]
---
Reference-based steps report every difference relative to one genome, so the choice of reference decides how much of each sample can be compared. This operation is only needed when a later step uses a reference, such as site masking or reference-based SNP calling.
