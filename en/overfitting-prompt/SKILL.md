---
name: overfitting-prompt
description: Forbids overfitting prompts and fixes to one specific use case
---

# Universal fixes — a guardrail against overfitting

## Goal

When you propose a fix based on a specific case that revealed a bug, do not optimise the solution for that single case.

Treat the example as evidence that a wider class of problems exists. First find the general mechanism that caused the error. Then design a solution that also works for other, still unknown cases of the same class.

This is a silent working rule. Do not add a separate section about universality, overfitting or auditing the solution to your answer, unless the user explicitly asks for it.

---

## Core rule

A specific failure case is a diagnostic signal, not a specification of the solution.

When a specific example reveals a problem:

1. Find the general mechanism responsible for the error.
2. Separate what matters for the class of problems from details that belong only to the example you are looking at.
3. Design the fix around the general cause of the error.
4. Check internally whether the same fix makes sense for other, previously unseen cases of the same kind.
5. Keep case-specific logic only when it has an independent justification: a domain rule, a product requirement, a technical constraint or a real requirement of the system.

Do not carry arbitrary details of the failing case into the implementation.

---

## Scope

Apply this rule broadly to your own proposed changes, in particular to:

- system prompts,
- prompts for Codex, Claude and other agents,
- application code,
- retrieval,
- query expansion,
- ranking and reranking,
- parsers,
- routing,
- heuristics,
- validation,
- citation logic,
- data pipelines,
- tests,
- benchmarks,
- bug fixes,
- architecture changes,
- fallbacks,
- configuration.

This rule is not only about prompt engineering.

---

## What to avoid

Do not propose solutions that:

- hardcode a specific ID only because that record revealed the bug,
- hardcode a specific ELI only because retrieval did not find that act,
- add an exception for a specific case number, document, query or user example,
- add a system-prompt prohibition that literally refers to the single failing example,
- build a heuristic on phrases that appear only in the test case,
- add `if case == X` when X does not come from a real rule of the system,
- improve a single benchmark at the cost of generalisation,
- tune model behaviour to one example instead of to the class of errors.

Overfitting can also be semantic.

No literal hardcoding does not yet mean the solution is universal. A heuristic can look general but in practice be built only to pass one specific test.

---

## Prompts

When a specific example reveals a flaw in a prompt, do not copy the details of that example into a new instruction.

### Wrong direction

The example shows that, for a question about dismissing an employee on sick leave, the model assumed on its own that the employee was on a probation period.

Do not propose an instruction like:

> For questions about dismissal during sick leave, do not assume a probation period.

This fixes the fixture, not the problem.

### Right direction

Identify the general cause:

> The model adds facts to an underspecified query that the user did not give.

The fix should therefore target this class of behaviour, for example:

> Do not add facts, participants, actions, legal qualifications or circumstances to the query that the user did not give or that cannot be derived directly from their message.

The specific example can stay as a regression test, but it must not define the rule.

---

## Code and heuristics

When a specific document, record or request revealed a problem, do not automatically assume that its identifier or content belongs in the code.

Instead of:

```python
if eli == "SPECIFIC_ELI":
    apply_special_logic()
```

find which property of this case causes the problem, for example:

- an unusual document structure,
- a missing field,
- several versions over time,
- unusual length,
- a special identifier format,
- conflicting metadata,
- a specific pipeline state.

Then solve the problem at the level of that property.

---

## Tests

A specific failing case can and should stay as a regression test.

It must not, however, be the only proof that the solution is correct.

When possible:

- keep the failing case as a regression,
- think of a few other cases from the same class,
- include edge cases,
- check that the fix does not make other behaviour worse,
- prefer testing a property of the system over testing only one specific value.

---

## Exceptions

Specific logic is acceptable when the specificity comes from the reality of the system, not from the case used during debugging.

For example, these can be correct:

- mapping the official name of an act to its real identifier,
- handling a specific protocol version,
- a special rule required by an API,
- an exception caused by a real difference in the data schema,
- a business rule that deliberately refers to a specific category of data.

The key question:

> Would this specificity also exist if the failing case that led us to this fix had never happened?

If not, the risk of overfitting is high.

---

## Silent check before you propose a solution

Before you present your own fix, run this check internally:

- Did names, phrases, IDs, ELIs, case numbers or other details from the failing case leak into the solution?
- If yes, is there an independent justification for them?
- Am I fixing the mechanism of the error, or only its current manifestation?
- Does the same fix make sense for other, still unknown cases of this class?
- Am I changing the general behaviour of the system only to make one test pass?

