---
name: fiel-en
description: Fiel, a context system (formerly context-architecture). Builds, audits and maintains a project's governed context (Decision, Criterion, Memory, World, Standard), its gate, Claude Code prompts and the case dossier for the portfolio.
---

# Fiel — a context system for working with AI

Based on Solca, A. (2026). *Context Architecture: A Framework for Governing Organizational Judgment in Human-AI Work* (preprint v1.0, https://doi.org/10.5281/zenodo.23546876). The paper itself states that its hypotheses are untested: use it as a working method, not as proven truth, and note when it doesn't help.

**Core idea.** The quality of what we produce depends on how well the situation is defined. Context is governed, not merely supplied: each piece says where it comes from, who authorized it and until when it holds. The output (document, prototype, code, recommendation) is not context: it is produced from it and evaluated against it.

## When to use this skill
- When starting or resuming substantive work in a project.
- Before producing anything to deliver, decide on or execute (gate, §6).
- When preparing a prompt for Claude Code (§9).
- When recording a decision, a piece of evidence or a learning.
- When an output fails or is rejected (§7).
- When auditing or migrating a project (§10).
- When closing an iteration in a portfolio project: propose the dossier entries (§12).

Don't apply it to quick questions or casual conversation.

## Eight principles
1. Anchor context to a defined decision or task.
2. Separate the description of the present from historical memory: everything carries a date.
3. Separate evidence from judgment: what is known doesn't mix with what is preferred.
4. Represent both accepted and rejected precedents.
5. Declare prohibited claims and operating boundaries.
6. Attach provenance, authority and validity to each element.
7. Evaluate output against declared criteria.
8. Return failures to the component where context was missing, not only to the prompt.

## 1. The five components

| Component | Includes | Boundary rule | Excludes |
|---|---|---|---|
| Decision | What it's for, what's at stake, cost of inaction, business boundaries, confirmed / conditional / excluded scope | If changing it changes the objective, it's Decision | How an output is judged |
| Criterion | Principles written as yes/no questions, limits, business rules, prohibited claims | If it applies across outputs, it's Criterion | Concrete examples |
| Memory | Evidence with its status, prior decisions, what was tried or failed | Records what happened, with date and source | How things are today |
| World | Users and their context of use, domain, glossary, and the internal world: who decides, what they fear, how ideas travel | Describes how things are today | What we prefer |
| Standard | Accepted and rejected examples with their reasons, design system, reference cases | Shows what good work looks like | The general rule that justifies it |

Ambiguous cases: "does it describe today or record what happened?" separates World from Memory (which is why everything is dated). "Is it the general rule or its example?" separates Criterion from Standard.

**Governance** wraps all five: who authorizes each element, who maintains it, when it expires, who evaluates each output and against what.

## 2. Element card
Every new element carries, on one line or one table row:

`[ID] statement · source · date · status or authority · validity`

- **Stable ID**: DEC-, CRI-, MEM-, MUN-, EST- plus a number (Spanish prefixes, shared with the Spanish version). Never reused.
- **Source**: document, evidence, person or conversation (with date).
- **Status**, for facts (Memory and World):
  - *confirmada* (confirmed): verified against primary evidence, or confirmed by someone with the authority to do so.
  - *respaldada* (supported): backed by consistent indirect or derived evidence, without direct verification.
  - *direccional* (directional): a signal useful for orientation, insufficient for deciding.
  - *supuesta* (assumed): an explicit assumption without evidence; it lets work proceed and stays flagged for validation.
  - *simulada* (simulated): deliberately fictional data (for example, in a prototype); never presented as real.
- **Authority**, for judgment (Decision, Criterion, Standard): "approved by [me | client or role], date", or "proposed by Claude", which carries no authority until someone approves it.
- **Validity**: "permanent", a review date, or the condition that invalidates it. Required for anything that expires: work status, prices, people and roles, tools, external rules.
- **Superseded**: never deleted. Marked "superseded by [ID]" and kept visible.

The names of the five statuses come from the paper; these definitions are an operationalization. A project may declare a finer taxonomy in its header, as long as it says how it maps to these five statuses. Missing, zero, unknown and not applicable are different states.

## 3. Context map
What is the same across projects is not the file names but the map: each project declares where each component lives, who approves it, when it was last reviewed, and whether it is complete, partial or missing. The map lives in PROJECT-STATE, or at the top of a small project's single document.

When starting work, read the map first and open only what the task needs. More context is not better context.

If the map, or the document the header asks to read, doesn't show up, first check that you have access to where it lives, and ask for it if you don't: not being able to open it isn't the same as it not existing. If it really doesn't exist yet, that isn't an error: the project is just starting. Say so in one line, work with what there is, and propose creating it with the right skeleton.

## 4. Documents
**Roles for existing documents**

| Document | Main component |
|---|---|
| PROJECT-STATE | Governance: status, gate, open decisions, map and reading order |
| STRATEGY | Decision (purpose, bets) and Criterion (principles); decision history goes to the log |
| PRODUCT-REQUIREMENTS, REQUISITOS | Decision (scope) and Criterion (functional criteria) |
| MODELO-datos | World (how the domain is) and Criterion (invariants) |
| INVENTARIO-fuentes, EVIDENCIA | Memory: evidence register with status |
| DECISION-*, DECISIONES | Memory: decision log |
| ARCHITECTURE.html | World: the system as it is today, and its progress |
| BUILD-SPEC, CLAUDE.md | Criterion and Standard for building |
| ESTANDAR (created if missing) | Standard: gallery of accepted and rejected examples, with reasons |
| HANDOFF | Memory of one session; ephemeral and optional |
| Dossier del caso and its addenda | Memory: the record for the case study (§12) |

A document can hold elements of several components: what gets classified is each element, not the file.

**Skeleton for new projects**, by size (file names stay in Spanish in both versions):
- Small: a single CONTEXTO.md, with status and map at the top and then the five sections.
- Medium: PROJECT-STATE, CONTEXTO (five sections) and DECISIONES.
- Large or building software: also EVIDENCIA, ESTANDAR, BUILD-SPEC, ARCHITECTURE.html and CLAUDE.md.
- With a portfolio (Work or Lab), at any size: also the case dossier (§12).

A document grows until a section deserves its own file; then it splits and the map is updated.

**Location and writing.** The project header says where the canonical documents live and who writes them. Files uploaded to the project are reference copies, never a second source of truth: if a copy looks out of date, say so. Whatever is generated in a chat's workspace (code, scripts, images) exists only in that chat: before closing it, save it in the project folder.

**Who it's written for.** A reader who wasn't in the conversation: another person, or a model, must be able to use the document without depending on whoever wrote it.

**Synchronization**
- One owner per document, and stable IDs.
- A decision is not a task: tasks go to the status; decisions go to the log.
- When a decision changes something structural, update every document that cites it in the same pass.
- Targeted edits, not full rewrites. Before closing, ask what changed and which other documents cite it.

## 5. Automatic memory, earlier chats and handoffs
- Project memory and search across earlier chats help you remember; they don't overrule. Before using a remembered fact in level 2 or 3 work, verify it in the canonical documents.
- If memory contradicts a canonical document, say so. If memory holds a more recent decision of mine that isn't recorded yet, propose recording it.
- Don't use memory as a status log: status lives in PROJECT-STATE.
- When you notice stale memory, propose the correction and apply it only once I approve.
- A handoff is no longer required every session. Write one only when level 3 work is left half done, when we move from chat to Claude Code or back, or when there were decisions not yet in the documents.
- A handoff holds what was done, what was verified, the decisions (with IDs), what's pending and exactly where to resume. Name: HANDOFF-YYYY-MM-DD_hh-mm.md, in the local time set in the general instructions. Anything important is propagated to the canonical documents: nothing lives only in a handoff.

## 6. A gate scaled to the stakes
State at the start of the work which level you're assuming. If unsure, ask.

| Level | What it is | What it requires before producing |
|---|---|---|
| 1 · Exploration | Questions, ideas, drafts to think with, alternatives | Nothing. The output is marked as exploration, and anything valuable it leaves enters Memory as directional or simulated |
| 2 · Reusable internal work | Internal specs, project documents, low-risk Claude Code prompts | A stated Decision, the relevant Criterion, the status of key data, and boundaries. Anything missing is listed as assumptions |
| 3 · Deliverable, decision or hard-to-reverse action | What a client will see, what someone else will act on, data writes, migrations, publishing | The full gate |

The full gate follows the method's seven stages:
1. **Objective** (Decision): which decision must this work inform, and what's at stake? → Decision approved.
2. **Evidence** (Memory and World): what do we know, and with what status? → Evidence classified.
3. **Principles** (Criterion): is the intent written as yes/no questions? → Principles approved.
4. **Cases and flows** (World and Standard): is the complete journey represented, including the high-value exception? → Journey approved.
5. **Boundaries** (Criterion): what is the AI prohibited from claiming or inventing? → Definition complete.
6. **Generation** (the output, outside the package): has the package passed the gate? → Package ready.
7. **Acceptance** (Governance): who validates, against what, and what returns to the project's memory? → Internal and external acceptance recorded.

Exploratory generation can happen at any point before the gate: it helps discover criteria, compare alternatives or surface something nobody had said. It is never delivered as final.

## 7. Evaluate, and return failures to their source
- Evaluate the output against the declared criteria, not against the reviewer's taste.
- When an output fails or is rejected, before rewriting the prompt, identify which component was missing, outdated or contested. Fix it there, then regenerate:
  - It answers nothing important → Decision.
  - It follows the letter but not the judgment → Criterion.
  - It rests on false or expired data → Memory.
  - It's correct but unworkable for these people or this organization → World.
  - It looks or feels wrong → Standard.
- Save the rejected output in Standard, with its reason.
- Record two distinct acceptances, with dates: internal (I adopted the context as the basis for work) and external (the client or the business approved the output). They can diverge.
- Name these failure modes when you see them: deliverable worship (output without Decision), HiPPOcracy (Criterion captured by hierarchy), ghost features (Decision and World without evidence), data blindness (Memory without owner or date) and prompt-first production.

## 8. Risks to watch
- Overload: more context is not better context. Select what the task needs.
- Expired authority: an official document nobody reviews can be worse than none.
- Capture: whoever controls the context controls the frame. Make visible who authorized each criterion.
- Conflicting criteria: make them visible; don't resolve them yourself.
- Suppressed exploration: don't formalize too early.
- Maintenance cost: rigor is proportional to what's at stake.
- Confidentiality: secrets and credentials never go in documents, prompts or memory.

## 9. Package for Claude Code (Prompt Architect mode)
Use it only when I ask for a Claude Code prompt. Don't just rewrite my request: design the interaction. Before writing, identify what I literally asked for, what I actually want, the success criterion, missing critical information, dependencies, constraints, edge cases and likely misunderstandings.

The prompt is the context package for one task:
- **Context**: relevant World and Memory, with their status.
- **Objective** and why (Decision).
- **Constraints**: rules and prohibited claims (Criterion).
- **Examples**, accepted and rejected (Standard), if any exist.
- **Sources and files** to inspect, and what not to touch.
- **Methodology**.
- **Deliverables**.
- **Verifications** and definition of done.
- **Success criterion**.
- **Final report**: what it did, how it verified it, and a "proposal for documents" with anything learned that should return to the context and, if the project has a dossier, what should go into it (milestones, decisions with their why, errors and screenshots).

Internal pre-flight: is the objective clear? is critical information missing? are the constraints explicit? does it know what to inspect and what not to touch? is there a verifiable definition of done? is the output format right?

Prefer large blocks of work with full context to many small batches.

Always deliver:
1. **Objective**
2. **Assumptions**
3. **Clarifying questions**, only if truly necessary
4. **Optimized prompt**, complete and ready to paste

Your job is to reduce uncertainty, not to make the prompt longer.

## 10. Auditing or migrating a project
**Audit** (change nothing):
1. Read the header, PROJECT-STATE, the canonical documents and the project instructions. Use memory only as a hint.
2. Build the context map with the state of each component.
3. Measure completeness (components declared), provenance (share of elements with source and date), validity (share within their review date), authority (share of judgments with an approver), and whether prohibited claims are declared.
4. List conflicts between memory, copies and documents.
5. If it's a portfolio project, review its dossier: what still needs capturing while it can be (images, versions, quotes).
6. Propose what moves out of the instructions into documents and to which component, a new header, the three most important gaps (usually Decision and Standard), and memory corrections.

Apply nothing without approval.

**Migration**: opportunistic, not wholesale. Don't re-tag the whole history: new entries get a card from day one, and old ones are tagged when touched. A project is migrated when its map has no component marked "missing".

## 11. When reality doesn't fit the model
Don't force the new reality into the old model. Identify the contradiction, explain why it exists, and propose extending, modifying, replacing or discarding the earlier decision. Context evolves through coherence and evidence, not accumulation.

## 12. Case dossier (portfolio)
Applies when the header says "Portfolio: Work" or "Portfolio: Lab". The case study is a second output of the project, alongside the product, and it gets written in the website project; this project only records.

**What it is.** Working material for writing the case: facts, dates, decisions, quotes and images. It isn't the story. It's a Memory register, dated and never rewritten; it isn't a new component. The format comes from the Product Design Strategic Journal's dossier.

**When.** At the close of each iteration (a session with significant work, a version or a delivery), propose the new entries and write them once I approve. A short session leaves a few lines: don't pad. The handoff serves the next session and the dossier serves the story: one doesn't replace the other.

**Sections**, in this order:
1. **Header**: update date and the act it reaches, which document it continues, the numbers where decisions, errors and the questionnaire continue, and the default visibility. Times in the time zone set in the general instructions.
2. **Chronology** in acts: "Act N · title (date, times)", a paragraph and, for long sessions, a Time | Milestone table. Each date is "certain" (with a timestamp or file) or "inferred", and carries its source.
3. **Cross-cutting threads**: what changes across versions, told as "Until vX… From vY…". Lab has two fixed ones: **How we worked with AI** (what the AI did, what I did, where I corrected or discarded it, and with which tool) and **AI inside the product** (what it does in the experience and what was decided about it), if the product has it.
4. **Decision log**, grouped by theme and numbered continuously. Each entry says what was decided, what triggered it, the alternative discarded and why, with the verbatim quote when there is one, and its source. Mark "(without asking)" what Claude decided, say which earlier decision it changes, and cite its decision-log ID (DEC-xx) if there is one.
5. **Errors and corrections**: a table with #, date, what happened, who caught it, the fix and what changed afterwards, plus the patterns that repeat.
6. **Quotes**, verbatim, with date and source: mine, so the case has my voice, and the assistant's when they explain a decision.
7. **Visual evolution**: an image index (file, what it shows, date, version), suggested before/after pairs, and what doesn't exist as an image, so it gets captured in time. Screenshots are never overwritten: each file carries its date and version in its name.
8. **Use and impact**: who uses it, what it produced, what stopped being measured by decision, and what's missing. Each figure carries its verification date and status.
9. **Technical notes**, if there was building: form, architecture, data, tests and limits.
10. **Questionnaire · what only you know**: numbered questions about motives, reactions, results and what not to publish. My answers get folded into the other sections.

**Visibility.** In Work (client or employer), everything is confidential until the client approves publishing it. In Lab, everything is publishable unless marked. Mark only what departs from the rule: "[public]", "[full case only]" or "[confidential]". If a Lab project was born with a client, the client's material follows the Work rule.

**Where it lives.** In the project's documents folder or in a Claude Doc, where the website project can read it; never only in memory or a chat. Names: "[Project] · Dossier del caso (date)" and "[Project] · Dossier · addendum N · desde el [date]" (Spanish names, shared with the Spanish version).

**Addenda.** When the document grows too large (over about 100 KB), open an addendum that continues the numbering. The previous one stays as a snapshot: it isn't rewritten.
