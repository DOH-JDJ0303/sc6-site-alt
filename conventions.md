---
title: Conventions
eyebrow: Contributing
summary: The rules this site is built on, for anyone adding or changing a protocol.
permalink: /conventions/
layout: default
---

This page records the decisions behind how the site is organized, so a new
protocol looks like the ones already here. It is written to be read by a person
or handed to an AI assistant as instructions. The [README](https://github.com/DOH-JDJ0303/sc6-site-alt#readme)
is the reference for field names and syntax; this page is the reference for
judgment calls. Where a rule can be checked mechanically, `tools/validate.py`
checks it, and that is noted.

Rules are numbered for citation ("see C3"), not ranked.

## A. Where new content belongs

**A1. Add a method before adding an operation.** Operations are *what* a step
accomplishes; methods are *how*. A new tool or technique is almost always a new
method on an existing operation. Create an operation only when the step
accomplishes something no existing operation covers.

**A2. One operation, one kind of work.** If an operation's methods start to
answer different questions — assessing reads and assessing assemblies, say —
split it. Methods in one operation should be genuine alternatives to each other,
or complementary parts of one job with `selection: multiple`.

**A3. Group methods into families by how the work is done, not by tool.** A
method covers an approach, with the tools as `implementations`. Scheme-based
subtyping is one method listing MLST, cgMLST, and clade datasets, because the
choice a reader faces is distance-versus-scheme, not tool-versus-tool.

**A4. Two protocols for the same organisms must differ in their required steps.**
Protocols share operations by design, so overlap is expected and is not
duplication. If one protocol's required steps are a subset of another's *for the
same organism group and with the same methods available*, and it differs only by
optional steps, it is a route through that protocol rather than a protocol of its
own — merge it.

The organism qualifier is load-bearing. The bacterial, fungal, and viral
surveillance protocols run the same sequence of operations, and the bacterial
one's required operations are a subset of the fungal one's, but they are properly
separate: how each step is performed differs enough between taxonomic domains to
need its own methods, even though the steps themselves are universal. Compare
required *methods*, not just operations, before concluding two protocols are one.

**A5. One protocol can answer several questions.** Where two questions share a
path and diverge only at the end, make both terminal steps optional and let each
question describe its route. The surveillance protocols answer both "are these
cases related" and "what was found where" this way.

**A6. Expect to serve each organism group.** A question that routes bacteria,
fungi, and viruses needs its steps available in all three protocols, or the
question has to say which organisms it does not cover.

## B. Protocols

**B1. Every protocol is reachable from a question.** The questions are the entry
point; a protocol no question points to is unreachable. *Checked: the validator
notes orphaned protocols.*

**B2. List as `inputs` only what a step consumes.** An input nothing requires is
a promise the protocol does not keep. Describe optional or conditional inputs in
`input_notes` ("Only for the scheme-based subtyping route"). *Checked.*

**B3. Databases and schemes are inputs, not steps.** A resistance database, a
plasmid reference set, and a typing scheme are supplied to the analysis. Picking
one is part of the method that uses it. See C7.

**B4. State the `result`.** One or two sentences on what the reader ends up with,
including the caveats that travel with it — denominators, what could not be
evaluated.

**B5. Credit the contributor.** Use `submitter` (`name` required; `org`, `email`,
`github` optional). If a contributed protocol is later merged into another, carry
the credit into the prose of wherever its steps ended up, so it is not lost.
*Checked: fields and name.*

**B6. End with a record section.** Close the prose with "Sequencing and analysis
record": the assay, the quality review, the references, schemes, databases and
workflow versions to record alongside results. Versions are what make a result
reproducible and comparable with the next investigation.

## C. Steps

**C1. Every step has a `title` and a `summary`.** A step that inherits the
operation's title and shows no summary reads as unfinished next to its
neighbours. *Checked.*

**C2. Titles are noun phrases.** "Variant calling", not "Call variants". The
title is a label in a chain; the imperative belongs in the `summary`.

**C3. The same work carries the same title everywhere.** If two protocols run an
operation for the same purpose, the step title matches word for word. Reserve a
different title for genuinely different work ("Plasmid context for determinants"
is not "Plasmid detection and typing").

**C4. Specialize a title when the step is specific.** "Bacterial genome
alignment", "Plasmid annotation", "Assembly for subtyping" — naming the organism,
the molecule, or the purpose is a specialization, not a style break.

**C5. Repeat an operation when the protocol really does it twice.** Two quality
steps, two annotation steps, two interpretation steps are all fine; give each its
own title and notes.

**C6. Order steps so each one's inputs exist.** A step whose requirements no
earlier step can satisfy is dead on the page. *Checked: every protocol must have
at least one complete path.*

**C7. Do not make a step out of a decision inside a method.** Choosing a scheme
is part of scheme-based subtyping. Choosing a threshold is part of the method
that applies it.

**C8. Do not split what is one pass over the data.** Read assessment and read
trimming are one step because one invocation of one tool produces both the report
and the cleaned reads. Split steps imply repeated work.

**C9. Restrict `methods` to what applies here, and keep them compatible.** With
`selection: multiple`, every listed method must be something a reader could
sensibly run *alongside* the others. Never offer mutually exclusive alternatives
as checkboxes.

**C10. Mark `optional: true` honestly.** Required is the default and renders as
"Required". Optional means the protocol still answers its question without the
step — not merely that the step is often skipped.

**C11. Step notes are for this protocol only.** Advice on choosing between
methods belongs in the methods, where every protocol inherits it.

## D. Methods

**D1. `requires` and `produces` must be true of the tools listed.** If the common
tools read an assembly, do not accept reads: MLST and GAMBIT take assembled
sequence, so their methods require it. A nested list means "any one of these".

**D2. Never widen `requires` to make a path work.** Accepting a resistance
database in place of a plasmid reference set makes the graph connect and the
documentation wrong. Fix the protocol's inputs instead.

**D3. Siblings need `use_when`, and should have `avoid_when`.** A method sharing
an operation with others must say when it is the right choice, and point to the
sibling that fits instead. *Checked: `use_when` is an error, missing `avoid_when`
a warning.*

**D4. `combine_with` only within one multi-select operation.** It is for methods
run together. A relationship across operations — read quality assessment and
assembly assessment — goes in the prose of both. *Checked.*

**D5. Every method is used by a protocol.** A method no step offers is invisible.
*Checked: the validator notes orphaned methods.*

**D6. Link real implementations.** Name the tool and link its canonical page —
repository, project site, or documentation. Where there is no such page, cite the
paper DOI; where there is nothing to link, the name alone is acceptable. Never
invent a URL.

**D7. Mark local policy with a placeholder.** Thresholds, reportable lists, and
local procedures go in a closing blockquote beginning `> **Placeholder.**` rather
than being invented.

**D8. Say what the method cannot establish.** Sketch distances are not SNP
distances; a shared subtype is not a transmission chain; a gene detection is not
a treatment recommendation. The limits are part of the method.

## E. Data types

**E1. One concept per type, with its neighbours ruled out.** Where types are
adjacent, each description says what distinguishes it: a specimen roster
enumerates eligible specimens including unsequenced ones, epi data carries case
context, collection dates are the subset used to calibrate a tree.

**E2. Keep slugs unique across collections.** A method and a data type with the
same slug make "produces" read as circular.

**E3. A step's output has to go somewhere.** Every step produces at least one
data type that a later method requires, or is a terminal step whose output the
reader takes away, named in the protocol's `result`. Two corollaries:

- **A step that transforms its input declares the same type both ways.** Masking
  an alignment takes an alignment and hands on an alignment; masking a reference
  hands on a reference; selecting samples hands on the same reads, fewer of them.
  Do not invent a type for the intermediate state — the transformation is
  described in prose, and a separate type only forces every later method to list
  both.
- **A report nothing consumes never justifies a step.** If a step's only output
  is a record, it is part of the step that produced the thing being recorded:
  checking an assembly is part of assembling it, and read quality is part of read
  processing. The report can still be produced alongside a consumed output — it
  just cannot be the reason a step exists.

**E4. Distinguish absence from missing data.** Where a type records findings, its
description says that "looked for and not found" and "could not be evaluated" are
different values. This is the most common way these analyses mislead.

**E5. Watch the YAML.** Descriptions are unquoted scalars, so a colon followed by
a space breaks the file. Use a comma or a dash instead.

## F. Writing

**F1. Say why, not just what.** Name the failure mode a step prevents. "Mask
repeats" is a command; "unmasked repeats collect spurious variants that inflate
distances" is a reason.

**F2. Prefer prose to lists for reasoning.** Lists are for enumerable things —
implementations, `use_when` entries. Reasoning goes in paragraphs.

**F3. Record versions.** Schemes, databases, and workflows are revised; the same
input can produce different output months later. Every method that depends on a
reference resource says to record its version.

**F4. Write for the reader who will be asked to defend the result.** Denominators,
what was excluded and why, what the analysis did not address.

## G. Before committing

**G1. Run the validator.** `python3 tools/validate.py` resolves every reference,
confirms each protocol has a complete path, and enforces the rules marked
*Checked* above.

**G2. The validator cannot check judgment.** Nothing mechanical catches an
imperative title, a method that overstates what its tools accept, or two
protocols that should be one. Re-read A4, C2, and D1 before adding either.

**G3. Bump the export version when fields change.** Adding a field to the JSON
path export means raising its `version` and documenting it in the README.

## Adding a protocol: checklist

1. Which question does it answer, and is that question on the site? (A1, B1)
2. Do its required steps differ from every existing protocol's? (A4)
3. Which steps are existing operations? Which need a new method, and which
   genuinely need a new operation? (A1, A2)
4. Are the starting inputs all consumed, with conditional ones noted? (B2, B3)
5. Does every step have a noun-phrase title and a summary, matching the titles
   used elsewhere for the same work? (C1, C2, C3)
6. Is anything a step that should be part of a method, or two steps that are one
   pass? (C7, C8)
7. For new methods: `use_when`, `avoid_when`, honest `requires`, real
   implementation links, placeholders for local policy. (D1, D3, D6, D7)
8. `result`, `submitter`, and a record section. (B4, B5, B6)
9. `python3 tools/validate.py`, then re-read A4, C2, and D1 yourself. (G1, G2)
