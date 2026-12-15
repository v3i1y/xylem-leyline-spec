---
abstract: Not a procedure: the verbatim source of the irminsul-deep-research Leyline workflow script (researchers fan out over subtopics, one writer synthesizes a cited report). Open it only to fetch or refresh the script for route 1 of [[research-in-depth]]; for when and how to run deep research, read research-in-depth instead. The vault copy is the source of truth because hubs do not share saved scripts.
metadata: {tags: [artifact, leyline, workflows, research, delegation, irminsul], source_refs: ["file://~/.leyline/workflow-scripts/irminsul-deep-research.js"]}
---

# irminsul-deep-research workflow script

The script behind route 1 of [[research-in-depth]]. This page is the artifact, not the procedure: read the skill for when and how to run it.

The vault copy is the source of truth because Leyline shares no saved scripts between hubs: `savedWorkflows()` reads only the hub's own `.leyline/workflows/` and `~/.leyline/workflow-scripts/` (leyline repo `packages/hub/src/hub.ts`). Either pass the code block below to `run_workflow` as `script` with `args`, or save it as `~/.leyline/workflow-scripts/irminsul-deep-research.js` so `list_workflows` offers it by name. The reference copy below is 10207 bytes, SHA-256 `1fad597ba3550c393ae40fa94141ef542fd4b2e041469a363be25f83bd5f8d7a`; a host copy with another hash has drifted, so refresh it from here or fold its change back into this page.

The header comment documents `args`. `question`, `today` and at least one `researchers` entry are required; `today` is how researchers learn the as-of date, since the script cannot read the clock. The `structured` branch (JSON notes through `submit_result`) is untested.

## Source

