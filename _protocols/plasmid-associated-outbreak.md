---
title: Plasmid-associated outbreak investigation
summary: Determine whether a plasmid or other mobile element is spreading between bacterial isolates, by resolving plasmid sequences, comparing them across genomes, and reading the result against bacterial relatedness and epidemiological data.
organisms: [Bacteria]
inputs: [raw-reads, long-reads, contextual-samples, epi-data, plasmid-references, amr-database, phenotypic-ast, typing-scheme]
input_notes:
  long-reads: Recommended; short reads alone rarely resolve a plasmid as a complete sequence, which constrains every later step.
  contextual-samples: Isolates external to the investigation, required to establish whether a plasmid is locally unusual or common in the population.
  plasmid-references: A curated plasmid database, or reference sequences for the elements of concern.
  amr-database: Required only for the optional resistance determinant step.
  typing-scheme: For scheme-based subtyping, the preferred route in this protocol.
  phenotypic-ast: Optional; susceptibility results for the same isolates, compared against the determinants detected.
result: A record of which typed plasmids are present in which genomes, quantitative and visual comparison of the plasmid sequences, and an assessment of whether the plasmid is spreading with a single strain or moving between strains.
submitter:
  name: Daniel Evans
  org: Minnesota Department of Health
  email: dan.r.evans@state.mn.us
steps:
  - operation: sample-selection
    summary: Select the isolates under investigation together with contextual isolates.
    methods: [epidemiologically-informed-sample-selection]
    notes: >-
      Include isolates of other species and subtypes from the same setting and
      period, as horizontal transfer is identified by the same plasmid occurring
      in unrelated hosts.
  - operation: read-processing
    summary: Assess and prepare both read types, recording which isolates are suitable for analysis.
    methods: [read-quality-assessment, contamination-screening, quality-and-adapter-trimming, long-read-filtering]
    notes: >-
      Short reads are trimmed and long reads filtered by length and accuracy;
      read length determines whether the repeats that fragment plasmid
      assemblies are resolved. Contamination screening is of particular
      importance, as reads from a second organism may assemble into contigs
      subsequently assigned as plasmids.
  - operation: genome-assembly-and-variant-calling
    title: Bacterial genome assembly
    summary: Assemble each genome, resolving plasmids where possible, and assess the result.
    methods: [hybrid-genome-assembly, de-novo-assembly]
    notes: >-
      Hybrid assembly from short and long reads recovers plasmids as complete
      circular contigs; short-read-only or long-read-only assembly yields
      fragmented or less accurate plasmid sequence, and every subsequent plasmid
      call inherits that limitation. Record length, contiguity, and which
      isolates were assembled from short reads alone, as contiguity determines
      whether an absent plasmid call is unresolved rather than negative.
  - operation: species-identification
    summary: Confirm the species of each isolate before comparison across isolates.
    methods: [assembly-based-species-identification, read-based-taxonomic-classification]
    notes: >-
      Isolates compared in this protocol may belong to different species, so the
      species of each is established rather than assumed: a plasmid shared
      across species is a stronger finding than one shared within a species and
      depends on these calls.
  - operation: subtyping
    summary: Group the host genomes, so that a plasmid crossing groups is identifiable.
    methods: [scheme-based-subtyping, distance-based-subtyping]
    notes: >-
      The host subtype distinguishes horizontal transfer from clonal spread, as
      the same plasmid in isolates of different subtypes is not accounted for by
      host relatedness. A scheme is preferred, the sequence type being the label
      used in reporting; add distance-based grouping where all isolates share
      one sequence type.
  - operation: genome-annotation
    summary: Annotate the assembled genomes. Required for a core gene alignment.
    methods: [structural-and-functional-annotation]
    optional: true
    notes: Not required where genomes are aligned without a pangenome step.
  - operation: genome-alignment
    title: Bacterial genome alignment
    summary: Align the genomes of isolates sharing a subtype.
    methods: [core-gene-alignment, multiple-sequence-alignment]
    notes: >-
      Either approach is applicable. Core gene alignment additionally yields
      gene presence and absence, used subsequently for comparing plasmid gene
      content. Reference-based alignment of reads, as in the bacterial
      phylogenomic surveillance protocol, is an equivalent route where SNP
      resolution between close isolates is required.
  - operation: recombination-filtering
    summary: Mask recombinant regions before building the bacterial tree.
    methods: [iterative-recombination-detection]
    optional: true
  - operation: phylogenetic-inference
    title: Bacterial phylogeny
    summary: Build a tree of the bacterial genomes.
    methods: [maximum-likelihood-phylogeny]
  - operation: pairwise-distance-calculation
    title: Bacterial genome distances
    summary: Quantify relatedness between genomes of the same subtype.
    methods: [snp-distance-matrix]
  - operation: amr-gene-detection
    summary: Detect the resistance genes and mutations each isolate carries.
    methods: [acquired-amr-gene-detection, point-mutation-resistance-detection]
    optional: true
    notes: >-
      Applicable where the element of concern carries resistance genes.
      Performed before plasmid typing, the results allow subsequent steps to
      establish which plasmid carries a determinant rather than only which
      isolates carry it. The AMR gene detection protocol covers this analysis
      and its reporting requirements.
  - operation: plasmid-typing
    summary: Identify plasmid contigs and call which plasmid types each genome carries.
    methods: [alignment-based-plasmid-typing]
    notes: >-
      Call each typed plasmid present or absent per genome from the tabular
      output. Absence in a fragmented assembly is recorded as unresolved rather
      than negative.
  - operation: genome-annotation
    title: Plasmid annotation
    summary: Annotate the extracted plasmid sequences.
    methods: [structural-and-functional-annotation]
    notes: >-
      Annotate plasmids with the same tool and version used for the genomes, so
      that gene names are comparable.
  - operation: genome-alignment
    title: Plasmid alignment
    summary: Align plasmid sequences within each type or group of plasmids.
    methods: [multiple-sequence-alignment, core-gene-alignment]
    optional: true
    notes: >-
      Align one group of same-type plasmids at a time, as plasmids of different
      types are not homologous end to end. Core gene alignment additionally
      reports plasmid gene presence and absence, where related plasmids commonly
      differ. Not required where plasmids are compared only by pairwise identity
      and coverage.
  - operation: pairwise-distance-calculation
    title: Plasmid similarity
    summary: Quantify similarity between the plasmids of one type across genomes.
    selection: multiple
    methods: [snp-distance-matrix, pairwise-nucleotide-identity]
    notes: >-
      SNP distances from a plasmid alignment measure substitution; pairwise
      identity and coverage additionally capture gain, loss, and rearrangement.
      Report both, as plasmids matching closely over part of their length are
      otherwise described as near-identical.
  - operation: phylogenetic-inference
    title: Plasmid phylogeny
    summary: Build a tree of the plasmid sequences, for comparison against the host tree.
    methods: [maximum-likelihood-phylogeny]
    optional: true
    notes: >-
      Applicable only where sufficient plasmid sequence is conserved across the
      group to support a tree. Required for the tanglegram comparison in the
      following step; otherwise plasmid presence annotated on the bacterial tree
      addresses the same question more reliably.
  - operation: visualization
    title: Plasmid comparison and distribution
    summary: Draw the plasmid comparisons and the distribution of plasmids across genomes.
    methods: [plasmid-alignment-visualization, plasmid-network-diagram, tree-trait-annotation, tanglegram-comparison]
    notes: >-
      Annotate the bacterial tree with plasmid presence to show gain and loss
      within lineages; construct the similarity network, filtered to edges
      between different subtypes, to identify candidate transfer endpoints; and
      draw alignments of the groups these views identify. Where resistance
      determinants were detected, annotate the tree with the gene calls to
      establish whether a determinant tracks the plasmid. The tanglegram
      requires a supported plasmid tree.
  - operation: summary-and-interpretation
    summary: Assess transfer against bacterial relatedness and the epidemiological data.
    methods: [plasmid-transfer-assessment, genotype-phenotype-comparison]
    notes: >-
      Closely related plasmids in isolates of different subtypes are candidate
      transfer events, and are equally consistent with acquisition by both
      isolates from an unsampled common source. The susceptibility comparison
      applies where determinants were detected and matched results exist; a
      determinant that is not expressed remains transmissible, so disagreement
      does not weaken the transfer finding.

