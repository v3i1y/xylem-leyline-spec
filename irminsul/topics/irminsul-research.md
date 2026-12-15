---
abstract: Why topic research is bounded the way it is: question-first research, traversal versus evidence depth, breadth-first exploration, source selection, the finished-article standard and how a pass is reviewed.
metadata: {tags: [irminsul, research, workflow], source_refs: ["https://github.com/langchain-ai/open_deep_research", "https://github.com/dzhng/deep-research", "https://github.com/199-biotechnologies/claude-deep-research-skill", "https://github.com/daymade/claude-code-skills", "https://github.com/affaan-m/ECC/tree/main"]}
---

# Researching and maintaining Irminsul topics

Topic research turns source material and experience into durable understanding. Its output is a self-contained article, not a bibliography, a source inventory or a chronological paraphrase. [[irminsul-topic-research]] is the procedure; this page explains the standard it aims at and why its bounds are set the way they are.

## Research begins with a question

Research starts from an active task, a surprising result, a journal, skill feedback, a user question or a queued job. The first move is to find the existing subject page, because new evidence about the same subject belongs there even when it arrives from a different repository, chat or host. A page changes in three useful ways: it gains missing supported detail, it revises an explanation that conflicts with new evidence, or it confirms a dated claim under a new condition. A failed source read does none of these; it leaves a question open, and an open question is a job, not a flag on the topic ([[irminsul-memory]]).

A topic's scope is its subject's explanatory boundary. Xylem needs its architecture, contracts, ranking and operation. A general question about vector-space compatibility discovered along the way belongs in a general retrieval topic (for example `hybrid-retrieval`), but moving it there must not remove the compatibility explanation the Xylem article owes its own reader.

## Two kinds of depth

Traversal depth counts topic edges followed from the starting subject. Evidence depth is how thoroughly one subject is studied. They are independent: a depth-zero pass can inspect an entire application's contracts and produce a complete reference article, while a depth-two pass can skim.

The chosen traversal depth is a boundary, not a quota. When the selected questions are answered within it, the pass is complete. Neighbors beyond the boundary are out of scope; they do not become stubs, check flags or queued jobs. A page cap works the same way: it limits which subjects enter scope, not which ones must eventually be researched. Only an explicitly selected question that remains unanswered becomes a job. A recorded user correction fixed this rule.

An online correction during a task normally has traversal depth zero and one focused edit. A dedicated or retrospective pass defaults to depth one and eight pages, and an explicit vault-wide request can exceed that.

## Breadth-first exploration

A pass keeps an in-session frontier of subjects, their depth, the questions driving them and evidence pointers, and works the smallest depth first with a visited set so cycles end. One writer owns each topic; parallel branches finish a depth before the next is dispatched. The frontier is a working list, not a persistent backlog.

Researching service replication, for example, may expose SMB ownership, event coalescing and restore acceptance. The replication page explains how each affects its behavior and stops there. If the evidence leaves actual ownership behavior unresolved, that specific check is queued; three general articles are not.

## Choosing sources

| Question | Strong source | Common mistake |
|---|---|---|
| What was intended? | Current requirements, accepted decisions, user requests | Treating a roadmap as implemented behavior |
| What is implemented? | Schemas, handlers, state transitions, configuration | Summarizing a README or package description |
| What happened? | Original tool results and appropriately scoped logs | Treating an attempted command or a final narrative as proof |
| What is true now? | A current relevant observation | Reusing an old successful rollout as current health |
| Why does it work this way? | Decision history plus mechanism and constraints | Inventing rationale from code shape |

Repository research follows a data flow through ingress, rules, persistence and outputs; a type definition alone does not explain validation or failure. Tests show intended invariants, which is different from a passing run. Several summaries of one rollout remain one evidence chain. When source versions disagree, the article names the version or condition rather than merging an early implementation and a later proposal into a system that never existed. Uncommitted source supports a working-tree observation, not a claim about a release. [[irminsul-evidence]] covers what each kind of source can establish.

## What a finished article teaches

For a software system, a reader should be able to explain its purpose and scope, stack and component responsibilities, data flow, stored entities and invariants, supported operations and configuration with their failure behavior, the key decisions and rejected alternatives, deployment and recovery, and known limits. A compact utility may need one command and a small state model; a historical subject needs a timeline and causes; a conceptual one needs definitions, mechanism, examples and tradeoffs. The list is a coverage test, not a template, and empty headings add nothing.

A long page can still fail the test. Length, headings and valid links do not establish quality; a source digest, transcript copy or sequence of paraphrases is not knowledge. New material is integrated into the right section rather than appended after an obsolete Limits section, and a later pass preserves a mature article's structure instead of resetting it to an overview.

## Review

The reviewer reads as a learner: can the page answer the subject's main practical questions without sending them back to the source files? Are the examples consistent with the actual contract? Does it say why the important choices matter? Central or consequential claims, especially API details, concurrency, storage ownership, unsupported features and deployment state, are checked against original material. A worker's success report or a larger byte count is not acceptance. For a focused correction, only the changed claim needs verification; the rest of the article is preserved, not re-researched.
