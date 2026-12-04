---
title: AMR gene detection in an outbreak
summary: Identify which antimicrobial resistance genes and known resistance mutations the outbreak isolates carry, using a validated workflow and curated database, and summarize them against susceptibility results where available.
organisms: [Bacteria]
inputs: [raw-reads, specimen-roster, epi-data, candidate-references, amr-database, phenotypic-ast, plasmid-references]
input_notes:
  specimen-roster: The isolates meeting the outbreak inclusion criteria, with stable isolate and specimen identifiers; provides the denominator for the summary counts.
  epi-data: Collection dates, locations, and unit or facility for the same isolates, used to summarize findings by time and place.
  candidate-references: Required only for reference-based variant calling.
  amr-database: The curated resistance database used by the validated workflow, with its version.
  phenotypic-ast: Optional; phenotypic susceptibility results for the same isolates.
  plasmid-references: Required only for the optional plasmid context step.
result: An isolate-level results table and an outbreak summary reporting which resistance determinants were detected and the number of evaluable isolates carrying each, with susceptibility results where available. Gene detections are reported separately from mutation findings, and isolates that could not be evaluated are distinguished from those in which no determinant was detected.
submitter:
  name: Andrew Lang
  github: AndrewLangVT
steps:
  - operation: sample-selection
    summary: Apply the inclusion criteria and link each isolate to its reads and metadata.
    methods: [criteria-based-specimen-selection]
    notes: >-
      Reconcile repeat sequencing of the same isolate before analysis, so that
      each isolate contributes one result to the counts.
  - operation: read-processing
    summary: Assess the reads and trim them, recording which isolates could not be evaluated.
    methods: [read-quality-assessment, contamination-screening, quality-and-adapter-trimming]
    notes: >-
      Assessment and trimming are performed in a single pass. Isolates that fail
      assessment constitute the not-evaluable category in the final summary and
      are recorded as such.
  - operation: genome-assembly-and-variant-calling
    title: Genome assembly
    summary: Assemble each isolate; species identification and determinant detection are performed on the assembly.
    methods: [de-novo-assembly, hybrid-genome-assembly]
    notes: >-
      Most resistance gene workflows require assemblies, as does the species
      identification that selects the database. Hybrid assembly additionally
      resolves whether a determinant is plasmid-borne or chromosomal.
  - operation: species-identification
    summary: Confirm the species from the assembly; it determines the database and catalogue.
    methods: [assembly-based-species-identification, read-based-taxonomic-classification]
    notes: >-
      The species determines the applicable resistance database and mutation
      catalogue, and is identified from the assembly where one exists. Review
      mixed or unresolved isolates before interpreting species-specific
      findings.
  - operation: reference-selection
    summary: Select a reference genome for the confirmed species, for reference-based methods.
    methods: [lineage-matched-reference-selection, distance-based-reference-screening]
    optional: true
    notes: Not required for a de novo assembly approach. Record the reference used.
  - operation: genome-assembly-and-variant-calling
    title: Variant calling
    summary: Call variants against the reference, for catalogued resistance positions.
    methods: [reference-based-snp-calling]
    optional: true
    notes: >-
      Applies to the mutation route, in which catalogued positions are evaluated
      from variant data rather than from the assembly. Calling against a
      reference from reads is more accurate than reading the same positions from
      an assembly and is preferred where reads are available.
  - operation: amr-gene-detection
    summary: Analyze each evaluable isolate with the validated workflow and database.
    methods: [acquired-amr-gene-detection, point-mutation-resistance-detection]
    notes: >-
      Acquired gene detection applies to all species. Mutation detection applies
      where catalogued resistance mutations are evaluated; record whether the
      relevant positions were evaluable. The two sets of findings are reported
      separately.
  - operation: plasmid-typing
    title: Plasmid context for determinants
    summary: Check whether a determinant sits on a plasmid or the chromosome.
    methods: [alignment-based-plasmid-typing]
    optional: true
    notes: >-
      Applicable where the same determinant occurs in isolates that are not
      closely related, a pattern consistent with a mobile element. Results
      depend on assembly contiguity: a hybrid assembly can place a gene on a
      plasmid contig, a fragmented short-read assembly generally cannot.
      Comparison of the plasmids themselves is covered by the
      plasmid-associated outbreak protocol.
  - operation: summary-and-interpretation
    summary: Summarize the determinants detected and compare them with the laboratory results.
    methods: [amr-outbreak-summary, genotype-phenotype-comparison]
    notes: >-
      Count isolates carrying each determinant among those evaluable, keeping
      detected, not detected, and not evaluable distinct. The susceptibility
      comparison applies where matched phenotypic results exist, linked by
      isolate identifier; disagreement in either direction is referred to
      laboratory review rather than resolved in favour of one result.

---

This protocol identifies the resistance determinants present in a defined set of outbreak isolates. It is a gene-targeted analysis and does not establish relatedness between isolates; that question is addressed by the bacterial phylogenomic surveillance protocol, and the two are commonly run together, as a shared resistance gene carries a different implication in closely related isolates than in unrelated ones.

Resistance is carried in two forms, detected by different means. Acquired genes are detected by searching the sequence against a curated database. Resistance conferred by mutation in chromosomal genes is detected by evaluating specific catalogued positions, at which a position without coverage supports no conclusion. The two sets of findings are reported separately throughout, having different evidence bases and different failure modes.

Where the same determinant occurs in isolates that are not closely related, whether it is mobilized on a plasmid is addressed by the plasmid-associated outbreak protocol.

Three outcomes are kept distinct for every isolate and determinant: detected, evaluated and not detected, and not evaluable. Collapsing the latter two reports fragmented assemblies and failed isolates as negative results.

### Sequencing and analysis record

Record with the results: the sequencing assay; the read and assembly assessment outcomes; the assembly approach; the reference, where used; the variant calling approach, where performed; and the versions of the analysis workflow and the resistance database. Databases and workflows are revised frequently, and re-analysis of the same isolates may report different determinants, so the recorded versions are required for the earlier result to remain interpretable.
