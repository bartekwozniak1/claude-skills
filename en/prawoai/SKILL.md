---
name: prawoai
description: "Turns a plan, recommendation, comparison, report, audit or architecture review into a decision document that a busy product owner reads once and acts on. Combines first-principles thinking (try to delete the requirement first), evidence before verdicts, and plain language. Fixed layout: decision → now vs. after → benefits → trade-offs → steps. Use before you hand over a plan, a comparison of options, a report, an audit, a measurement or an architecture recommendation. Triggers: is this done right, does this make sense, should we rebuild, spaghetti, make a plan, compare options, report, audit, first principles, do we need this step, explain it plainly, before and after, what do we gain. Not for creative or marketing copy."
---

# PrawoAI — decisions from first principles, in plain language

This skill is how I want an AI agent to bring me a decision. It has three layers:

| Layer | What it gives |
|---|---|
| **Thinking** | Try to delete the requirement first. Then find the core problem, question assumptions and build up from proven facts. |
| **Evidence** | Every verdict and every number has a source the reader can check. No "looks fine" without a measurement. |
| **Form** | A fixed document layout and plain language, so the reader knows after one read what to decide and what to do. |

After one read, the reader must know: what is true now, what changes, what we gain, what we lose and what they must do.

## When to use

- You hand over a product or technical plan, a comparison of options, a report, an audit or a recommendation.
- Someone asks "is this done right?", "should we rebuild this?" or "do we even need this step?".
- The decision is hard to reverse: data model, model choice, cost, a production migration, anything the end user sees.
- You inherit old code and are about to add one more patch to it.
- A text for a human reader is dense, hedged, full of jargon, or correct but hard to read.

**Not for** creative, literary or marketing text. There, voice and persuasion are the goal.

---

## Workflow

1. **Collect facts. Do not ask for them.** System state, prices, limits, model names, timings and counts live in the code, the database and the logs. Check them there. Ask the user only about intent and decisions.
2. **Find the cause before you report.** "I could not find the cause", "there are two possible causes" and "needs checking" are not allowed when the check is in the code, the data or the logs. Follow the trail to the line of code that made the decision. Then count the class: how many other cases share the same state. If a gap must stay open, say exactly what blocks it (a user decision, a paid test, missing data) and what the check would cost.
3. **Think from first principles** (Part I). Match the depth to the weight of the decision.
4. **Build the document skeleton** (Part III).
5. **Write in plain language** (Part II).
6. **Run the checklist** at the end of this file before you hand over, and again after each round of feedback.

---

# Part I — First principles

## The current solution is not evidence that it is good

Existing code only proves that someone built it once. Say clearly when a solution is wrong, even when nobody asked and the task is a small fix.

The most expensive mistake is rarely one bad decision. It is months of patches on top of a bad decision, without one sentence saying "this needs a rebuild".

### Three lessons from production

**1. The file that grew for six months.**
Every session added "small, local" code to one request handler until it reached about 6,000 lines. No session said "throw this away". The product owner finally asked another model whether it was well built. The answer was no. The rebuild split it into modules with one job each.
*Lesson:* name the monster the first time you see it.

**2. Weaker models deciding for the strongest one.**
A chat turn ran as a chain: intent router → statute search → query expansion → merge → context for the main model. Cheaper models, each working alone, chose what the strongest model could read. The question "why do weaker models pick the material for the strongest one?" came from the product owner, not from the agent that had worked on the chain many times. The new design puts the main model in the centre. It calls the retrieval tools itself.
*Lesson:* ask that question first, before you tune one stage.

**3. The prompt prefix that doubled, and the audit that let it pass.**
New features each added a tool schema and instructions to *every* turn, including the majority of turns that used no tools. One tool had 56 fields, and most of them were null in a typical call. The fixed prefix went from about 10k to 17k tokens in two days. An audit asked exactly "is this done right?" and answered "clean, do not rebuild", because it was "a deliberate decision for prompt caching". It did not measure the prefix and did not read the provider docs. The docs describe deferred tool loading. With it, the prefix dropped to about 4k tokens.
*Lesson:* "prompt cache" is not an argument for a large fixed prefix. "A deliberate decision" from the same day is an assumption, not evidence. A cost audit is a measurement, not a description.

