# Credits

`why` is Lauren Tan's `why` skill from [cursor/plugins](https://github.com/cursor/plugins), at
`pstack/skills/why/SKILL.md` (commit `0b46ec399d55f2829e88822998f53b84944837d3`).

The body of `SKILL.md` is byte-identical to upstream. Upstream cut `why` to one short file that
names no source: the investigators, the synthesizer, the model routing, the output format, and the
files under `references/` are gone. This repository follows that cut and deletes its copy of those
files.

The frontmatter drops `disable-model-invocation` so the skill can fire on its own trigger, and the
description is rewritten for model invocation with Chinese triggers; upstream writes it for user
invocation only.

MIT license and copyright notice in [LICENSE](LICENSE).
