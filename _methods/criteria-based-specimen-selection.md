---
title: Criteria-based specimen selection
operation: sample-selection
requires: [raw-reads, specimen-roster]
produces: [raw-reads]   # the selected subset of the same reads
summary: Select the specimens that meet the investigation's stated criteria from the roster, and reconcile repeat sequencing of the same specimen.
use_when:
  - The analysis has to describe a defined population, such as every eligible specimen in a date range, facility, or investigation.
  - Counts will be reported by group, so the denominator has to be defensible.
  - Specimens may have been sequenced more than once, or sequenced data may exist for specimens outside the investigation.
avoid_when:
  - when: The question is whether a set of cases are closer to each other than to the wider population, which needs background samples chosen for comparison.
    use: epidemiologically-informed-sample-selection
implementations:
  - name: Inclusion criteria and specimen roster recorded with the analysis
---
Start from the roster rather than from the sequencing run. Working from what happens to have been sequenced hides the specimens that were eligible but have no data, and those are exactly the ones a count has to acknowledge.

Apply the criteria as written, and record for each eligible specimen whether it was analyzed, failed quality assessment, or was never sequenced. Where a specimen was sequenced more than once, choose one result as primary by a stated rule, so the same specimen is not counted twice.

Keep the identifiers stable. Every later result is reported against the specimen ID, and linking calls back to sample type and facility at the end depends on that link holding throughout.

> **Placeholder.** Eligibility criteria, the rule for choosing between repeat runs, and how specimens without data are reported are still to be defined locally.