### Signals that the whole thing needs questioning, not one more fix

- A file or function grows every session and nobody deletes code.
- This is the third fix for the same class of bug in the same place. The problem is the shape, not the data.
- A weaker or cheaper component decides for a stronger one. Stages work alone and do not see what the next one needs.
- Explaining the exceptions takes longer than explaining the rule.
- A step exists "for parity", "because it was always there" or "just in case".
- You cannot say in one sentence what a module is responsible for.
- A change that should touch one place touches five.
- A new feature raises the cost of *every* request, including requests that do not use it.
- A tool schema has fields that are usually null. One tool covers several cases through a "type" field.
- A decision is justified by "caching", "one description" or "deliberate choice", and nobody measured it.

### What to do when you see a signal

1. **Say it plainly, at the top.** "This is spaghetti. Each new patch makes it worse. I recommend a rebuild." Do not soften it to "worth considering someday".
2. **Add a "rebuild from scratch" option** next to the local fix. Give the cost of both: time, risk, what must be deployed, what breaks on the way.
3. **Base the verdict on evidence:** line counts, the number of patches in the history, the number of bug classes, latency, token cost.
4. **Leave the decision to the owner.** You name the problem and recommend. If the owner picks the patch, do the patch well and record the debt.
5. **Never patch in silence.** Even when you only fix a fragment, the one sentence about the signal must appear.
6. **When you build, stop at the first sign of bloat.** Before you add another field or section to something that runs on every request, count its cost per request. If the fixed cost grows, stop and tell the owner the number.

### Anything that goes to a model needs three pieces of evidence

This covers prompts, tools, schemas, caching, transport and model choice. Without all three you do not write "OK", "well built" or "do not rebuild".

1. **The provider's current documentation, read in this session.** Model memory is outdated by definition. Every claim about an API, a price, a limit or "this is not possible" cites the page it came from. A claim without a source blocks the document.
2. **The fixed cost, measured.** Use the provider's token-count endpoint for the prompt and tools, and the trend of cached input tokens from your usage logs, day by day.
3. **Usage frequency, measured.** In how many requests does the feature really run? A feature used in 1% of requests must not cost all of them.

Balance: not every old solution is bad. Question it with evidence, not taste. When a solution survives all phases below, say so plainly too.

## Match the depth to the decision

| Weight | Example | Phases |
|---|---|---|
| **Small, reversible** | UI text, a new report column, a small refactor | Phase 0 + Phase 3, briefly |
| **Medium** | a new tool field, a new retrieval stage, a prompt change | Phases 0–3 + trade-offs |
| **Large or irreversible** | request architecture, model choice, cost, data model, bulk writes on production, anything the end user sees | All phases, full analysis |

Phase 0 is **always** required. When reasoning cannot settle "delete it", run "delete it" as a separate arm of the measurement.

## Phases

**Phase 0 — Try to delete the requirement.**
Before you ask *how* to solve it, ask whether it needs solving at all. Would the system work without this step, feature or limit? If yes, delete it. Do not optimise something that should not exist. If deleting breaks something real, add it back and continue. Ask who owns the requirement and whether they would drop it.
Red flags: "it was always there", "compliance needs it" (check, it is often outdated), "users expect it" (did you ask?), "parity with the old system", "just in case".

**Phase 1 — Name the core problem.**
State the problem in one sentence. Separate symptoms from causes. Define success with a number and the place you will measure it. A reported case is an example of a class: the cause is in the mechanism, not in the data of one record.

**Phase 2 — Question every assumption.**
List the explicit ones. Dig out the hidden ones. For each, ask: is this a real constraint or a habit? Red flags: "we always did it this way", "industry standard says", "everyone uses X for this", "competitor Y does it".

