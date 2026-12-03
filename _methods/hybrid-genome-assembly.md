---
title: Hybrid genome assembly
operation: genome-assembly-and-variant-calling
requires:
  - clean-reads
  - [clean-long-reads, long-reads]   # any one: filtered long reads preferred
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

Assess and filter long reads before assembling: length and accuracy vary far more between runs than for short reads, and a few poor reads fragment the result. Long-read-only assembly is an acceptable fallback when short reads are unavailable, at the cost of base-level accuracy that matters for SNP-level comparison.

Check the result before using it: total length and contig count against what is expected for the species, and how many replicons closed into single circular contigs, with QUAST or CheckM2. A closed circular contig is direct evidence of the molecule; a fragmented result means plasmid calls rest on partial evidence, so record the metrics per isolate and carry them into the interpretation of any absent call.
