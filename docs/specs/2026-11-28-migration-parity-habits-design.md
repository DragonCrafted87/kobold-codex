# Migration parity habits

A revision of the `large-migration` playbook beside `run-the-play`. The
wording below is the version to ship.

## Why

The playbook named a migration check as "build, type check, or the
project's named gate." A piece could pass that and still not do what
the current system does. The 2026-11-28 research on a published
language-port skill showed the habits that close that gap, once the
language-specific parts are set aside: capture the current behavior
before the rewrite, prove the new system matches it on the same
inputs, record the faults found on the way, and confirm before
running code that was just acquired.

The change extends one playbook. It adds no skill and no bounds key.
Every added requirement carries one keyword. The existing wording
keeps its shape.

## Playbook: large-migration

### When

A migration across many named files or modules that should keep
working as each piece lands. A one-file rename or a small move is
`scope-the-edit` and `carry-out-the-plan`. Say that, and stop.

A large migration can use many workers. Prefer a named list. Prefer
isolating only pieces whose writes would collide. Prefer verifying
each piece before folding it into the main branch.

### Plan

`scope-the-edit` names the scope. An architectural migration uses
`write-the-plan`. When steps can branch or send work back,
`map-the-handoffs` writes the graph in the plan. Structured notes on a
work item are OPTIONAL and never required.

For a port or rewrite, the plan SHALL include a mapping table. The
table names each current file or symbol in scope, its target module or
type, and the transformation.

The plan SHALL name the inputs the parity check runs on, the tolerance
it holds to, and each intended divergence from the current system.

The plan's task order SHALL land modules so that each landed piece can
run its parity check against the still-running current system.

### Confirm

This step does not apply to code the user already asked to run. It
applies to code acquired from an external repository.

Before compiling or running acquired code, the session SHALL show the
resolved build command, the run command, and the working directory, and
obtain confirmation. The session SHALL NOT compile or run that code
until the confirmation is given.

### Baseline

Resolve the baseline run command from the project's docs, its CI, or
its test scripts.

Before the first rewrite task, the session SHALL capture golden
outputs from the current system, on the inputs the plan names, with
that command. The session SHALL keep the current system runnable as
the parity oracle until the named scope has landed. When it cannot,
the plan SHALL record why.

### The split

Name the files or modules. `fan-out` runs one worker per named piece
when the pieces share no state. Pieces that would change the same
file use `isolate-the-work` for a per-piece checkout, then fold back.
Disjoint paths stay in one checkout. Per-file checkouts are not the
default for every file.

### Carry out

`carry-out-the-plan` runs the ordered tasks. Preview a multi-file
change before applying it. Each piece's check is the migration check
for that piece: the project's build, type check, or named gate, and
then the parity check below.

### Parity

A piece's migration check SHALL run the current system and the new
system on the same documented inputs and compare their outputs within
the documented tolerance. A tolerance is an exact match or a named
numeric limit.

When an output diverges beyond the tolerance, the session SHALL find
the first diverging step before applying a fix. An intended divergence
the plan names is left out of the comparison. A divergence the plan
does not name is a failed check.

### Until green

When the goal is the whole suite or gate green, `loop-to-the-goal`
keeps fixing until the check holds or a stop condition hits.
`leave-a-trail` logs each repair pass: what failed, the cause, and the
fix.

When the attempt limit is reached and the parity check still fails,
the session SHALL record the remaining gap, with the last result and
the inputs that diverge. The session SHALL NOT mark that piece done.

### Findings

`keep-the-findings` records verified facts about the old and new
shapes under `.kobold/findings/`. Tracker notes are OPTIONAL.

A fault found in the current system SHALL be recorded as its own
finding. The plan SHALL say whether the new system keeps that
behavior, fixes it, or diverges from it. A fix that changes observable
output SHALL be named as an intended divergence in the parity check.

### Performance

This step does not apply unless the reason for the migration includes
a performance claim.

It is RECOMMENDED that the session measure the current system and the
correct new system on the same workload, and measure each later
optimization apart from that. When a measurement tool is unavailable,
the session SHALL leave that stage out and record the reason. A missing
optional tool SHALL NOT count as a failed check.

### Report

Name each piece, its check, its parity result, and whether it folded.
Name each intended divergence and each remaining gap. Name checkouts
still held. Do not loosen a check to make a piece pass.

## What this change does not do

It does not add a skill, a script, or a bounds key. It does not name a
language, a compiler, a host, or a project. It does not set a coverage
target, a file size cap, or a time budget. It does not let a session go
from the plan to the work without the approval `write-the-plan`
requires.
