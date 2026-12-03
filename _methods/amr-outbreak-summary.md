---
title: AMR outbreak summary
operation: summary-and-interpretation
requires:
  - [amr-gene-calls, amr-mutation-calls]   # any one: genomic resistance findings
  - epi-data
produces: [amr-assessment]
summary: Count isolates carrying each reported determinant among those that could be evaluated, and interpret the result against the outbreak's time and place.
use_when:
  - The question asks which resistance determinants are involved in an outbreak.
  - Findings will be summarized for an investigation team rather than reported per isolate only.
  - Some isolates could not be evaluated, so the counts need stated denominators.
avoid_when:
  - when: The question is whether the isolates themselves are related to one another.
    use: threshold-and-epi-interpretation
combine_with:
  - use: genotype-phenotype-comparison
    why: Add it where susceptibility results exist, so genomic findings are read alongside laboratory results.
implementations:
  - name: Summary recorded with the analysis
---
Count isolates, with the evaluable isolates as the denominator for each determinant. Keep three categories distinct throughout: the determinant was detected, it was looked for and not detected, and it could not be evaluated. Collapsing the last two understates uncertainty in exactly the cases where it matters most.

Summarize by collection period or facility only where the numbers support it. A gene found in three of four isolates from one unit and one of twelve from another is a pattern worth describing; the same counts from two isolates each are not.

A shared determinant is not evidence of transmission. The same gene in several isolates is consistent with a spreading strain, with a plasmid moving between strains, and with independent acquisition under drug pressure, and these are told apart by relatedness and plasmid analysis rather than by the gene list. State which of those questions this analysis did and did not address, and keep gene detections separate from mutation findings in every summary.

> **Placeholder.** Reportable determinants, the groupings used for summaries, and the wording used to report resistance findings are still to be defined locally.
