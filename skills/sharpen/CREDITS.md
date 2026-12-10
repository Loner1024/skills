# Credits

`sharpen` is Lauren Tan's `sharpen` skill from [cursor/plugins](https://github.com/cursor/plugins),
at `pstack/skills/sharpen/SKILL.md` (commit `0b46ec399d55f2829e88822998f53b84944837d3`).

The body of `SKILL.md` is byte-identical to upstream. This sync takes upstream's new last line: the
rewritten prompt asks the agent to prototype any choice an experiment can settle, recommend an
option from what it observed, and leave product or preference choices to the user.

The frontmatter keeps `disable-model-invocation` because this is a typed command (`/sharpen`), and
the description is expanded from one line to name the four questions it asks. Upstream writes the
description for user invocation too.

MIT license and copyright notice in [LICENSE](LICENSE).
