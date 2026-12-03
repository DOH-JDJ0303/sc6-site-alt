---
title: Genotype and phenotype comparison
operation: summary-and-interpretation
requires:
  - [amr-gene-calls, amr-mutation-calls]   # any one: genomic resistance findings
  - phenotypic-ast
produces: [amr-assessment]
summary: Link resistance findings to matched susceptibility results by isolate and flag the disagreements for laboratory review.
use_when:
  - Phenotypic susceptibility results exist for the same isolates.
  - Genomic findings will be reported to clinicians or infection prevention teams who also see the laboratory results.
  - You need to know whether the workflow performs as expected on your isolates.
avoid_when:
  - The isolates have no matched susceptibility testing, or the testing covers different agents than the determinants detected.
combine_with:
  - use: amr-outbreak-summary
    why: Summarize the findings across the outbreak first, then qualify them with the susceptibility comparison.
implementations:
  - name: Comparison recorded with the analysis
---
Match on the isolate identifier, not the specimen or the patient, since a patient can yield several isolates with different results. Compare agent by agent, and only where the determinant detected and the agent tested correspond.

Disagreements run in both directions and mean different things. A determinant detected with a susceptible result may be a gene that is present but not expressed, a reportability question, or a testing issue. A resistant result with no determinant detected points to a mechanism the database does not cover, a position that could not be evaluated, or a gene missed in a fragmented assembly. Either way the next step is review with the laboratory, not a correction of one result by the other.

Report both results side by side rather than reconciling them into one answer. Neither is a reference standard for the other, and the comparison is most useful as a record of where they agreed and where they did not.

> **Placeholder.** Which agents and determinants are treated as corresponding, and the process for reviewing disagreements with the laboratory, are still to be defined locally.