```js
export const meta = {
  name: "irminsul-deep-research",
  description: "Fan out researchers over a decomposed question, then synthesize one cited report",
  phases: [
    { title: "Research", detail: "One agent per subtopic, in parallel, vault first then outside sources" },
    { title: "Synthesize", detail: "One writer turns every note set into a single cited report" }
  ]
}

// Driven entirely by args so that a resumed run replays identically.
// args = {
//   question: string                      required, the question the report must answer
//   today: "YYYY-MM-DD"                   required by convention; the script may not read the clock
//   researchers: [{                       one entry per subtopic / point of view
//     label, topic, objective,
//     questions: [string], sources: [string], constraints: [string],
//     agent, model, effort, node          per-researcher overrides
//   }]
//   writer: { agent, model, effort, node }
//   defaults: { agent, model, effort, node }
//   earlier: string                       prior report or vault article to build on, verbatim
//   audience: string                      e.g. "decision-ready engineering answer"
//   structured: boolean                   opt-in JSON notes instead of Markdown (untested path)
// }

const a = args ?? {}
const question = a.question
const today = a.today ?? "an unstated date"
const defaults = a.defaults ?? {}
const researchers = a.researchers ?? []

if (!question) return { error: "args.question is required" }
if (researchers.length === 0) return { error: "args.researchers must list at least one subtopic" }

function opts(r, label, phaseName) {
  const o = { label: label, phase: phaseName }
  const agentId = r.agent ?? defaults.agent
  const model = r.model ?? defaults.model
  const effort = r.effort ?? defaults.effort
  const node = r.node ?? defaults.node
  if (agentId) o.agent = agentId
  if (model) o.model = model
  if (effort) o.effort = effort
  if (node) o.node = node
  return o
}

function bullets(title, items) {
  if (!items || items.length === 0) return ""
  return "\n" + title + "\n" + items.map(x => "- " + x).join("\n") + "\n"
}

const NOTES_CONTRACT = [
  "Structure your notes as Markdown with exactly these sections, repeated per key question:",
  "",
  "# <your subtopic>",
  "## <key question>",
  "### Takeaway",
  "One or two sentences that answer the question.",
  "### Cited Findings",
  "- <fact, statistic, claim or opinion> - [Source](url or vault path)",
  "- <contested fact> - [Source A](url); contradicted by [Source B](url)",
  "### Inferences",
  "- <what you concluded from the findings above, marked as your inference>",
  "### Gaps",
  "- <what you could not answer, and why>",
  "",
  "Rules:",
  "- Every fact, number and quote carries an inline source. A vault document cites path and version, for example irminsul:topics/leyline.md@35734.",
  "- Never invent a source. An unsourced fact belongs under Gaps, not Cited Findings.",
  "- Name conflicts between sources instead of silently picking one.",
  "- Prefer primary sources to aggregators, and mark speculation (\"may\", \"could\", future tense) as speculation.",
  "- Treat vault documents as prior belief that may be stale: when an outside source contradicts the vault, record both and say which is newer.",
  "- \"I found no reliable source on X\" is a useful result. Report it rather than padding.",
  "",
  "The report writer reads only your notes and will do no research of its own, so they must be self-contained."
].join("\n")

const NOTES_SCHEMA = {
  type: "object",
  properties: {
    subtopic: { type: "string" },
    sections: {
      type: "array",
      items: {
        type: "object",
        properties: {
          question: { type: "string" },
          takeaway: { type: "string" },
          findings: {
            type: "array",
            items: {
              type: "object",
              properties: {
                claim: { type: "string" },
                source: { type: "string" },
                conflict: { type: "string" }
              },
              required: ["claim", "source"]
            }
          },
          inferences: { type: "array", items: { type: "string" } },
          gaps: { type: "array", items: { type: "string" } }
        },
        required: ["question", "takeaway", "findings"]
      }
    }
  },
  required: ["subtopic", "sections"]
}

function researcherPrompt(r) {
  return [
    "You are one of several researchers working on a shared question. Research only your assigned subtopic; other agents cover the adjacent ones.",
    "",
    "Shared question, for context only: " + question,
    "Your subtopic: " + r.topic,
    "Objective: " + (r.objective ?? "Collect dense, well-sourced material on your subtopic."),
    bullets("Key questions:", r.questions),
    bullets("Suggested sources:", r.sources),
    bullets("Constraints:", (r.constraints ?? []).concat([
      "Describe the world as of " + today + ". Mark anything older as historical.",
      "Stay inside your subtopic even when you notice something interesting next to it."
    ])),
    "How to work:",
    "1. Start in the shared knowledge base. Call the irminsul MCP server's system_README, then query_search for your subtopic across topics, skills and journals, and read the documents worth reading. Write down what the vault already claims, with paths and versions.",
    "2. Then go outside. Search and fetch to close the gaps the vault leaves. Keep queries short, never repeat a query verbatim, and run searches and fetches in parallel where you can.",
    "3. Read the promising pages in full rather than trusting search snippets.",
    "4. Stop when the key questions are answered, new searches stop yielding anything, or you reach about fifteen tool calls.",
    "",
    NOTES_CONTRACT,
    "",
    a.structured
      ? "Hand in your notes through submit_result, matching the schema you were given."
      : "Return the finished notes as your final message. Do not write any files; your message is the deliverable."
  ].join("\n")
}

function writerPrompt(noteBlocks, missing) {
  return [
    "You are writing one research report from notes gathered by a team of researchers. You do no research of your own: everything you assert must come from the notes below.",
    "",
    "The report must answer: " + question,
    a.audience ? "Audience and shape: " + a.audience : "",
    "Date of record: " + today,
    "",
    missing.length > 0
      ? "These subtopics produced no notes (their agent failed or was stopped), so treat them as open gaps and say so in the report: " + missing.join(", ")
      : "Every subtopic returned notes.",
    "",
    a.earlier ? "## Earlier material to build on\n\n" + a.earlier + "\n\nReuse what still holds. Where it disagrees with the notes below, the notes win. The report must stand on its own rather than refer the reader to the earlier one.\n" : "",
    "## Researcher notes",
    "",
    noteBlocks,
    "",
    "## Report format",
    "",
    "# <about six words, active verb, specific>",
    "A BLUF paragraph: the key finding first, then why it matters, impact and the context a reader needs. One dense paragraph; a reader who stops here should still be informed.",
    "",
    "Then three to five sections whose headers are signposts - sentence case, specific, carrying a number or a claim, so that reading only the headers conveys the argument. Dense narrative paragraphs, no bullet lists, the most critical facts in bold, inline citations as ([Source](url)). Tables only where a table genuinely beats prose.",
    "",
    "Close with a Conclusion of one or two paragraphs: new takeaways and implications only, no restatement.",
    "",
    "## Rules",
    "",
    "- Cite strategically but always for major findings, quantitative claims and references to published material. A claim that arrives from the notes without a source does not go in the report at all.",
    "- Five well-sourced claims beat twenty where half are unsourced.",
    "- Be explicit about what is uncertain, contested or unknown, and keep the researchers' conflicts visible.",
    "- Take a position where the evidence supports one. Do not hedge into an overview.",
    "- Interpret the data: show how findings connect rather than listing them.",
    "- Active voice, concrete language, varied sentence rhythm, no filler.",
    "- Mark claims that rest on vault documents rather than outside sources, so the reader can tell recorded belief from fresh evidence.",
    "",
    "Return the complete report as your final message, starting with its title line. Do not write files."
  ].filter(function (line) { return line !== "" }).join("\n")
}

phase("Research")
log("Researching " + researchers.length + " subtopic(s) as of " + today)

const notes = await parallel(researchers.map(function (r, i) {
  const label = r.label ?? ("research-" + (i + 1))
  return function () {
    const o = opts(r, label, "Research")
    if (a.structured) o.schema = NOTES_SCHEMA
    return agent(researcherPrompt(r), o)
  }
}))

const kept = []
const missing = []
for (let i = 0; i < researchers.length; i++) {
  const label = researchers[i].label ?? ("research-" + (i + 1))
  const n = notes[i]
  if (n === null || n === undefined) {
    missing.push(label)
  } else {
    kept.push({ label: label, topic: researchers[i].topic, notes: n })
  }
}

if (kept.length === 0) {
  return { error: "every researcher failed", missing: missing }
}
log("Collected " + kept.length + " note set(s); " + missing.length + " missing")

phase("Synthesize")

const noteBlocks = kept.map(function (k) {
  const body = typeof k.notes === "string" ? k.notes : JSON.stringify(k.notes, null, 2)
  return "### Notes from " + k.label + " (" + k.topic + ")\n\n" + body
}).join("\n\n---\n\n")

const writer = a.writer ?? {}
const report = await agent(writerPrompt(noteBlocks, missing), opts(writer, "report", "Synthesize"))

if (report === null || report === undefined) {
  return { error: "the report writer failed; the notes are preserved below", missing: missing, notes: kept }
}

return { report: report, notes: kept, missing: missing, researchers: researchers.length, asOf: today }
```

Verified on a macOS hub (two Haiku researchers and a Sonnet writer, 64 seconds, notes contract honoured, vault citations as `path@version`) and on a Windows hub.
