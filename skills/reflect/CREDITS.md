# Credits

`reflect` is Lauren Tan's `reflect` skill from [cursor/plugins](https://github.com/cursor/plugins),
at `pstack/skills/reflect/SKILL.md` (commit `0b46ec399d55f2829e88822998f53b84944837d3`).

The body of `SKILL.md` is upstream's except the destination paragraph: Cursor's `plugins/cache/`,
`.cursor/skills/`, and `~/.cursor/skills/` paths are replaced with portable instructions that point
at the source directory and tell the user what to reinstall or sync.

Upstream cut `reflect` to one short file with no subagents. This sync takes that cut and drops the
longer rewrite that had absorbed the retired `retro` skill: the seven hunting places, the severity
ranking, and the routing table are no longer part of the skill.

The frontmatter keeps `disable-model-invocation` because upstream designs this as a typed command
(`/reflect`).

MIT license and copyright notice in [LICENSE](LICENSE).
