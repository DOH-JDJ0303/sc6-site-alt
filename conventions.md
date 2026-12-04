---
title: Conventions
eyebrow: Contributing
summary: The rules this site is built on. Read before adding a protocol.
permalink: /conventions/
layout: default
---

Rules for adding or changing content, written to be read by a person or handed to
an AI assistant. The [README](https://github.com/DOH-JDJ0303/sc6-site-alt#readme)
covers field names and syntax; this page covers judgment. IDs are stable for
citation ("see C3"). *Checked* means `tools/validate.py` enforces it.

<img src="{{ '/assets/img/site-model.svg' | relative_url }}"
     alt="How the site fits together: questions route to protocols, whose steps each name one operation, which offers methods; data types connect a protocol's inputs to what each method requires and produces"
     style="width:100%;height:auto;margin:1.25rem 0;">

## Start here

> **A4.** Two protocols for the same organisms must differ in their *required*
> steps, or they are one protocol with two routes.
>
> **C3.** The same work carries the same step title in every protocol.
>
> **C7, C8.** Don't make a step out of a decision inside a method, or split what
> is one pass over the data.
>
> **D1.** `requires` and `produces` must be true of the tools the method lists.
>
> **E3.** Every step's output is a direct input later, or a deliverable named in
> the protocol's `result`.
>
> **D9.** Prefer accuracy over convenience; where convenience has to win, say so.
>
> **H2.** Declare a field only where it differs from its default. Shared wording
> lives on the operation, so one edit reaches every protocol.
>
> **G1.** Run the validator — and remember it cannot check most of the above.

## A. Where new content belongs

- **A1.** Add a method to an existing operation before creating an operation.
- **A2.** One operation, one kind of work. Its methods are alternatives to each
  other, or complementary parts of one job with `selection: multiple`.
- **A3.** Methods are families by approach, with tools as `implementations` — not
  one method per tool.
- **A4.** Two protocols for the same organisms must differ in required steps, or
  they are one protocol with two routes. Compare required **methods**, not just
  operations: the surveillance protocols' operations nest, but each taxonomic
  domain needs its own methods, so they stay separate.
- **A5.** One protocol can answer several questions. Let each question describe its
  route through it.
- **A6.** A question routing several organism groups needs its steps in each
  group's protocol, or must say which groups it does not cover.

## B. Protocols

- **B1.** Every protocol is reachable from a question. *Checked.*
- **B2.** List as `inputs` only what a step consumes; note conditional ones in
  `input_notes`. *Checked.*
- **B3.** Databases, schemes, and primer sets are inputs, not steps. See C7.
- **B4.** State the `result`, including the caveats that travel with it.
- **B5.** Credit the contributor in `submitter`. If the protocol is later merged
  away, carry the credit into the prose of wherever its steps went. *Checked.*
- **B6.** End with a "Sequencing and analysis record" section: the assay, the
  quality review, and the reference, scheme, database, and workflow versions.

## C. Steps

- **C1.** Every step has a `title` and a `summary`, its own or inherited from its
  operation (H1). *Checked: a step with neither its own value nor a default fails.*
- **C2.** Titles are noun phrases — "Variant calling", not "Call variants". The
  imperative belongs in the `summary`.
- **C3.** The same work carries the same step title in every protocol. Reserve a
  different title for genuinely different work. The operation's default title
  (H1) is how this is kept: leave it undeclared on the step, and where protocols
  agree on a name other than the operation's, set it once as `step_title`.
- **C4.** Specialize a title when the step is specific: "Plasmid annotation",
  "Assembly for subtyping".
- **C5.** Repeat an operation only where the work happens at a **different point
  in the path** or on **different data** — annotating genomes and later their
  plasmids, assembling before subtyping and calling variants after. Two steps of
  one operation at the same point on the same data are one step. *Test: if they
  could be selected together under `selection: multiple`, they are one step.*
- **C6.** Order steps so each one's inputs already exist. *Checked: every protocol
  needs a complete path.*
- **C7.** A selection is its own step only if its output feeds a step other than
  the one choosing it. A reference does; a typing scheme doesn't.
- **C8.** Don't split one pass over the data: read assessment and trimming are one
  step because one tool run produces both the report and the cleaned reads. Nor
  split one operation into a step per method — a count by group and a relatedness
  assessment are both summary and interpretation, offered as methods of one step
  (C5, C9).
- **C9.** Restrict `methods` to what applies, and list them in preferred order,
  most accurate first (D9). Under `selection: multiple`, every listed method must
  be runnable *alongside* the others — never offer exclusive alternatives as
  checkboxes.
- **C10.** `optional: true` means the protocol still answers its question without
  the step, not that the step is often skipped.
- **C11.** Step notes are for this protocol only; method guidance goes in the
  method.

## D. Methods

- **D1.** `requires` and `produces` must be true of the tools listed: MLST and
  GAMBIT read assemblies, so their methods require assembled sequence. A nested
  list means "any one of these".
- **D2.** Never widen `requires` to make a path connect. Fix the protocol's inputs.
- **D3.** A method with siblings needs `use_when`, and should have `avoid_when`
  pointing to the sibling that fits instead. *Checked.*
- **D4.** `combine_with` only within one multi-select operation; cross-operation
  relationships go in prose. *Checked.*
- **D5.** Every method is offered by some protocol step. *Checked.*
- **D6.** Link each implementation's canonical page; cite a DOI where there is
  none; name alone where there is nothing. Never invent a URL.
- **D7.** Local policy goes in a closing `> **Placeholder.**` note, not invented.
- **D8.** Say what the method cannot establish.
- **D9.** Prefer accuracy over convenience. Make the more accurate route the
  default in `use_when` and list it first in a step's `methods`: identify species
  from an assembly, not from reads, wherever an assembly exists or can be
  produced. Where a less accurate route is standard because the better one is
  often impossible — variant calling from assemblies rather than from reads
  against a reference — say both things: that it is less accurate, and that it is
  the right choice when the reads are not available. The balance is a judgment,
  so record it on the page instead of leaving the reader to guess.

## E. Data types

- **E1.** One concept per type, with its neighbours ruled out in the description.
- **E2.** Slugs are unique across collections.
- **E3.** Every step's output is a direct input later, or a deliverable named in
  `result`. Two corollaries: a step that transforms its input declares the **same
  type** both ways (masking an alignment hands on an alignment) rather than
  inventing an intermediate; and a report nothing consumes never justifies a step
  — checking an assembly is part of assembling it.
- **E4.** Where a type records findings, its description distinguishes "not found"
  from "could not be evaluated".
- **E5.** Descriptions are unquoted YAML: a colon followed by a space breaks the
  file.

## F. Writing

- **F1.** Name the failure mode a step prevents, not just the action.
- **F2.** On protocol and method pages, reasoning goes in prose; lists are for
  enumerable things.
- **F3.** Say to record versions of every scheme, database, and workflow.
- **F4.** Write for the reader who will have to defend the result — denominators,
  exclusions, what the analysis did not address.

## G. Before committing

- **G1.** `python3 tools/validate.py`.
- **G2.** It cannot catch an imperative title, a method overstating its tools, or
  two protocols that should be one. Re-read A4, C2, and D1 yourself.
- **G3.** Adding a field to the JSON export means bumping its `version` and
  documenting it in the README.

- **G4.** Clear the validator's warnings about fields that repeat a default (H2).

## H. Defaults

- **H1.** A step inherits every field it does not declare:

  | Step field  | Default                                               |
  |-------------|-------------------------------------------------------|
  | `title`     | the operation's `step_title`, else its `title`        |
  | `summary`   | the operation's `summary`                             |
  | `selection` | the operation's `selection`, else `single`            |
  | `optional`  | `false`                                               |
  | `methods`   | every method of the operation (but see H5)            |

  *Checked: a field with no value and no default to inherit fails validation.*
- **H2.** Declare a field only where it differs from its default. A step that
  repeats its operation's title, summary or selection, or says `optional: false`,
  adds a copy that drifts the next time the default changes. Remove repeats in any
  file you touch; an AI assistant editing this site does so as a matter of course.
  *Checked as a warning, not an error.*
- **H3.** Make shared changes at the default. When wording would suit every
  protocol that uses an operation, put it on the operation (`step_title`,
  `summary`) and delete the copies, so one edit reaches every protocol. Never bend
  a default to fit one protocol; override it in that protocol's step instead.
- **H4.** An override says something the default does not. A step summary that
  only paraphrases the operation's summary is a repeat even though the words
  differ: drop it. Keep one that names this protocol's data, dependency or purpose
  ("Mask recombinant regions. Requires reference-based SNP calling.").
- **H5.** `methods` is the exception. An explicit list is not a repeat even when
  it names every method of the operation: it fixes the preferred order (C9), marks
  the protocol as *specifying* each method rather than permitting it, and keeps a
  method added later out until someone decides it applies. Omit it only when any
  method of the operation, present or future, is acceptable.

## Adding a protocol

1. Which question does it answer, and is that question on the site? (A1, B1)
2. Do its required steps and methods differ from every existing protocol's? (A4)
3. New method, or genuinely a new operation? (A1, A2)
4. All inputs consumed, conditional ones noted? (B2, B3)
5. Noun-phrase titles and summaries, matching titles used elsewhere, declared
   only where they differ from the operation's defaults? (C1–C3, H1–H4)
6. Anything that should be part of a method, two steps that are one pass, or one
   operation split across steps? (C5, C7, C8)
7. New methods: honest `requires`, `use_when`, `avoid_when`, real links,
   placeholders. (D1, D3, D6, D7)
8. `result`, `submitter`, record section. (B4, B5, B6)
9. Validate, then re-read A4, C2, D1. (G1, G2)
