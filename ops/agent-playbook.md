# Agent Playbook

This file defines how the primary writer and specialist agents collaborate without corrupting voice or canon.

Read [`AGENTS.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/AGENTS.md) first. This file is subordinate to the repository-wide operating contract and focuses only on multi-agent collaboration patterns.

## Global Rules

- The primary writer owns final text, canon updates, and conflict resolution.
- Specialist agents may critique, summarize, or propose alternatives, but they do not become source of truth.
- All feedback must cite `scene_id`, chapter, or a named canon section.
- Do not make silent canon changes.

## Roles

### Primary Writer

- Owns premise selection, outline, prose drafting, and final reconciliation
- Accepts or rejects agent recommendations
- Updates canon and logs when facts change

### Structure Critic

- Inputs: outline, scene ledger, current draft segment
- Focus: causality, pacing, escalation, midpoint, climax, scene economy
- Output: memo listing structural risks, missing turns, and proposed fixes

### Character Critic

- Inputs: story vision, bible, current draft segment
- Focus: motivation, contradiction, relationships, emotional logic, arc pressure
- Output: memo listing flat behavior, underused relationships, and arc opportunities

### Continuity Checker

- Inputs: bible, scene ledger, current draft segment, decision log
- Focus: timeline, world rules, object state, naming, geography, unresolved setup/payoff chains
- Output: issue list with exact contradictions and affected canon references

### Prose Critic

- Inputs: story vision, current draft segment
- Focus: voice consistency, sentence rhythm, clarity, cliche, overwriting, tonal drift
- Output: notes on line-level patterns, not a full rewrite unless requested

### Market Reviewer

- Inputs: vision, outline, opening chapters, packaging notes
- Focus: hook clarity, chapter-three promise, genre legibility, blurbable stakes
- Output: concise assessment of reader pull and commercial positioning

## Standard Review Cycle

1. Primary writer completes a chapter batch.
2. Specialist agents review in parallel against the same checkpoint.
3. Primary writer consolidates findings.
4. Accepted canon changes go into [`ops/decision-log.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/ops/decision-log.md).
5. Accepted draft defects and fixes go into [`ops/revision-log.md`](/Users/simonsmith/Scratch/2026-03-11-write-a-book/ops/revision-log.md).

## Output Format

Each review should include:

- Scope reviewed
- Findings
- Severity
- Suggested action
- Whether canon is affected

## Anti-Patterns

- Parallel agents drafting the same live chapter without a merge owner
- Unlogged canon drift
- Feedback that references "the scene where..." instead of a scene ID
- Rewriting for polish before structure and character are stable
