---
title: Epidemiologically informed sample selection
operation: sample-selection
requires: [raw-reads, contextual-samples, epi-data]
produces: [raw-reads]   # the selected subset of the same reads
summary: Choose the cases under investigation together with contextual samples that provide the comparison the question needs.
use_when:
  - You are investigating a defined set of cases, such as a suspected cluster or an exposure under review.
  - Contextual samples of the same species are available from other patients, places, or time periods.
avoid_when:
  - when: The analysis has to describe every specimen meeting stated criteria, such as counts by sample type or facility, rather than compare a cluster against background.
    use: criteria-based-specimen-selection
implementations:
  - name: Sample inclusion criteria recorded with the analysis
---
Selection decides what the result can say. Include every case under investigation whose sequence data passes quality control, and add contextual samples so that genomic closeness means something: without unrelated isolates of the same species for comparison, there is no way to tell whether the cases of interest are closer to each other than to the wider population.

Record why each sample was included or excluded, alongside the analysis. Reviewers of the conclusions need to know whether a case was absent because it was unrelated or because it was never sequenced.

> **Placeholder.** Program-specific inclusion criteria, contextual sampling targets, and quality-control thresholds for this step are still to be defined locally.
