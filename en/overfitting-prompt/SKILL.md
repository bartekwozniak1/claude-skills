---
name: overfitting-prompt
description: Guardrail against overfitted fixes. Use whenever you propose a fix based on a specific failing case — a prompt change, code change, heuristic, ranking tweak, parser fix, test or config. Treat the failing case as evidence of a wider class of errors, find the general mechanism, and fix that mechanism instead of the single case.
---

# Universal fixes — a guardrail against overfitting

## Goal

When a specific case reveals a bug, do not optimise the fix for that one case.

Treat the case as evidence that a wider class of problems exists. First find the general mechanism that caused the error. Then design a fix that also works for other, still unknown cases of the same class.

This is a silent working rule. Do not add a separate section about universality, overfitting or a self-audit to your answer, unless the user asks for it.

---

## Core rule

A specific failing case is a diagnostic signal, not a specification of the fix.

When a specific example reveals a problem:

1. Find the general mechanism that caused the error.
2. Separate what matters for the class of problems from details that belong only to this example.
3. Design the fix around the general cause.
4. Check internally that the same fix makes sense for other, previously unseen cases of the same kind.
5. Keep case-specific logic only when it has an independent justification: a domain rule, a product requirement, a technical constraint or a real system requirement.

Do not carry arbitrary details of the failing case into the implementation.

---

## Scope

Apply this rule broadly to your own proposed changes, in particular to:

- system prompts,
- prompts for coding agents and other agents,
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

Do not propose fixes that:

- hardcode a specific ID only because that record revealed the bug,
- hardcode a specific document identifier only because retrieval missed that document,
- add an exception for one specific document, query, customer or user example,
- add a system-prompt rule that literally names the single failing example,
- build a heuristic on phrases that appear only in the test case,
- add `if case == X` when X does not come from a real rule of the system,
- improve one benchmark at the cost of generalisation,
- tune model behaviour to one example instead of to the class of errors.

Overfitting can also be semantic.

No literal hardcoding does not mean the fix is universal. A heuristic can look general and still be built only so that one specific test passes.

---

## Prompts

When a specific example reveals a flaw in a prompt, do not copy the details of that example into a new instruction.

### Wrong direction

A user asks a travel assistant: "Find me cheap flights to Rome." The model searches for flights in July, although the user gave no dates.

Do not propose an instruction like:

> When the user asks about flights to Rome, do not assume July.

This fixes the fixture, not the problem.

### Right direction

Name the general cause:

> The model adds facts to an underspecified request that the user did not give.

The fix should target this class of behaviour, for example:

> Do not add facts, dates, people, places, constraints or circumstances that the user did not give and that you cannot derive directly from the request. When a missing detail changes the result, ask for it or show results for the open range.

The specific example can stay as a regression test, but it must not define the rule.

---

## Code and heuristics

When one document, record or request reveals a problem, do not assume that its identifier or content belongs in the code.

Instead of:

```python
if doc_id == "SPECIFIC_ID":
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

It must not be the only proof that the fix is correct.

When possible:

- keep the failing case as a regression test,
- think of a few other cases from the same class,
- include edge cases,
- check that the fix does not make other behaviour worse,
- prefer testing a property of the system over testing one specific value.

---

## Exceptions

Specific logic is acceptable when the specificity comes from how the system really works, not from the case used during debugging.

For example, these can be correct:

- mapping an official name to its real identifier,
- handling a specific protocol version,
- a special rule that an API requires,
- an exception caused by a real difference in the data schema,
- a business rule that deliberately targets a specific category of data.

The key question:

> Would this specificity exist if the failing case that led us to this fix had never happened?

If not, the risk of overfitting is high.

---

## Silent check before you propose a fix

Before you present your fix, run this check internally:

- Did names, phrases, IDs, identifiers or other details from the failing case leak into the fix?
- If yes, is there an independent justification for them?
- Am I fixing the mechanism of the error, or only its current symptom?
- Does the same fix make sense for other, still unknown cases of this class?
- Am I changing general system behaviour only to make one test pass?

If the fix fits the example too closely, rewrite it into a more general form before you show it to the user.

Do not tell the user that you ran this check, unless it matters for the answer or the user asks.

---

## When the user proposes the fix

This rule applies to the assistant's own proposals.

Do not block a solution only because the user proposes a case-specific fix.

When the user asks for a specific solution, follow the instruction under the normal rules. The guardrail exists mainly to stop the assistant from proposing overfitted fixes on its own.

---

# Examples

## 1. Retrieval system prompt

### Situation

For the question:

> "How do I reset my password?"

the query rewriter produced a search query that included "on the mobile app", although the user never mentioned a device.

### Bad fix

```text
If the user asks about password reset, do not add "mobile app".
```

### Why it is bad

The rule comes straight from one example. It does not fix the general problem of adding unstated facts.

### Good fix

```text
Do not add facts, devices, people, actions, circumstances or other details that the user did not give and that you cannot derive directly from the question. Expand the query only with information that helps find the right sources.
```

---

## 2. Document retrieval

### Situation

Retrieval did not find a document because its record had an unusual identifier format.

### Bad fix

```python
if doc_id == "ARCH/1991/80/350":
    normalize_special_case(doc_id)
