---
title: Typing scheme selection
operation: reference-selection
requires: [species-calls]
produces: [typing-scheme]
summary: Choose the recognized scheme or dataset that types, clades, lineages, or subtypes will be assigned from.
use_when:
  - A later step assigns a clade, lineage, subtype, or sequence type and needs a scheme to assign it from.
  - Results have to be comparable with other laboratories or with your own historical records.
avoid_when:
  - when: The step needs a reference genome to map reads against rather than a scheme.
    use: lineage-matched-reference-selection
  - when: No scheme exists for the organism, so grouping has to come from a tree or distances.
    use: distance-based-reference-screening
implementations:
  - name: PubMLST
    url: https://pubmlst.org/
  - name: Nextclade datasets
    url: https://github.com/nextstrain/nextclade_data
---
The species determines which schemes apply, so confirm it before choosing. Prefer the scheme your reporting partners already use, since a type label is only useful if it means the same thing to the people receiving it.

Record the scheme and its version with the analysis. Schemes are revised as new diversity is described, and the same genome can be assigned different labels under different versions, so results without a recorded version cannot be compared with later ones.

Where more than one resolution exists for a species, choose by what the result has to support: a conventional sequence type for reporting and continuity, a core genome scheme for distinguishing isolates within a lineage. These are not exclusive, and both can be applied to the same samples.

> **Placeholder.** The schemes used for each species, and which are considered reportable, are still to be defined locally.
