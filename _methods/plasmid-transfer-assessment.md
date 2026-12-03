---
title: Plasmid transfer assessment
operation: summary-and-interpretation
requires:
  - plasmid-typing-calls
  - [identity-matrix, snp-distances]   # any one measure of plasmid similarity
  - typing-calls
  - epi-data
produces: [transfer-assessment]
summary: Judge whether a plasmid is spreading with one bacterial strain or moving between strains, and identify the links worth investigating.
use_when:
  - Closely related plasmids have been found in more than one isolate and you need to say what that means.
  - Both bacterial typing and plasmid similarity results are available for the same isolates.
  - The conclusion will direct an epidemiological investigation, so the candidate links have to be narrowed.
avoid_when:
  - when: The question is only whether the bacterial isolates themselves are related.
    use: threshold-and-epi-interpretation
combine_with:
  - use: threshold-and-epi-interpretation
    why: Assess relatedness of the host genomes first, since that is what distinguishes clonal spread of a plasmid from transfer between strains.
implementations:
  - name: Assessment recorded with the analysis
---
Read the bacterial relatedness and the plasmid similarity together. Closely related plasmids in closely related isolates is clonal spread: the plasmid is travelling with its host, and the investigation is a bacterial transmission investigation. Closely related plasmids in isolates of different sequence types, or different species, cannot be explained that way, and those are the candidate horizontal transfer events.

Before accepting that reading, check what else would produce it. Both isolates may have acquired the plasmid from an unsampled common source, inside a co-colonized patient or a contaminated environment, rather than from each other. A widely distributed plasmid family may be common in the local population, in which case two isolates sharing it means little without background isolates to compare against. The plasmid similarity may also rest on a conserved backbone while the two sequences differ elsewhere, which the alignment figures will show and the identity figures will not.

Then extract the person, place, and time data for the isolates that carry the related plasmids, prioritizing the pairs that cross sequence types or species, and state which epidemiological links are worth checking and why. The genomic result narrows where to look; it does not establish that transfer occurred, nor in which direction, and a plasmid can move without either patient ever being linked to the other.

> **Placeholder.** The plasmid similarity thresholds used to call plasmids related, the background collection they are judged against, and the wording used to report suspected horizontal transfer are still to be defined locally.
