---
name: design-principles
description: Define, test, and apply durable project principles when product or engineering choices involve competing priorities. Use for recurring trade-offs, ambiguous design decisions, and reviews where more than one approach is viable.
---

# Design principles

A useful principle predicts which option the team will choose and what cost it will accept.

## Learn the priorities

Look for the user's commitments and the reasons behind relevant project decisions. Separate hard constraints, recurring preferences, and temporary compromises. Existing code alone cannot tell you which is which.

When priorities are still taking shape, show the user a real choice, the consequence of each option, and your recommendation. Ask about a missing preference only if it would change a consequential decision. Keep inferred preferences provisional until confirmed.

Express each principle as a rule someone can reuse. State when it applies, what wins, what the team gives up, and where the rule stops. Keep the reason or source with it.

> When a change could destroy a user's only copy of their work, favor recovery over speed, even if saving takes longer. A disposable preview can be regenerated, so it can favor speed.

## Test the rule

Predict a past decision you did not use to derive the rule, then compare with the actual choice and rationale. If no such example exists, use a realistic dilemma and a boundary case. If the rule justifies either answer equally well, sharpen it. Investigate a mismatch before treating it as an exception.

## Decide

Rule out options that violate hard constraints. Compare the rest, including the status quo when relevant, against the same project goals. If principles conflict, explain which takes priority here and why. If the choice hinges on a disputed fact, run the smallest check that could settle it.

When tested guidance settles a familiar choice, act within the request without asking again. For a low-risk, reversible choice, state any assumption and proceed. In a review, connect the decision to observable consequences and a way to verify them.

Treat a correction as evidence about the rule's scope. Distinguish a one-off exception from a lasting change. When maintaining project guidance is in scope, update the existing project record with the rule and its boundary case. Keep project preferences out of this shared skill.
