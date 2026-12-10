# Credits

This personal coordination mode adapts the exit-condition loop from Lauren Tan's [autonomous run](https://github.com/cursor/plugins/blob/b7b93c36be9bcc36a74db438e0fd385d660bc559/pstack/skills/poteto-mode/playbooks/autonomous-run.md) and the resume-point discipline from [session pickup](https://github.com/cursor/plugins/blob/b7b93c36be9bcc36a74db438e0fd385d660bc559/pstack/skills/poteto-mode/playbooks/session-pickup.md), in `cursor/plugins` at `b7b93c36be9bcc36a74db438e0fd385d660bc559`.

It is not a port of the full `poteto-mode`. It omits Cursor `/loop`, automatic commits and side-fix PRs, mandatory agents, model defaults, principle loading, and a separate audit log. It uses the host's existing task record and permission rules, keeps each user-facing acceptance check distinct, and makes unsupported wake-up behavior explicit. The mode is opt-in and complements existing code-quality modes rather than replacing them. Private conversations informed the choice of coordination rules; no transcript excerpts or internal project identifiers are included.

The MIT notice for the adapted material is in [LICENSE](LICENSE).
