---
title: Plasmid-associated outbreak investigation
summary: Determine whether a plasmid or other mobile element is spreading between bacterial isolates, by resolving plasmid sequences, comparing them across genomes, and reading the result against bacterial relatedness and epidemiological data.
organisms: [Bacteria]
inputs: [raw-reads, long-reads, contextual-samples, epi-data, plasmid-references, amr-database, phenotypic-ast, typing-scheme]
input_notes:
  long-reads: Strongly recommended. Short reads alone rarely resolve a plasmid as a complete sequence, which limits every later step.
  contextual-samples: Isolates from outside the investigation, needed to judge whether a plasmid is unusual locally or common in the population.
  plasmid-references: A curated plasmid database, or reference sequences for the elements of concern.
  amr-database: Only for the optional resistance determinant step, when the element of concern carries resistance genes.
  typing-scheme: For the scheme-based subtyping route, which is the one to prefer here.
  phenotypic-ast: Optional. Susceptibility results for the same isolates, compared against the determinants detected.
result: A summary of which typed plasmids are present in which genomes, quantitative and visual comparisons of the plasmid sequences themselves, and an assessment of whether the plasmid is spreading with one strain or moving between strains.
submitter:
  name: Daniel Evans
  org: Minnesota Department of Health
  email: dan.r.evans@state.mn.us
steps:
  - operation: sample-selection
    title: Sample selection
    summary: Select the isolates under investigation together with contextual isolates.
    methods: [epidemiologically-informed-sample-selection]
    notes: >-
      Include isolates of other species and sequence types from the same setting
      and period. Horizontal transfer is identified by finding the same plasmid
      in unrelated hosts, so a collection restricted to one species or one
      sequence type cannot show it.
  - operation: read-processing
    title: Read processing
    summary: Assess and prepare both read types, recording which isolates are fit to use.
    methods: [read-quality-assessment, contamination-screening, quality-and-adapter-trimming, long-read-filtering]
    notes: >-
      Assess both short and long reads, and prepare each in the way that suits
      it: short reads are trimmed, long reads filtered by length and accuracy.
      Length is what resolves the repeats that fragment plasmid assemblies, so
      prefer keeping long reads over keeping many. Contamination matters more
      than usual here, since reads from a second organism can be assembled into
      contigs that are then assigned as plasmids.
  - operation: genome-assembly-and-variant-calling
    title: Bacterial genome assembly
    summary: Assemble each genome, resolving plasmids where possible, and check the result.
    methods: [hybrid-genome-assembly, de-novo-assembly]
    notes: >-
      Check length and contiguity per isolate as part of this step, and record
      which isolates were assembled from short reads alone: contiguity decides
      whether plasmid contigs can be assigned confidently, so their absent
      plasmid calls are unresolved rather than negative.
      Hybrid assembly from short and long reads is the ideal, because it
      recovers plasmids as complete circular contigs. Short-read-only or
      long-read-only assembly is acceptable, but plasmids will be fragmented or
      less accurate, and every plasmid call that follows inherits that
      limitation.
  - operation: species-identification
    title: Species identification
    summary: Confirm the species of every isolate before comparing across them.
    methods: [assembly-based-species-identification, read-based-taxonomic-classification]
    notes: >-
      This protocol compares isolates that may belong to different species, so
      the species of each has to be established rather than assumed. A plasmid
      shared across two species is a stronger finding than one shared within a
      species, and it rests entirely on these calls being right.
  - operation: subtyping
    title: Subtyping
    summary: Group the host genomes, so a plasmid crossing groups can be recognized.
    methods: [scheme-based-subtyping, distance-based-subtyping]
    notes: >-
      The host's subtype is what makes horizontal transfer visible later: the
      same plasmid in isolates of different subtypes is the pattern that
      distinguishes transfer from clonal spread. Prefer a scheme here, since a
      sequence type is the label a report and an investigation will use; add a
      distance-based grouping where every isolate shares one sequence type.
  - operation: genome-annotation
    title: Genome annotation
    summary: Annotate the assembled genomes. Required for a core gene alignment.
    methods: [structural-and-functional-annotation]
    optional: true
    notes: Skip this step if you intend to align genomes without a pangenome step.
  - operation: genome-alignment
    title: Bacterial genome alignment
    summary: Align the genomes of isolates sharing a type.
    methods: [core-gene-alignment, multiple-sequence-alignment]
    notes: >-
      Either approach works. A core gene alignment also yields gene presence and
      absence, which is useful later for comparing plasmid gene content. A
      reference-based alignment of reads, as used in the bacterial phylogenomic
      surveillance protocol, is an equally valid route to this alignment when
      SNP resolution between close isolates matters more.
  - operation: recombination-filtering
    title: Recombination filtering
    summary: Mask recombinant regions before building the bacterial tree.
    methods: [iterative-recombination-detection]
    optional: true
  - operation: phylogenetic-inference
    title: Bacterial phylogeny
    summary: Build a tree of the bacterial genomes.
    methods: [maximum-likelihood-phylogeny]
  - operation: pairwise-distance-calculation
    title: Bacterial genome distances
    summary: Quantify relatedness between genomes of the same type.
    methods: [snp-distance-matrix]
  - operation: amr-gene-detection
    title: Resistance determinant detection
    summary: Detect the resistance genes and mutations each isolate carries.
    methods: [acquired-amr-gene-detection, point-mutation-resistance-detection]
    optional: true
    notes: >-
      Include this when the element of concern carries resistance genes, which
      is the usual reason a plasmid investigation starts. Running it before
      plasmid typing lets the next steps ask which plasmid carries the gene,
      rather than only which isolates have it. The AMR gene detection protocol
      covers this analysis on its own, including the reporting rules.
  - operation: plasmid-typing
    title: Plasmid detection and typing
    summary: Identify plasmid contigs and call which plasmid types each genome carries.
    methods: [alignment-based-plasmid-typing]
    notes: >-
      Use the tabular output to call each typed plasmid present or absent per
      genome. Treat absence in a fragmented assembly as unresolved rather than
      negative.
  - operation: genome-annotation
    title: Plasmid annotation
    summary: Annotate the extracted plasmid sequences.
    methods: [structural-and-functional-annotation]
    notes: >-
      Annotate the plasmids with the same tool and version used for the genomes,
      so gene names are comparable between the two.
  - operation: genome-alignment
    title: Plasmid alignment
    summary: Align plasmid sequences within each type or group.
    methods: [multiple-sequence-alignment, core-gene-alignment]
    optional: true
    notes: >-
      Align one group of same-type plasmids at a time; plasmids of different
      types are not homologous end to end. A core gene approach also reports
      plasmid gene presence and absence, which is often where related plasmids
      differ. Skip this step when plasmids are compared only by pairwise
      identity and coverage.
  - operation: pairwise-distance-calculation
    title: Plasmid similarity
    summary: Quantify how similar the plasmids of one type are between genomes.
    selection: multiple
    methods: [snp-distance-matrix, pairwise-nucleotide-identity]
    notes: >-
      SNP distances from a plasmid alignment measure substitution; pairwise
      identity and coverage also capture the gain, loss, and rearrangement that
      plasmids undergo. Reporting both avoids calling two plasmids nearly
      identical when they match closely over only part of their length.
  - operation: phylogenetic-inference
    title: Plasmid phylogeny
    summary: Build a tree of the plasmid sequences, for comparison against the host tree.
    methods: [maximum-likelihood-phylogeny]
    optional: true
    notes: >-
      Only where enough plasmid sequence is conserved across the group for a
      tree to have support. This is what the tanglegram comparison in the next
      step compares against the bacterial tree; without it, plasmid presence on
      the bacterial tree answers the same question more reliably.
  - operation: visualization
    title: Plasmid comparison and distribution
    summary: Draw the plasmid comparisons and the distribution of plasmids across genomes.
    methods: [plasmid-alignment-visualization, plasmid-network-diagram, tree-trait-annotation, tanglegram-comparison]
    notes: >-
      A useful order is: annotate the bacterial tree with plasmid presence to see
      gain and loss within lineages, build the similarity network to find
      connections that cross sequence types, and draw the alignments of the
      groups those two views single out. Where resistance determinants were
      detected, annotating the tree with the gene calls as well shows whether a
      gene tracks the plasmid or appears independently of it. Filter the network to edges between
      different sequence types to find the candidate endpoints of transfer. The
      tanglegram is optional and needs a plasmid tree with real support.
  - operation: summary-and-interpretation
    title: Summary and interpretation
    summary: Judge transfer against bacterial relatedness and the epi data.
    methods: [plasmid-transfer-assessment, genotype-phenotype-comparison]
    notes: >-
      The transfer assessment is the protocol's answer: closely related plasmids
      in isolates of different subtypes are candidate transfer events, and
      equally consistent with both isolates acquiring the plasmid from an
      unsampled common source. Add the susceptibility comparison where
      determinants were detected and matched results exist; a determinant that
      is not expressed still spreads, so disagreement there does not weaken the
      transfer finding.

