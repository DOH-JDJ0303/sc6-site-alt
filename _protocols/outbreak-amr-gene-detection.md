---
title: AMR gene detection in an outbreak
summary: Identify which antimicrobial resistance genes and known resistance mutations the outbreak isolates carry, using a validated workflow and curated database, and summarize them against susceptibility results where available.
organisms: [Bacteria]
inputs: [raw-reads, specimen-roster, epi-data, candidate-references, amr-database, phenotypic-ast, plasmid-references]
input_notes:
  specimen-roster: The isolates meeting the outbreak inclusion criteria, with stable isolate and specimen identifiers. This is the denominator the summary counts are taken over.
  epi-data: Collection dates, locations, and unit or facility for the same isolates, used to summarize findings by time and place.
  candidate-references: Only if a reference-based method is used.
  amr-database: The curated resistance database used by the validated workflow, with its version.
  phenotypic-ast: Optional. Phenotypic susceptibility results for the same isolates.
  plasmid-references: Only for the optional plasmid context step.
result: An isolate-level results table and an outbreak summary showing which resistance determinants were detected, how many evaluable isolates carried each, and any available susceptibility results. Gene detections are kept separate from mutation findings, and isolates that could not be evaluated are distinguished from those with no determinant detected.
submitter:
  name: Andrew Lang
  github: AndrewLangVT
steps:
  - operation: sample-selection
    title: Sample selection
    summary: Apply the inclusion criteria and link each isolate to its reads and metadata.
    methods: [criteria-based-specimen-selection]
    notes: >-
      Reconcile repeat sequencing of the same isolate before analysis, so one
      isolate contributes one result to the counts.
  - operation: read-processing
    title: Read processing
    summary: Assess the reads and trim them, recording which isolates could not be evaluated.
    methods: [read-quality-assessment, contamination-screening, quality-and-adapter-trimming]
    notes: >-
      Assessing and trimming are one pass over the data: a tool such as fastp
      writes the cleaned reads and the quality report together. Isolates that
      fail here become the "could not be evaluated" category in the final
      summary, so record them rather than dropping them silently.
  - operation: genome-assembly-and-variant-calling
    title: Genome assembly
    summary: Assemble each isolate, which the species call and the gene search both work from.
    methods: [de-novo-assembly, hybrid-genome-assembly]
    notes: >-
      Most resistance gene workflows read assemblies, and so does the species
      identification that chooses the database. Hybrid assembly additionally
      shows whether a determinant sits on a plasmid or the chromosome.
  - operation: species-identification
    title: Species identification
    summary: Confirm the species from the assembly; it decides the database and catalogue.
    methods: [assembly-based-species-identification, read-based-taxonomic-classification]
    notes: >-
      The species determines which resistance database and which mutation
      catalogue apply, so identify it from the assembly rather than from reads
      wherever one exists. Review mixed or unresolved isolates before
      interpreting any species-specific finding.
  - operation: reference-selection
    title: Reference selection
    summary: Select a reference genome for the confirmed species, if using a reference-based method.
    methods: [lineage-matched-reference-selection, distance-based-reference-screening]
    optional: true
    notes: Skip for a de novo assembly approach. Record the reference used either way.
  - operation: genome-assembly-and-variant-calling
    title: Variant calling
    summary: Call variants against the reference, for catalogued resistance positions.
    methods: [reference-based-snp-calling]
    optional: true
    notes: >-
      Only for the mutation route, where the workflow evaluates catalogued
      positions from variant data rather than from the assembly. Calling against
      a reference from reads is more accurate than reading the same positions
      out of an assembly, so prefer it where the reads are available.
  - operation: amr-gene-detection
    title: Resistance determinant detection
    summary: Analyze each evaluable isolate with the validated workflow and database.
    methods: [acquired-amr-gene-detection, point-mutation-resistance-detection]
    notes: >-
      Run acquired gene detection for every species. Add mutation detection when
      the analysis also evaluates known resistance-associated mutations, and
      review whether the relevant positions could be evaluated at all. Keep the
      two sets of findings separate throughout.
  - operation: plasmid-typing
    title: Plasmid context for determinants
    summary: Check whether a determinant sits on a plasmid or the chromosome.
    methods: [alignment-based-plasmid-typing]
    optional: true
    notes: >-
      Worth doing when the same determinant appears in isolates that are not
      closely related, because that pattern is what a mobile element produces.
      It depends on assembly contiguity: a hybrid assembly can place a gene on
      a plasmid contig, while a fragmented short-read assembly usually cannot.
      To compare the plasmids themselves and judge transfer, continue with the
      plasmid-associated outbreak protocol.
  - operation: summary-and-interpretation
    title: Summary and interpretation
    summary: Summarize the determinants found, and read them against the laboratory results.
    methods: [amr-outbreak-summary, genotype-phenotype-comparison]
    notes: >-
      Count isolates carrying each determinant among those that could be
      evaluated, keeping detected, not detected, and not evaluable distinct. Add
      the susceptibility comparison where matched phenotypic results exist,
      linking by isolate identifier; disagreements in either direction go to
      laboratory review rather than being resolved in favour of one result.

---
This protocol identifies the resistance determinants present in a defined set of outbreak isolates. It is a gene-targeted analysis, not a relatedness analysis: it says what the isolates carry, not whether they are related to one another. That second question is answered by the bacterial phylogenomic surveillance protocol, and the two are usually run together, because a shared resistance gene means something different in closely related isolates than in unrelated ones.

Resistance is carried in two ways that are found differently. Acquired genes are detected by searching the sequence against a curated database. Resistance conferred by mutations in chromosomal genes is detected by checking specific catalogued positions, where a position with no coverage supports no conclusion at all. The protocol keeps those findings separate from start to finish, because they have different evidence bases and different failure modes.

Where the same determinant turns up in isolates that are not closely related,
the next question is whether it is moving on a plasmid, which the
plasmid-associated outbreak protocol answers.

Throughout, three outcomes are kept distinct for every isolate and every determinant: detected, looked for and not detected, and could not be evaluated. Collapsing the last two is the most common way this analysis misleads, since fragmented assemblies and failed isolates then appear as negative results.

### Sequencing and analysis record

Record, alongside the results: the sequencing assay, the read and assembly quality review, the assembly approach, the reference if one was used, and the versions of the analysis workflow and the resistance database. Document variant calling if it was performed. Databases and workflows are revised frequently, so a re-analysis of the same isolates months later can report different determinants, and the versions are what make the earlier result interpretable.