---

Plasmids and other mobile genetic elements move between bacterial lineages, so an outbreak may be driven by an element rather than by a strain. Such an outbreak is not apparent in a conventional phylogeny: the isolates are not closely related, and no link is evident until the plasmids they carry are compared directly.

The protocol therefore runs two analyses over the same isolates and interprets them together. The first establishes how the bacterial genomes are related, which distinguishes a plasmid transmitted with its host from one moving between hosts. The second resolves, types, and compares the plasmid sequences. Plasmids differ from chromosomes in ways that affect every step: they are repetitive and difficult to assemble from short reads, they gain and lose sequence readily, and their modularity means that two plasmids of the same type are not necessarily the same plasmid.

Two limitations apply. Without long reads, plasmids are rarely resolved as complete sequences and plasmid calls rest on fragmented evidence. The endpoint of the analysis is a set of candidate transfer events for epidemiological investigation: closely related plasmids in unrelated hosts are consistent with transfer between them, and equally with acquisition by both hosts from an unsampled common source.

### Sequencing and analysis record

Record with the results: the sequencing assay for both read types; the read and assembly assessment outcomes per isolate; the assembly approach and whether each plasmid was recovered as a circular contig; the plasmid database and its version; the typing schemes; the alignment and filtering parameters; and the identity and coverage thresholds applied in calling plasmids related. Record which isolates were assembled from short reads alone, as their absent plasmid calls are unresolved rather than negative.
