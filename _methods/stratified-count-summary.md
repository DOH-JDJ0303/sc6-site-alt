---
title: Stratified count summary
operation: summary-and-interpretation
requires:
  - [typing-calls, species-calls]   # any one: the calls being counted
  - specimen-roster
produces: [summary-table]
summary: Count distinct specimens by call within each reporting group, stating the denominator every count came from.
use_when:
  - The question asks what was found in which groups, such as species and clades by sample type and facility.
  - A table of counts is the deliverable, and readers will compare groups against each other.
  - Some eligible specimens were not analyzed or could not be typed, so the counts need qualifying.
avoid_when:
  - when: The question is whether specific cases are linked to each other.
    use: threshold-and-epi-interpretation
combine_with:
  - use: genotype-phenotype-comparison
    why: Add it when laboratory results are available for the same specimens and should be reported alongside the counts.
implementations:
  - name: Summary table recorded with the analysis
---
Join the calls back to the roster on the specimen identifier, then count distinct specimens, not sequencing runs or results, within each group. A specimen sequenced twice is one specimen.

Report three numbers for every group, not one: eligible, analyzed, and successfully called. A group with two clades found among three specimens, out of forty eligible, supports almost nothing, and only the denominators reveal that. Show groups with no analyzed specimens as explicit rows rather than omitting them, since an empty row says something an absent row does not.

Keep unassigned results visible. Specimens that failed quality assessment, could not be typed under the scheme, or lack a sample type or facility in the roster each belong in the table as their own category. Folding them into a negative count turns missing information into a finding.

Then describe what the table shows in terms of what was observed, and read differences between groups against sampling: groups differ in how many specimens were collected and how many could be typed, so a clade appearing in one sample type and not another may reflect collection practice rather than distribution.

> **Placeholder.** The reporting groups, how facilities are named, and the minimum number of specimens needed before a group is described are still to be defined locally.
