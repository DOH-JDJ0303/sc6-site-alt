---
title: Assembly assessment
order: 8
summary: Confirm an assembly is the size and quality the species and the later steps require.
inputs: [Genome assemblies]
outputs: [Assembly metrics per sample, with pass and fail decisions]
---
An assembly can be produced from any read set, including a contaminated or shallow one, so it needs checking before anything is concluded from it. Total length, contig count, and contiguity are compared against what is expected for the identified species: much larger than expected suggests contamination or uncollapsed duplication, much smaller suggests insufficient depth or a wrong species assignment.

Contiguity is the property later steps depend on, and it fails quietly. A gene split across two contigs can be missed by a resistance gene search, and plasmid contigs cannot be assigned confidently in a fragmented assembly, so absence in a poor assembly means unresolved rather than negative. Record the metrics per sample and carry them into the interpretation of any absent call.
