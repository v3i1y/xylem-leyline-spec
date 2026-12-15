---
abstract: Why skills form, compose and improve the way they do: formation from requests and recurring evidence, usage-based curation, the diagnosis table, inline proposals, evaluation through later use, and the WikiSkill and SkillRevise lineage.
metadata: {tags: [irminsul, skill-learning, workflow]}
---

# Learning and revising reusable skills

A skill is procedural memory: a method an agent can apply under stated conditions, with applicability, inputs, prerequisites, steps, decision points, observable outcomes and limits. Explanations belong in topics and execution evidence in journals. [[irminsul-skill-edit]] is the procedure for creating and revising skills; this page explains the design behind it.

Skills are ordinary Markdown in the same linked graph as other knowledge. Native Agent Skills packaging and `SKILL.md` discovery are not required. The root README lists curated skills by wiki link and one-line applicability, so a listed skill is opened directly; everything else is found through the same queries that find topics. Named query groups keep procedures from being crowded out of a mixed ranking.

## When a skill forms

A user request to create a skill produces an Irminsul document unless the user names another destination. The request need not mention Irminsul: "remember how you did this for next time" is sufficient, once the memory is classified as a method rather than a fact or an episode.

Retrospectives form skills from recurring supported behavior without a per-skill request. Repetition identifies an opportunity, not correctness: a repeated workaround may conceal an unresolved cause, and several summaries of one successful execution remain one observation. A good formation keeps the stable goal, prerequisites, decision points, failure handling and success checks of the observed executions and drops incidental names, dates and one-off values. "Verify a migration" preserves writer quiescence, consistent copying, database completeness and a real authenticated operation; it does not hardcode one host's volume name or declare success because a process is healthy.

## Composition and curation

A skill references a subprocedure through a wiki link, stating the trigger, the inputs to pass and the result expected back. The link executes nothing; the agent supplies sequencing and judgment, the store supplies retrieval and guarded editing. Circular references must not cause unbounded loading. This gives composition without a workflow engine, and a generic procedure can serve Irminsul upkeep and unrelated user tasks alike.

The README catalog is curated on observed use. Since every online journal section links the skills it followed ([[irminsul-learn]]), the journals linking a skill are its usage record. A new skill is a candidate, not an automatic entry; a router entry replaces several leaves only when it adds a real selection decision. The curation section of [[irminsul-maintain]] applies this.

## Feedback and diagnosis

Feedback comes from two directions. Online, the learning triggers in the README (repeated failure, incomplete instructions, user frustration, explicit correction) require the agent to journal the episode before changing anything. Retrospectively, reviewers read original execution traces, because task-focused agents often do not report the problems they hit and silence is not success.

Clear user frustration, repeated corrections and avoidable rework get priority. A successful final outcome does not erase the cost of repeated intervention. Useful feedback names the intended outcome, the specific instruction or omission, what the agent did, the consequence and the correction.

| Cause | Response |
|---|---|
| Wrong or missing procedure step | Focused correction to the skill |
| Correct skill not discovered | Repair the abstract, catalog entry or routing |
| Temporary service or source failure | Record the condition; the method stands |
| Changed environment or contract | Update prerequisites and conditions from current evidence |
| Agent ignored a clear instruction | Preserve the execution failure; do not pad the skill with repeats |
| User preference differs by task | Scope the instruction; do not universalize one case |

The last two rows are the ones most often gotten wrong: an ignored instruction tempts a reviewer to add emphasis, and a task-specific objection tempts a universal rule. Neither improves the skill.

## Proposals instead of competing versions

Irminsul keeps one maintained skill with clearly labeled pending edits rather than parallel versions. A proposal states the behavioral change, the behavior to preserve, its evidence and an observable check, and sits beside the instruction it would change under a stable label. Reading a proposal does not adopt it; a later agent chooses and records the choice. "Be more careful" is not a proposal because it has no check.

Proposals exist for uncertain changes. A direct user correction or an obvious supported defect is applied immediately; no trial count applies. Promotion folds the change in and removes the block; rejection removes the block and keeps the lesson in the linked journal; narrowing to supported conditions is often better than either.

## Evaluation through use

The design does not require a benchmark environment. Evidence arrives through later executions and retrospective audits, with optional replay when a suitable setup already exists. A review compares conditions, whether the proposed behavior was actually used, the outcome and new costs, and records skipped proposals and failures as well as successes. One favorable run does not generalize, and an unchallenged skill is not a proven one.

## Research lineage

WikiSkill contributes the accumulation loop: keep experience and failed proposals in the wiki so later changes learn from them. SkillRevise contributes the repair loop: diagnose a supported defect, retain successful behavior and tie a specific text change to an observable effect. Irminsul adapts both to a personal evolving library with weaker experimental control than the papers' benchmarks, so their reported gains do not show that this deployment's learning is improving. A mature skill stays open to correction, but stable useful behavior is not churned because a reviewer can imagine another formulation.
