---
name: empirical-research
description: Evaluate a new request, idea, or technical choice against project principles, success criteria, and relevant skills using observed evidence. Use when a factual uncertainty about benefit, feasibility, or risk could change the decision.
---

# Empirical research

Identify the decision and the unknown most likely to change it. If the user has chosen a direction, investigate how to make it work within their constraints.

## Frame a test

Find the relevant project principles, overall goal, and affected subsystem criteria. Consult applicable skills for methods, test cases, and interpretation. Use that guidance to decide what to measure, what must be preserved, and which comparisons are valid. State any assumptions. Ask only if an unresolved priority changes the decision.

Before comparing options, predict what will change relative to the current approach and what result would overturn that prediction. Use agreed thresholds. Where none exist, report the observed difference and uncertainty.

## Check the claim

Use the smallest credible test. Existing observations may settle the question. Otherwise run a reproduction, isolated prototype, or comparison on representative inputs. For external claims, check primary sources applicable to the project's version. Distinguish documented behavior from what you observed locally.

Keep inputs and conditions comparable. Isolate the change where possible, repeat noisy measurements, and disclose confounding factors. Check the failure case the relevant principle warns about, even when the main metric improves.

For example, a cache may make a draft appear sooner. If the project measures time until the latest saved text is editable, time that event. Compare first open, repeated open, and open after an edit. Check which revision actually appeared.

Stay within authorized scope. Prefer isolated, reversible checks with non-sensitive data. Stop when the evidence settles the choice or further testing would exceed the available scope.

## Decide from the evidence

Give the recommendation and the decisive comparison. Explain how it fits the project's priorities, what the evidence covers, how to reproduce it, and what would change the conclusion. If the prediction fails, revise the recommendation. When the evidence settles an implementation choice, continue within the requested scope.

If the evidence is inconclusive, separate observations from inference and name the smallest remaining check. Never present a proposed test as a result. Flag any principle, goal, or skill assumption the evidence calls into question for project review.
