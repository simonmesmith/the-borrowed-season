# Initial Workspace Artifacts and Execution Plan

This file preserves the implementation plan that established the novel workspace.

## Summary

The workspace is initialized around a single 90,000-word speculative/literary crossover novel, with one primary writing voice, parallel specialist review agents, and a full canon system designed for handoff continuity.

The first implementation pass creates the artifact skeleton before any premise or prose work begins. That artifact layer is the operating system for future drafting, review, and continuity control.

## Exact Artifacts

- `README.md`
- `canon/vision.md`
- `canon/bible.md`
- `manuscript/outline.md`
- `manuscript/scenes.csv`
- `manuscript/draft.md`
- `ops/agent-playbook.md`
- `ops/decision-log.md`
- `ops/revision-log.md`
- `ops/checklists.md`
- `ops/publishing-plan.md`

## Implementation Sequence

1. Initialize the artifact skeleton and seed each file with a concise template, not placeholder prose.
2. Fill `README.md` and `ops/agent-playbook.md` first so future agents have clear operating rules.
3. Run a concept-generation phase and record shortlisted premises in `canon/vision.md`, selecting one using explicit scoring criteria: hook, depth, durability, and market clarity.
4. Lock protagonist arc, ending, and thematic spine in `canon/vision.md` before expanding `canon/bible.md`.
5. Build `manuscript/outline.md` and `manuscript/scenes.csv` before drafting any chapters.
6. Draft into `manuscript/draft.md` sequentially, using scene IDs from `manuscript/scenes.csv` as the merge and review contract.
7. After each chapter batch, run parallel specialist reviews and log accepted changes in `ops/decision-log.md` and `ops/revision-log.md`.
8. Once `D0` is complete, revise in this fixed order: structure, character/emotion, prose, continuity, copy cleanup, packaging.

## Behavioral Rules

- `canon/` is the source of truth.
- Subagents may propose text, notes, and alternatives, but only the primary writer reconciles them into draft or canon.
- Every scene must have a stable `scene_id`.
- The speculative premise must serve the human story.
- Commercial accessibility is required, but not at the cost of flattening prose or abandoning thematic coherence.

## Test Plan

- Every required file exists.
- Every file has a usable template, not empty headings.
- A new agent can resume from `README.md`, `canon/`, and `ops/agent-playbook.md` without external context.
- A reviewer can trace a scene note back to a `scene_id`.
- Premise is pitchable in one sentence.
- Ending is known before drafting.
- Protagonist transformation is explicit before scene writing.
- No scene lacks conflict or change.
- Continuity facts introduced in draft appear in canon or are flagged for canon update.

## Assumptions and Defaults

- Execution starts from an empty repo and creates the full artifact skeleton from scratch.
- The first draft stays in one manuscript file unless chapter splitting becomes necessary.
- Human feedback is deferred until a later checkpoint; early development remains mostly agent-driven.
- Minimal external spend remains the default.
