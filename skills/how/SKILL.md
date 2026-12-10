---
name: how
description: |
  Load when the user asks how a subsystem works, wants a code walkthrough before changing it, or
  asks where something lives: "how does X work", "walk me through this", "which package owns
  this", "what layer is this in". It explains architecture and runtime flow at the level of a
  senior engineer onboarding onto the subsystem, enough for a working mental model.
  Also load when the user says 这块代码怎么跑 / 这个子系统怎么工作 / 先讲讲这段代码 / 代码走读 /
  这个逻辑放哪 / 归属哪一层 / 该放哪个包.
  Not for whether the shape is right (codebase-design) or why it was built this way (why).
---

# How

Explore the codebase to answer "how does X work?" questions.

If the scope is ambiguous, state your interpretation and explore. The user can redirect.

## 1. Explain

Spawn one read-only subagent that explores and explains in one pass, with the user's question and this brief. If the environment has no subagents, do the exploration yourself in the same order and say so.

> You are writing an architectural explanation for a senior engineer. Explore the codebase and write an explanation that a senior engineer unfamiliar with this area could read and walk away with a solid mental model. They should understand the architecture well enough to start working in it confidently. You have read-only access to the codebase.

## 2. Present

Present the explanation. Light edits for clarity or context from the conversation are fine. Do not substantially rewrite it.
