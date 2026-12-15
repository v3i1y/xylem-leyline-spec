---
abstract: Source provenance, event and access times, host identity (ask the host; a matching path layout is not an identity check, and a subagent cannot verify its caller's host), evidence ancestry, conflicts, corrections and coverage gaps.
metadata: {tags: [irminsul, conventions, evidence, host-identity]}
---

# Irminsul evidence

Memory is useful when another agent can inspect the evidence behind it. A confident summary alone does not establish a claim.

## References

A reference exists to reopen the evidence: a message permalink, document URL, file URI, repository commit or session link. Keep it in `metadata.source_refs` or cite it beside the claim it supports. [[irminsul-memory]] states the metadata rules, including one repo-and-commit reference per revision. A reference supports a claim; it does not assign the whole topic a source host, repository or permanent review scope, and a linked journal can carry an episode's references without every topic repeating them.

When reproducing a finding needs an exact query or time window, say so briefly beside the finding. Credentials stay in their access mechanisms and never appear in journals or source-access instructions. A source-routing skill (for example `find-sources`) routes to the readers; a reader explains access and coverage, not that an event occurred.

## Time, host and actors

| Time | Meaning |
|---|---|
| Event time | When an action or observation occurred |
| Source time | When the source recorded or published it |
| Access time | When the agent inspected the source |

Include the timezone or offset when known. An old observation read today is still old. Attribute statements: a user's intention, an agent's attempted command and a verified outcome are three different pieces of evidence.

Host-scoped evidence needs the host established the same way. **Identify the host by asking the host (`hostname`, `scutil --get ComputerName`) before any finding is attributed to one.** A matching filesystem layout is not an identity check: a user's machines often share layouts by design, so recognizing "the documented Mac setup" says which setup it is, not which host you are on. Read the disconfirming signals already in reach, such as a peer or cluster listing that names the host you assumed you were (if it is a peer, you are not it), or a vault record that contradicts what this machine plainly has. A session's own host is also exactly the fact a subagent cannot verify for you: handing "host X" down in a prompt makes the assumption look verified when the subagent returns, so measure it before delegating. In one recorded incident a session inferred its host from a path layout and wrote the same wrong host into the vault twice through two learning subagents, while the file-level findings were correct. Keep current host paths and per-host target policy in a dedicated host-bindings topic.

## What a source supports

Evidence has a claim-sized scope.

| Evidence | Supports | Does not by itself support |
|---|---|---|
| User request or accepted design | Intended outcome and constraints | Completed implementation |
| Source implementation | Behavior at that revision or working state | Successful deployment or compatibility everywhere |
| Passing test output | The tested assertion under those conditions | Untested paths or the complete user workflow |
| HTTP health or ready process | Reachability or a declared readiness check | Correct data, authentication, playback, restore or business outcome |
| Original action result | What was observed at that time | Continued correctness today |
| Summary or memory recap | A useful route and derived interpretation | Independent corroboration of the original event |

Match the evidence to the question. A stable implementation explanation is useful without running the service; a current outage question needs a fresh observation.

## Distillation without losing boundaries

An article explains the conclusion directly rather than making the reader inspect five files to learn what the author understood. Attribution qualifies the claim without overwhelming the page: "the recorded July cutover passed authenticated Git and LFS checks" is useful and bounded, while repeating that no commands were run in a later documentation pass adds little. A proposed design stays labeled as a proposal however detailed its explanation.

A negative conclusion that depends on incomplete coverage states exactly what remains unknown. Missing logs, an unread page or an inaccessible source cannot prove absence. A small sample can establish an example or counterexample, not a frequency.

## Consolidation and uncertainty

Direct observations, reported statements and derived interpretations are kept distinguishable, with the reasoning that connects evidence to conclusion and what would change it. A journal, topic and skill may all descend from one event; repeated summaries do not corroborate it. When sources conflict, the disagreement and its conditions are preserved, since different environments or dates often explain apparently inconsistent results, and an unresolved conflict is stated rather than tidied away.

A period summary can omit events. In one recorded research pass, a daily index note linked only two of the five session notes written that day; the bounded event inventory, not the summary, establishes coverage.

## Corrections and history

A topic correction keeps the reason, supporting sources and conditions visible. A journal correction preserves the original event context and says which earlier statement was wrong or incomplete. Skill feedback retains the observed version and the exact instruction text, because later edits can hide what an agent actually saw ([[irminsul-skill-edit]]). Scheduled snapshots of the vault database retain capture-time state only, so they cannot recover every intermediate instruction.