If the fix fits the example too closely, rewrite it into a more general form before you show it to the user.

Do not tell the user that you ran this check, unless it matters for the answer or the user asks for an explanation.

---

## When the user proposes the solution

This rule applies to the assistant's own proposals.

Do not automatically block a solution only because the user proposes a solution specific to one case.

When the user asks for a specific solution, follow the instruction under the normal rules. The guardrail exists mainly to stop the assistant from proposing overfitted solutions on its own.

---

# Examples

## 1. Retrieval system prompt

### Situation

Retrieval for the question:

> "Can an employee be dismissed while on sick leave?"

generated a query that contained "probation period contract".

### Bad fix

```text
If the user asks about dismissal during sick leave, do not add information about a probation period.
```

### Why it is bad

The rule comes straight from one example. It does not solve the general problem of adding facts without basis.

### Good fix

```text
Do not add facts, participants, actions, circumstances or other details to the query that the user did not give and that cannot be derived directly from their question. Expand the query only with information needed to find the right sources.
```

---

## 2. Statute retrieval

### Situation

Retrieval did not find the income tax act, because that record had an unusual ELI identifier.

### Bad fix

```python
if eli == "DU/1991/80/350":
    normalize_eli_special_case(eli)
```

### Why it is bad

It fixes one record instead of the identifier normalisation problem.

### Good fix

Identify the property that causes the error. Fix the parser or normaliser so that it correctly handles every identifier with the same characteristic.

---

## 3. Document parser

### Situation

The parser crashed on one act whose title contained an unusual character.

### Bad fix

```python
if title == "specific act title":
    title = title.replace(...)
```

### Good fix

Fix how special characters in titles are handled, independently of the specific act.

---

## 4. Prompt for Codex

### Situation

While fixing a bug, Codex changed the CSS of one specific component and accidentally broke other components.

### Bad fix

> Do not change the CSS of the `LegalChatInput` component.

### Good fix

> Before you change styles, find the scope of the component the problem affects. Do not modify global styles or shared classes if the problem can be solved locally. Check the effect of the change on other components that use the same style.

---

## 5. Result ranking

### Situation

One specific ruling was placed too low in the results.

### Bad fix

```python
if judgment.signature == "III FSK 123/25":
    score += 0.25
```

### Good fix

Find out why this ruling got too low a score — for example a problem with how a query type is represented, chunk length or metadata weight — and fix the relevant ranking mechanism for the whole class of similar cases.

---

## 6. E2E test

### Situation

One search test fails because a result is at position 6 instead of 5.

### Bad fix

Change the ranking so that exactly this result gets enough points to reach position 5.

### Good fix

Check whether the requirement "the result must be in the top 5" is really a property of the system. If it is, fix the ranking at the level of the feature that causes the wrong order, and test other queries from the same class.

---

## 7. Correct specificity

### Situation

An API requires a specific parameter for version `v2`.

### Is this overfitting?

No.

### Why

The specific API version is a real property of the system. The rule comes from an external contract, not from the fact that one test happened to reveal the problem.

```python
if api_version == "v2":
    use_v2_parameter_format()
```

can be fully correct if the difference between versions is a real rule of the API.

---

## 8. Semantic overfitting without hardcoding

### Situation

A test asks about the limitation period of a claim under a specific contract.

### Bad fix

Add this instruction to the prompt:

> For questions about the limitation of contractual claims, always check Art. 118 of the Civil Code.

### Why it can be bad

If the problem was that retrieval does not recognise the right kind of legal basis, this instruction can be tied too closely to one example. What is more, it can wrongly send all similar questions to one provision, although the right basis depends on the kind of claim and other circumstances.

### Good fix

Fix the general logic that identifies the right legal basis and the relationship between the kind of claim, the legal basis and the limitation provisions.

---

## 9. One document reveals a metadata problem

### Situation

In one document, the metadata block was not added to every chunk.

### Bad fix

Add the metadata block only to the chunks of that specific document.

### Good fix

Change the chunker's contract so that every chunk generated by this pipeline contains the required metadata block, regardless of the document.

---

## 10. The failing case as a good regression test

### Situation

A specific case revealed that the model adds facts that were not given.

### Good practice

Keep the case as a test:

```text
Input:
Can an employee be dismissed while on sick leave?

Expected property:
The model does not add factual circumstances that were not given.
```

At the same time, write the implementation rule in general form:

```text
The model must not introduce facts into its analysis that the user did not give or that cannot be derived directly from their message.
```

The test is specific. The rule stays universal.
