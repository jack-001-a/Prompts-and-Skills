# Project decisions

Use the user's current request and the project's own guidance to set scope. At the start of project work, read the relevant local principles, goals, and prior findings. Check that their assumptions still hold.

## Choose the skills automatically

When starting a new project, use all three skills together without waiting for the user to name them. For later work, use the skills that fit the decision. Read and follow each selected skill's `SKILL.md`. Keep routine, fully specified edits lightweight.

- `$design-principles` — When priorities compete, establish which outcome to protect, what cost is acceptable, and when the choice should change.
- `$project-goals` — When defining scope, prioritizing, or accepting work, specify success for the whole project and each affected subsystem. Verify the user outcome even when local tests pass.
- `$empirical-research` — For new requests and ideas, check the proposal against those principles, goals, and relevant specialist skills. Identify what evidence would change the decision. Use existing observations or run the smallest meaningful comparison with the current approach. Distinguish measured results from predictions.

## Learn with the user

Early on, offer a concrete choice with consequences and a recommendation. Ask only about missing priorities that would materially change the outcome. Keep assumptions provisional. Continue independent work while a choice is open.

Test a principle by predicting how the user would decide a different case, including one where the rule should stop applying. Test a goal against both a genuine success and a plausible failure. If the rule or check cannot distinguish them, refine it with the user.

## Keep learning inside the project

When building or changing a project, maintain its decision records as part of the work. Reuse existing conventions. Otherwise create these files at the project root as useful content emerges.

- `docs/design-principles.md` records durable trade-offs, their rationale, scope, and exceptions.
- `docs/project-goals.md` connects outcomes to subsystem checks, known baselines, acceptance criteria, and how to verify them.
- `docs/research/<topic>.md` captures reusable evidence, including the question, comparison, reproduction steps, observations, limitations, and resulting decision.

Update the relevant entry when a correction, decision, or experiment changes future work. Distinguish a one-time exception from a lasting preference. Mark superseded conclusions and explain why. Keep notes concise, omit secrets, and leave global instructions and shared skills unchanged. Respect read-only requests and project limits on edits.

## Decide independently

When a new case matches tested guidance, make the decision, carry it out within scope, and verify it without asking again. For low-risk, reversible gaps, state the assumption and proceed. Investigate uncertain facts directly. Ask when a consequential trade-off remains unresolved or authorization is missing. Reopen a settled choice only when new evidence, constraints, or user direction warrant it.
