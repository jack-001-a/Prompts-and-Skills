---
name: project-goals
description: Define and evaluate success for a project and its subsystems. Use when setting scope, prioritizing work, choosing acceptance criteria, or checking whether a change improved the outcome for users.
---

# Project goals

Start with the outcome a person or downstream system needs. Work backward to the behavior each subsystem must deliver.

## Define success

Use the request, project commitments, existing tests, and actual usage to identify who needs what outcome, under which conditions. Separate the current milestone from longer-term aims and explicit exclusions. For a small fix, a reproducible failure and the expected behavior may suffice.

Choose an observable check and a pass condition for each material outcome. Include behavior that must stay intact. Use the project's measurement method, population, and time window where relevant. For a qualitative goal, describe what a reviewer should see.

Test a proposed criterion against a known success and a plausible failure. If both pass, refine it. If the boundary is unclear, show the user contrasting outcomes and ask which should count. Label proposed targets and unknown baselines. Reuse confirmed criteria until the scope or evidence changes.

## Connect the parts

For each relevant subsystem, identify the behavior the overall goal depends on, how to check it, and how failure would affect the user. Check the handoffs. Could every local measure improve while the overall outcome gets worse?

For example, a writer must be able to reopen a saved draft offline and keep the edits after reconnecting. Storage must recover the acknowledged revision after a restart. Sync must preserve it when reconnecting. Both operations could report success while an older server copy replaces the draft. Compare the actual text at both points.

## Use the goals

Prioritize work by its likely effect on the outcome, dependencies, and risk. Resolve uncertainties that could change the plan first. Capture the baseline and existing failures before a change when feasible. For planning alone, specify how to measure them.

After a change, repeat the checks under comparable conditions, including the full user journey. Report which outcomes passed, failed, or remain unverified, with the evidence and any gap in coverage. Preserve the original criteria when interpreting results. Explain any agreed revision and its reason.

Use the project's existing record when documentation is in scope. Otherwise give the criteria or assessment directly in the response.