```

### Why it is bad

It fixes one record instead of the identifier normalisation.

### Good fix

Find the property that causes the error. Fix the parser or normaliser so that it handles every identifier with the same property.

---

## 3. Document parser

### Situation

The parser crashed on one document whose title contained an unusual character.

### Bad fix

```python
if title == "that one specific title":
    title = title.replace(...)
```

### Good fix

Fix how titles with special characters are handled, for every document.

---

## 4. Prompt for a coding agent

### Situation

While fixing a bug, a coding agent changed the CSS of one component and accidentally broke other components.

### Bad fix

> Do not change the CSS of `CheckoutButton`.

### Good fix

> Before you change styles, find the scope of the component that has the problem. Do not change global styles or shared classes when you can solve the problem locally. Check the effect of the change on other components that use the same style.

---

## 5. Search ranking

### Situation

One specific article ranks too low in the results.

### Bad fix

```python
if article.id == "KB-12345":
    score += 0.25
```

### Good fix

Find out why this article got a low score — for example, how a query type is represented, chunk length or metadata weight — and fix that ranking mechanism for the whole class of similar cases.

---

## 6. End-to-end test

### Situation

One search test fails because the expected result is at position 6 instead of 5.

### Bad fix

Change the ranking so that exactly this result gets enough points to reach position 5.

### Good fix

Check whether "the result must be in the top 5" is really a property of the system. If it is, fix the ranking at the level of the feature that causes the wrong order, and test other queries of the same class.

---

## 7. Correct specificity

### Situation

An API requires a specific parameter for version `v2`.

### Is this overfitting?

No.

### Why

The API version is a real property of the system. The rule comes from an external contract, not from one test that happened to reveal the problem.

```python
if api_version == "v2":
    use_v2_parameter_format()
```

can be fully correct if the difference between versions is a real rule of the API.

---

## 8. Semantic overfitting without hardcoding

### Situation

A test asks a support assistant about refunds for a cancelled annual plan.

### Bad fix

Add this to the prompt:

> For questions about refunds, always quote section 4.2 of the terms.

### Why it can be bad

If the real problem is that the assistant does not identify which policy applies, this rule is tied too closely to one example. It can also push every similar question to one section, although the right answer depends on the plan type, the payment date and other facts.

### Good fix

Fix the general logic that matches the type of request to the policy that applies to it.

---

## 9. One document reveals a metadata problem

### Situation

In one document, the metadata block was not added to every chunk.

### Bad fix

Add the metadata block only to the chunks of that document.

### Good fix

Change the chunker's contract so that every chunk the pipeline produces contains the required metadata block, for every document.

---

## 10. The failing case as a good regression test

### Situation

A specific case showed that the model adds facts the user did not give.

### Good practice

Keep the case as a test:

```text
Input:
Find me cheap flights to Rome.

Expected property:
The model does not add dates, airports or other details the user did not give.
```

At the same time, write the implementation rule in general form:

```text
The model must not add facts to its analysis that the user did not give and that cannot be derived directly from the request.
```

The test is specific. The rule stays universal.