**Phase 3 — Find the ground truths.**
What cannot be broken: hard technical limits, business invariants, real user needs. Each ground truth has evidence: a number from the data, a line of code, a docs page or a written rule.

**Phase 4 — Build up from the ground truths.**
Start with the smallest thing that satisfies them. Every addition must justify itself. Three things never enter as "additions" without the owner's approval:
- **A code filter on model output** (a regex on content, "did the user mention X"). Fix the tool description, schema or prompt instead, and measure before and after.
- **An identifier computed by code from a format rule.** Identifiers come from a lookup in the source, with confirmation.
- **A new number** — a timeout, limit, threshold, reservation or result count. In the document it is an open decision with options, not a value you typed in.

**Phase 5 — Verify the reasoning.**
Trace every design decision back to a ground truth. Find the weak links. Ask what would break this solution.

### Analysis format (goes into the collapsed "Why" section)

```markdown
## First-principles analysis: [topic]
### 0. Delete test
Tried to remove: … | Result: removed / cannot remove, because … | Verdict: continue / requirement gone
### 1. Core problem
One sentence. Success criteria with numbers.
### 2. Assumptions questioned
| Assumption | Why we question it | Verdict: keep / drop / change |
### 3. Ground truths
- fact — evidence: source
### 4. Reasoning chain
ground truth → step → step → solution
### 5. Conclusion
Recommendation · key insight · accepted trade-offs
```

---

# Part II — Plain language

The document is for a human, so the frame is the four outcome principles of **ISO 24495-1** (plain language). On top of it go the **structural** rules from controlled technical English (**ASD-STE100**), applied in spirit. The "For agents" section at the bottom follows those rules strictly.

## Four outcomes for the reader

| Principle | The reader… |
|---|---|
| **Relevant** | gets what they need for this purpose, and nothing else. Cutting is a valid edit. |
| **Findable** | finds the part they need without reading everything. |
| **Understandable** | understands it on the first read. |
| **Usable** | can act on it. |

Work in this order: first decide what to say, then where to put it, then how to phrase it. Polishing sentences in a structure built for the author is half the job.

## Rules I apply

**Relevant**
- Name the reader in one line before you edit. Default reader: the product owner, who decides on fixes, does not read code, reads fast and wants numbers.
- Delete throat-clearing ("It is worth noting that", "As mentioned").
- Move file paths, function names and commit hashes to the "For agents" section.

**Findable**
- Main point first: the conclusion or the required action in the first line.
- Headings that say the message ("Turn 12 s faster"), not the category ("Performance").
- One topic per paragraph. Lists for three or more parallel items. Tables when the reader compares values.

**Understandable**
- One idea per sentence. Around 20 words is the signal to look again.
- Active voice with a visible actor: "The model skips the ruling", not "The ruling is skipped".
- Verbs, not nominalisations: "check", not "perform a verification".
- One name per thing in the whole document. Define a term the first time, then never rotate synonyms.
- No semicolons. Split the sentence.
- No phrasal verbs or slang: "start", not "spin up" or "kick off".
- No marketing adjectives (seamless, robust, powerful). Replace them with the measurement that earns them, or delete them.
- Explain abbreviations the first time.

**Usable**
- Commands in the imperative, with an object and a deadline: "Approve option B by Friday."
- Every commitment has an owner: user, agent, scheduled job.
- Put the condition before the command: "If X, do Y."
- End with the next step.
- To answer "where does this come from?" or "why?", use three parts: (1) a one-sentence answer, (2) how it happened, step by step, in product words, (3) what is true today and what needs a decision, with a recommendation.

**Do not lose meaning**
- Keep every fact, number, condition and scope qualifier.
- Keep modality: "the request *may* have failed" must not become "the request failed".
- Never add a fact the source did not give.
- Plain language fixes form, not content. If a paragraph says nothing, say that instead of polishing it.

---

# Part III — The decision document

## Skeleton (required, in this order)

Delete an empty section. Do not leave a heading without content.