---
Plasmids and other mobile genetic elements move between bacterial lineages, so an outbreak can be driven by an element rather than by a strain. A plasmid-associated outbreak looks unremarkable in a conventional phylogeny: the isolates are not closely related, and nothing links them until the plasmids they carry are compared directly.

The protocol therefore runs two analyses over the same isolates and reads them together. One establishes how the bacterial genomes are related, which is what distinguishes a plasmid travelling with its host from a plasmid moving between hosts. The other resolves, types, and compares the plasmid sequences themselves. Plasmids differ from chromosomes in ways that shape every step: they are repetitive and hard to assemble from short reads, they gain and lose sequence readily, and their modularity means that two plasmids of the same type are not necessarily the same plasmid.

Two limitations are worth stating before starting. Without long reads, plasmids are rarely resolved as complete sequences, and plasmid calls rest on fragmented evidence. And the end point of the analysis is a set of candidate transfer events worth investigating epidemiologically: closely related plasmids in unrelated hosts are consistent with transfer between them, and equally with both hosts acquiring the plasmid from an unsampled common source.

### Sequencing and analysis record

Record, alongside the results: the sequencing assay for both read types, the read
and assembly quality review per isolate, the assembly approach and whether each
plasmid was recovered as a circular contig, the plasmid database and version, the
typing schemes, the alignment and filtering choices, and the identity and
coverage thresholds used to call plasmids related. Note which isolates were
assembled from short reads alone, since their absent plasmid calls are
unresolved rather than negative.
