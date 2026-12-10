# Credits

`how` is Lauren Tan's `how` skill from [cursor/plugins](https://github.com/cursor/plugins), at
`pstack/skills/how/SKILL.md` (commit `0b46ec399d55f2829e88822998f53b84944837d3`).

The body of `SKILL.md` is upstream's except one paragraph: Cursor's `Task`/`readonly` setup and the
per-role model lines are replaced with portable subagent guidance, including what to do when the
environment has no subagents. Upstream cut `how` to one file, so the two reference prompts are
deleted with this sync.

The frontmatter drops `disable-model-invocation` so the skill can fire on its own trigger, and the
description is rewritten for model invocation with Chinese triggers; upstream writes it for user
invocation only.

MIT license and copyright notice in [LICENSE](LICENSE).
