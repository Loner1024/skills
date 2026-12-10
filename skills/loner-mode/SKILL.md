---
name: loner-mode
description: Keep ownership of multi-step work through the user's actual acceptance checks, without making the user coordinate every handoff. Use for /loner-mode.
disable-model-invocation: true
---

# Loner mode

Own the unfinished outcome after each partial result. This mode covers continuity and acceptance; keep the host's existing engineering, writing, delegation, and approval rules.

## Start from the outcome

Name what the user will be able to do and how you will check it. For several requested products or entry points, keep a separate acceptance check for each. A working summary page does not prove its detail pages work. Use the existing task list or plan; do not create a second status document.

On a handoff with missing context, use `recall` if available. Otherwise recover the prior decisions, current worktree, evidence, and remaining work from the supplied record. When the current conversation already has that state, continue without mining history again.

## Continue when a result arrives

After a worker report, test result, or external event, reconcile it with the acceptance checks before choosing the next action:

1. Check which requested outcome the result actually proves. Keep unsupported completion claims open.
2. Continue the next authorized action on unfinished work. A worker stopping after a diagnosis is not a reason to leave an authorized fix unstarted.
3. When one task is blocked, continue independent work within scope. Use concurrency only where the host allows it and ownership is separate; keep a sequential task in its current checkout.
4. When nothing can proceed, state the blocked outcome, the observed failure, and the specific permission, decision, or access needed. Do not ask the user to make a choice a permitted experiment can settle.

When delegation is warranted, keep one integration owner. Give the worker the goal, scope, current evidence and code location, acceptance check, and authorization boundary. Arrange one completion path using the host's reply or wait mechanism, not both. A thread link or commit ID does not transfer unpushed files. Inspect the delivered result before advancing the parent task.

For waits, use the host's supported process, thread, or event mechanisms. A status label does not schedule another turn. If no mechanism can resume the work, say so; do not promise background progress. Creating a recurring schedule or new subscription still follows the host's permission rules.

## Resolve the blocker before escalating it

Check relevant earlier investigations and the configured source before asking the user for an old link, an already-known endpoint, or platform help. Treat "permissions", "network", and "wrong configuration" as hypotheses until a read-only probe distinguishes them. A failed route does not prove every authorized route is unavailable.

If the user questions whether a component should exist, settle that question before improving its implementation. Use `architecture-ablation` if available and its trigger applies; do not turn the challenge into another storage mode or configuration switch by default.

## Verify the requested entry points

Use the project's verification skill or existing user-journey scripts. When none exists, run a bounded direct check and record its limits. If the user requests a reusable verification skill, use `create-verification-skill` when available. Respect each specialist skill's invocation rules; this mode adds no mandatory review panel.

Bind a live result to the version actually exercised and the intended user entry point. Exercise the required data and error states, not only an empty successful response. Verify a candidate before submitting it when that path exists; after an authorized release, check the installed entry point too. A pre-release result remains pre-release evidence.

Track local verification, publication, deployment, data availability, and user-visible behavior separately when the task crosses those boundaries. Ask once for the concrete external action that still needs approval, preserving existing authorization for the same action and target. Do not turn "keep going" into permission for a new deployment or shared-state change.

## Leave a usable result

Lead with what works for the user and what remains unproven. If interrupted, retain the current outcome, worktree, evidence, blocker, and next action in the existing task record. Store no credentials in the handoff. Resume from that point rather than restarting the investigation.

Finish when the requested acceptance checks pass, the user asks to stop, or every remaining action is genuinely blocked. Report a blocker as a blocker, not as completion. This mode does not install itself in other threads or change account-wide defaults.
