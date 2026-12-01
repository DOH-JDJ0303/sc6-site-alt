---
title: Hybrid genome assembly
operation: genome-assembly-and-variant-calling
requires: [clean-reads, long-reads]
produces: [genome-assemblies]
summary: Combine short and long reads to assemble each genome into few, often circular, contigs.
use_when:
  - Plasmids or other mobile elements are the subject, since they can rarely be resolved as complete sequences from short reads alone.
  - You need to know which sequences are physically on the same molecule, such as whether a resistance gene sits on a plasmid or the chromosome.
  - Both short-read and long-read data exist for the same isolate.
avoid_when:
  - when: Only short reads are available.
    use: de-novo-assembly
  - when: The question is relatedness between closely related isolates, where variant calling against a reference is more sensitive and cheaper.
    use: reference-based-snp-calling
implementations:
  - name: Unicycler
    url: https://github.com/rrwick/Unicycler
  - name: Flye
    url: https://github.com/fenderglass/Flye
  - name: SPAdes (hybrid mode)
    url: https://github.com/ablab/spades
  - name: Canu
    url: https://github.com/marbl/canu
---
Long reads span the repeats that fragment short-read assemblies, and short reads correct the residual base-level errors in long reads. The result is an assembly contiguous enough that a plasmid often appears as a single circular contig.

That contiguity is what plasmid work depends on. In a fragmented short-read assembly, plasmid and chromosomal contigs are interleaved and a plasmid's structure cannot be reconstructed, so presence calls are inferred from fragments rather than observed. A closed circular contig, by contrast, is direct evidence of the molecule and its gene content.

Assess long reads before assembling, since length and accuracy vary far more between runs than for short reads, and filter the shortest and lowest-quality reads. Long-read-only assembly is an acceptable fallback when short reads are unavailable, at the cost of base-level accuracy that matters for SNP-level comparison.
