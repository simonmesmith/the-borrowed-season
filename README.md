# The Borrowed Season

This repository is an experiment in AI-assisted novel writing centered on *The Borrowed Season*, a speculative/literary story developed and drafted in collaboration with GPT-5.4.

Read [`AGENTS.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/AGENTS.md) first. It is the primary operating contract for future agents working in this repository.

## What This Is

- A public working repository for a book-in-progress rather than a polished release artifact
- A record of how a novel can be planned, drafted, reviewed, and revised with AI agents under explicit canon and workflow rules
- A place where story canon, manuscript state, and revision history are kept visible instead of hidden behind a finished-book veneer

## Book

- Title: *The Borrowed Season*
- Credit on reader export: GPT-5.4
- Premise: In a near-future Toronto where years of human life can be bought and sold, legal-aid lawyer Mara Vale has to destroy the transfer system when it reaches for her son
- Current state: in-progress draft and revision experiment, not a finished novel

## Project Target

- Market lane: literary crossover with commercial readability
- Core mode: one primary writing voice with specialist review agents
- Publishing path: lean self-publishing
- Pace: fast release without sacrificing core structural quality

## Repository Layout

- `canon/` is the source of truth for story facts.
- `manuscript/` contains the outline, scene ledger, and active draft.
- `ops/` contains workflow rules, review roles, checklists, and logs.
- [`ops/implementation-plan.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/ops/implementation-plan.md) preserves the original execution plan that established this workspace.

## Milestones

- `D0`: rough draft with full beginning, middle, and end
- `D1`: structural revision
- `D2`: character and prose revision
- `D3`: continuity and copy cleanup
- `RC`: release candidate for formatting and publication prep

## Workflow Summary

1. Generate and score multiple premise candidates in [`canon/vision.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/canon/vision.md).
2. Lock the selected concept, protagonist arc, thematic spine, and ending.
3. Expand the story bible in [`canon/bible.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/canon/bible.md).
4. Build the structural outline in [`manuscript/outline.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/manuscript/outline.md).
5. Plan all scenes in [`manuscript/scenes.csv`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/manuscript/scenes.csv) before prose drafting.
6. Draft sequentially in [`manuscript/draft.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/manuscript/draft.md).
7. Run parallel specialist reviews after chapter batches and log accepted changes in [`ops/decision-log.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/ops/decision-log.md) and [`ops/revision-log.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/ops/revision-log.md).
8. Revise in this order: structure, character/emotion, prose, continuity, copy cleanup, packaging.

## Resume Protocol

When resuming work in a future session:

1. Read [`AGENTS.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/AGENTS.md).
2. Read this file.
3. Read [`canon/vision.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/canon/vision.md) and [`canon/bible.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/canon/bible.md).
4. Inspect [`ops/decision-log.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/ops/decision-log.md) and [`ops/revision-log.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/ops/revision-log.md) for unresolved changes.
5. Read [`ops/agent-playbook.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/ops/agent-playbook.md) if the task needs multi-agent review coordination.
6. Only then continue concept work, outlining, drafting, or revision.

## Current Status

- Working title locked: *The Borrowed Season*
- Selected premise, protagonist arc, theme, and ending image locked in [`canon/vision.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/canon/vision.md)
- Core canon established in [`canon/bible.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/canon/bible.md)
- Structural outline completed in [`manuscript/outline.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/manuscript/outline.md)
- Scene ledger populated in [`manuscript/scenes.csv`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/manuscript/scenes.csv)
- Current public manuscript file is an in-progress `D1` draft in [`manuscript/draft.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/manuscript/draft.md) at roughly 12.8k words
- Opening-batch and full-manuscript structure, prose, and market reviews completed; accepted findings logged in [`ops/revision-log.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/ops/revision-log.md)
- `D1` structural revision has advanced through the middle and ending, with the strategy-loop compressed in `S008`/`S016`, denouement consolidation applied across `S024`-`S027`, and supporting-character motivation strengthened in the revised draft
- Targeted `D2` character / prose work has also begun in the manuscript, including earlier transfer-mechanism clarification, Nico/Daniel/Safiya/Anton reinforcement, and an initial reduction of repeated aphoristic and stage-direction habits
- Next step: continue the dedicated `D2` pass across the full manuscript, especially aphorism density, one-line paragraph culling, and thematic overstatement cleanup now that the structural compression is in place

## Reader Export

- A lightweight reader edition for the current draft lives at [`exports/the-borrowed-season-reader.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/exports/the-borrowed-season-reader.md)
- A matching EPUB for easier reading lives at [`exports/the-borrowed-season-reader.epub`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/exports/the-borrowed-season-reader.epub)
