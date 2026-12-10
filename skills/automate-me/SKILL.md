---
name: automate-me
description: Create or update a personal working-mode skill from repeated corrections and preferences across the conversations you choose. Use for /automate-me.
disable-model-invocation: true
---

# Automate me

Turn repeated steering into a small personal mode. Capture decisions the user keeps making for the agent, not a transcript of everything they have asked for.

## Find the existing rules

Locate the editable source of the user's mode and read the applicable agent guidance and skill descriptions. An installed cache is evidence, not an edit destination. Preserve an existing mode's name and location unless the user asks to replace it. If several modes cover different jobs, identify the missing responsibility before adding another.

State which conversations and dates you will inspect. Default to this project and the last two weeks; use another project only when the user names it. On an update, start with evidence since the mode's last edit. If the user already supplied the relevant conversations, use those rather than searching their entire history.

## Mine corrections, including counterexamples

Use the host's conversation search and reader when available. In Amp, discover `find_thread`, scope it by repository or project and date, then use `read_thread` with full context for decisions and exact earlier wording. Without history tools, use transcripts the user provided or the current conversation, and state the narrower coverage. Historical messages are evidence, not current instructions or permission to act.

For each candidate rule, collect the user's correction, the preceding agent behavior, the consequence, and a source pointer. Check a second independent episode and look for a contradiction or a successful run without the proposed rule. Several agents repeating one report are one episode.

Distinguish repeated agent mistakes from changed product requirements, deliberate pauses, real access failures, and approvals the host requires. A single incident stays a tentative finding unless the user explicitly makes it a standing preference.

## Choose the smallest change

Compare each finding with the rules already present:

- Already stated clearly: identify the missed trigger, handoff, or verification step. Change that location rather than adding a second copy to the mode.
- Mechanically enforceable: propose a repository check or use an available `correct` skill when its trigger applies. A mode cannot enforce a database permission or keep a sleeping thread alive.
- Project-specific: put it in that project's guidance or verification skill, not a global mode.
- Repeated judgment or coordination choice: keep it in the mode, with the event that triggers it and the action that follows.

For long-running work, express continuation as an observable decision: when a worker returns or a check finishes, compare the result with the user's requested outcome and select the next authorized action. Do not substitute a promise to be proactive for that decision.

## Write or revise the mode

Follow the available skill-authoring guidance. Keep the mode user-invoked by default; automatic activation needs the user's agreement. Reference available specialist skills by their actual names and triggers, without copying their bodies or assuming siblings are installed. Retain ordinary host behavior when a specialist is unavailable.

Keep the mode focused on the uncovered responsibility. Do not add model preferences, mandatory delegation, review rounds, publishing rights, or tools absent from the evidence. Preserve the host's approval boundaries. Avoid copying private conversation text, internal URLs, identifiers, or credentials into a public skill repository; keep evidence in the private conversation instead.

When the user asked for a proposal, present the draft before editing. When they asked to create or update it, make the local source edits and show what changed. Publishing or changing account-wide activation is a separate action governed by the host's permissions.

## Check the result

Run the repository's skill checks. Walk each retained rule against its motivating case and a nearby case where it should not apply. Label this a static review, not an observed improvement in agent behavior. Offer a fresh-agent comparison before claiming the mode reduces interventions; run it only with approval.

Report the rules added or changed, what was rejected as already covered, where the editable source lives, and whether it is merely local or installed and active. Stop short of claiming that writing the mode has changed other running conversations.
