---
abstract: Create a skill from a user's reuse request or retrospective evidence, or revise one after a failure or correction: decide the unit, diagnose the cause, write in the standard shape, persist with version guards, and handle uncertain changes as labeled proposals.
metadata: {tags: [workflow, procedural-memory, skill-learning, irminsul]}
---

# Create or revise a skill

Use when the user asks to preserve a reusable method ("remember how to do this next time"), when execution exposed a wrong, missing or unclear instruction, or when a retrospective finds a recurring supported pattern.
A skill is ordinary Markdown under `skills/`; no package format or `SKILL.md` is needed. A user request to create a skill means an Irminsul skill unless the user names another destination.

## Decide the unit

1. Classify the memory: a fact belongs in a topic, an event in a journal, a repeatable method in a skill.
2. Search existing skills and topics with [[irminsul-query]]. Revise or compose an existing skill before creating a new one. One coherent capability per skill.
3. For a revision, read the current skill and keep its version. Inspect the original execution (the session transcript, trace or journal, located through whatever source-selection skill your vault has): what was attempted, what happened, what the user corrected.
4. Name the cause: missing or wrong step, skill not discovered, skill not followed, or external failure. Edit the skill for the first; repair the abstract or README entry for the second. Do not add text to an instruction that was simply ignored.

## Write

Shape every skill the same way:

- **Title and first lines:** when to use it and when not to.
- **Inputs:** what the caller must supply.
- **Steps:** numbered, imperative, each with a visible result. Keep decision points and outcome checks; drop incidental paths, dates and example values.
- **Done when:** the observable completion.
- **Links:** supporting topics for rationale, journals for evidence, subskills with the inputs to pass them.

Target under 3 KB for a skill used during tasks and under 5 KB for a maintenance skill. Say which branches were observed to work and which remain untested. Scope a user preference to the task it came from.
Write an abstract that lets an unfamiliar agent decide whether to open the skill. Tag by subject in `metadata.tags`.

## Persist

1. New skill: unique lowercase slug, `document.write` with `if_version: null`, abstract and metadata.
2. Revision: `document.edit` or `multi_edit` with the observed version and exact current text.
3. Read it back and check links with `view: links`. Walk through one representative invocation in text. Replay for real only when a suitable setup already exists and the action fits the task's authorization.

## Uncertain changes

A clear user correction takes effect immediately. A change whose effect is uncertain can stay as a labeled proposal beside the instruction it would change:

```markdown
> **Proposal <label> — pending**
> Change: … Preserve: … Evidence: [[journal-…]] Check: …
```

A later agent that uses or skips the proposal records that in its journal. Accept by folding the change in and removing the block; reject by removing the block and keeping the evidence in the journal. No fixed trial count applies.

## Done when

Return the saved path and version, what changed and why, the evidence, and what remains untested. A new skill is not automatically curated into README; [[irminsul-maintain]] selects catalog entries.

Rationale: [[irminsul-skill-learning]]. Conventions: [[irminsul-memory]]. Edit mechanics: Xylem's document API reference.
