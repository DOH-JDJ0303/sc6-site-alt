---
title: Antimicrobial resistance determinant detection
step_title: Resistance determinant detection
order: 15
selection: multiple   # acquired genes and resistance mutations are found separately
summary: Detect the acquired genes and known mutations that confer antimicrobial resistance in each isolate.
inputs: [Genome assemblies or variant calls, Curated AMR database]
outputs: [Resistance gene calls per isolate, Resistance mutation calls per isolate]
---
Resistance is carried in two different ways, and they are found by different means. Acquired genes are detected by searching the sequence against a curated database of known determinants. Resistance conferred by point mutations in a chromosomal gene is detected by checking specific positions, which requires knowing that those positions could be evaluated at all.

A detection is a statement about sequence, not about the patient's treatment options. Results are reported with the workflow and database versions that produced them, with gene detections kept separate from mutation findings, and with the isolates where a determinant could not be evaluated distinguished from those where it was absent.
