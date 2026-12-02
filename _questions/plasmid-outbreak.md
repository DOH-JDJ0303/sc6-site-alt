---
title: Is this a plasmid-associated outbreak?
order: 6
summary: Find out whether a plasmid or other mobile element is spreading between bacteria, rather than a single strain spreading between cases.
aliases: [plasmid, plasmids, mobile genetic element, MGE, horizontal gene transfer, HGT, horizontal transfer, conjugation, carbapenemase spread, resistance plasmid, mobile element, transposon, same gene unrelated isolates, cross-species spread]
routes:
  - organisms: Bacteria
    protocols:
      - protocol: plasmid-associated-outbreak
        role: Resolve, type, and compare the plasmid sequences, and judge transfer against bacterial relatedness.
      - protocol: outbreak-amr-gene-detection
        role: Run on its own when the question is only which determinants are present; the plasmid protocol includes an optional detection step for use alongside it.
    note: >-
      Run the plasmid analysis when isolates share a resistance gene or
      phenotype but are not closely related, or when the same element turns up
      in more than one species or sequence type. The plasmid protocol includes
      its own bacterial typing and phylogeny, because the distinction between a
      plasmid travelling with one strain and a plasmid moving between strains is
      what the whole analysis rests on. Long-read data makes a large difference
      here: without it, plasmids are rarely resolved as complete sequences.
---
A conventional phylogeny can miss this kind of outbreak entirely. If the element is spreading rather than the strain, the isolates carrying it are not closely related, and nothing connects them until the plasmids themselves are compared.

The result is a set of candidate transfer events, not a demonstration of transfer. Closely related plasmids in unrelated hosts are equally consistent with both hosts acquiring the element from an unsampled common source, such as a co-colonized patient or a contaminated environment.
