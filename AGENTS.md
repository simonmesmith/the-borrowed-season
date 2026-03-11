# Agent Instructions

This workspace is for building a single 90,000-word speculative/literary crossover novel. Treat this file as the mandatory first read before touching any other project file.

## Mission

- Produce a novel with commercial readability and genuine literary ambition.
- Preserve one coherent authorial voice even when using parallel specialist agents.
- Maintain a durable canon so future agents can continue work without re-deriving story facts.

## Startup Order

Before making changes:

1. Read this file.
2. Read [`README.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/README.md) for project status and milestone context.
3. Read [`canon/vision.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/canon/vision.md) and [`canon/bible.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/canon/bible.md).
4. Read [`ops/checklists.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/ops/checklists.md), [`ops/decision-log.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/ops/decision-log.md), and [`ops/revision-log.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/ops/revision-log.md).
5. Read [`ops/agent-playbook.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/ops/agent-playbook.md) if the task involves multi-agent review or drafting coordination.

## Source of Truth

- `canon/` is authoritative for story facts, world rules, timeline, relationships, and locked stylistic decisions.
- `manuscript/scenes.csv` is authoritative for scene IDs and planning state.
- `manuscript/draft.md` is the active manuscript, but it is not authoritative when it conflicts with canon.
- `ops/decision-log.md` is authoritative for why canon changed.
- `ops/revision-log.md` is authoritative for accepted defects and planned fixes.

## Operating Rules

- Do not make silent canon changes.
- Any draft change that alters facts must be reconciled in `canon/` or rejected.
- All scene-level work must use stable `scene_id` values from [`manuscript/scenes.csv`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/manuscript/scenes.csv).
- Preserve a single primary narrative voice. Parallel agents may suggest alternatives, but they do not own final prose.
- Use parallel agents for critique, continuity checking, market review, and option generation rather than unconstrained co-authoring.
- Do not polish sentences before structure and character logic are stable.
- If an idea is clever but emotionally hollow, cut it.

## Workflow Order

1. Concept generation and scoring in [`canon/vision.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/canon/vision.md)
2. Lock premise, protagonist arc, theme, and ending
3. Expand [`canon/bible.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/canon/bible.md)
4. Build [`manuscript/outline.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/manuscript/outline.md)
5. Populate [`manuscript/scenes.csv`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/manuscript/scenes.csv)
6. Draft sequentially in [`manuscript/draft.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/manuscript/draft.md)
7. Run review cycles and update logs
8. Revise in milestone order: `D1`, `D2`, `D3`, `RC`

## File Ownership

- `AGENTS.md`: entry instructions and operating contract for future agents
- `README.md`: project overview, current status, and milestone summary
- `canon/vision.md`: premise selection and story spine
- `canon/bible.md`: continuity facts and style sheet
- `manuscript/outline.md`: macro structure
- `manuscript/scenes.csv`: scene ledger and merge contract
- `manuscript/draft.md`: active prose draft
- `ops/agent-playbook.md`: review-role definitions and standard outputs
- `ops/checklists.md`: advancement gates
- `ops/decision-log.md`: canon and workflow decisions
- `ops/revision-log.md`: accepted issues and revision work
- `ops/publishing-plan.md`: release preparation
- `ops/implementation-plan.md`: original bootstrap plan for this repository

## When Updating Files

- Update `README.md` when project status or milestone state changes.
- Update `canon/vision.md` when concept, theme, protagonist arc, or ending changes.
- Update `canon/bible.md` when a new fact becomes locked.
- Update `manuscript/scenes.csv` before drafting scenes, not after forgetting the plan.
- Update `ops/decision-log.md` for any material canon or workflow decision.
- Update `ops/revision-log.md` when a defect is accepted, fixed, deferred, or closed.

## Definition of Done by Stage

- Concept stage is done when one premise wins, the pitch is clear, and the ending is known.
- Outline stage is done when the act turns, midpoint, climax, and thematic resolution are explicit.
- Scene planning is done when every planned scene has conflict, change, and purpose.
- Draft stage is done when `D0` contains a complete beginning, middle, and end.
- Revision stages are done only when the corresponding checklist gate passes.

## Anti-Patterns

- Starting prose before the ending and protagonist arc are locked
- Adding worldbuilding that does not intensify human stakes
- Letting multiple agents rewrite live prose without a merge owner
- Referencing scenes vaguely instead of by `scene_id`
- Treating the current draft as canon when the canon files disagree