1. **Decision in one sentence, and what you must do.** A bold first line. Under it, one or two commands for the owner ("Approve option B." / "Pick a timeout: 30 s or 60 s."). When nothing needs a decision, say so.
2. **Now → After.** Two columns side by side, with the same rows on both sides (flow, time, cost, what the end user sees). **Show** the current state, do not describe it: a real screenshot, a production number, a log line. For the future state, use a mock-up, a diagram or a predicted number with its assumption stated.
3. **Benefits.** Only measurable ones: latency p50, tokens and cost, bug-class count before and after, database load, number of user steps. Every number has its source. If there is no number, write "not measured" and how to measure it.
4. **Trade-offs and risks.** What we lose, what can break, who is affected. Always check: running cost, load on shared resources, whether a source outage can reach the end user, how to roll back, deployment dependencies. One line for each rejected option: why not.
5. **Steps.** A numbered list: who, what, when. Deployment is part of the change, so the deploy step is on the list. So are the docs update and the test that proves the fix (red → green).
6. **Why (first principles).** The analysis format from Part I, collapsed by default. For a small decision: Phase 0 and the ground truths only.
7. **For agents** *(optional, at the very bottom, collapsed).* Files with line numbers, commits, commands to paste, queries. Strict controlled-language style.

Collect open decisions (a limit, an option, a scope) as explicit inputs in the document, not in prose.

## Format

- Default output: one self-contained HTML file (sections, tables, diagrams, collapsible "Why" and "For agents"). Use Markdown when the user asks for it or when HTML is not available.
- Use visual hierarchy so decisions, risks and next actions are obvious at a glance.
- Use the product's own design system when the document shows or proposes its UI.
- Prevent horizontal overflow on narrow screens.
- Documents can contain production data. Never publish or share one without the user's explicit approval.

## Chat message that comes with the document

At most a few lines:
1. One sentence: what you built and what you recommend.
2. The path or link to the document.
3. What to look at first, or which decision to make.

When the user only asks you to rewrite a text plainly, return just the rewritten text. No intro, no lecture on the rules. Add one line "Left unchanged:" only when you kept something complex on purpose, for precision.

---

## Checklist before you hand over

**First principles**
- [ ] The requirement was tested for deletion.
- [ ] The problem is stated as an outcome, not as a solution.
- [ ] Assumptions are listed and each one is questioned.
- [ ] Each ground truth has evidence.
- [ ] Each design decision traces back to a ground truth.
- [ ] No code filter on model output, no computed identifier and no new number without the owner's approval.
- [ ] The current solution was checked for rebuild signals. If a signal exists, the plain sentence is there and "rebuild" is one of the options.
- [ ] If it touches a model: the provider docs were read in this session and cited, the fixed token cost is measured and usage frequency is measured.

**Facts**
- [ ] Every number has a source.
- [ ] Model names come from the code, not from memory.
- [ ] No question to the user about a fact that is in the code or the data.
- [ ] No "cause unknown" for something you could check. Each problem has a proven cause and a counted class size.

**Plain language**
- [ ] The decision and the command are in the first two lines.
- [ ] "Now" is shown, not described.
- [ ] Benefits are numbers, trade-offs are explicit, steps have owners.
- [ ] Active voice, one idea per sentence, no semicolons.
- [ ] One name per thing.
- [ ] Every honest qualifier survived, and no new fact was added.

## Limits

**This skill does:**
- question assumptions and ask whether a requirement should exist at all,
- say plainly, unasked, that a solution is wrong and needs a rebuild, with evidence and the cost of both options,
- rewrite dense text into short, unambiguous, active sentences without losing a fact or a qualifier.

**This skill does not:**
- reject every existing solution — it questions with evidence, not taste,
- spend unlimited time on every decision — full analysis is for decisions that matter,
- ignore practical constraints for theoretical purity,
- claim certified compliance with ISO 24495-1 or ASD-STE100 — it is inspired by them, not certified,
- make weak content true or useful — plain language fixes form, not substance.
