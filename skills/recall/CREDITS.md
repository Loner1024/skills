# Credits

Adapted from Lauren Tan's [recall](https://github.com/cursor/plugins/blob/b7b93c36be9bcc36a74db438e0fd385d660bc559/pstack/skills/recall/SKILL.md) and [session pickup playbook](https://github.com/cursor/plugins/blob/b7b93c36be9bcc36a74db438e0fd385d660bc559/pstack/skills/poteto-mode/playbooks/session-pickup.md) in `cursor/plugins`, revision `b7b93c36be9bcc36a74db438e0fd385d660bc559`.

This rewrite combines scoped history reconstruction with a concrete resume point. It replaces Cursor transcript paths and mandatory source-by-source fan-out with host discovery, Amp thread readers, and evidence-led lookups. It removes fixed status tags and model defaults, checks inherited claims when they affect the next action, and distinguishes read-only catch-up from an authorized continuation. Unlike upstream's manual-only recall, this version is model-invoked for a handoff or resumption whose context is missing. It skips history mining when the current conversation already contains the needed state.

The MIT notice is in [LICENSE](LICENSE).
