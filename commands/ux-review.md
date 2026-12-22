---
description: Review a screen, component or flow for usability against the ux-guidelines skill (read-only)
argument-hint: "[path, screen or component — empty for the changed files]"
---

Review the following for usability, using the `ux-reviewer` agent and the `ux-guidelines` skill: the path, screen or component named after the command.

If nothing was named, find the files changed in the current work yourself and pass that list to the reviewer.

Follow the agent's rules: the project's own rules and design system rank above the skill; cite a rule id and a
`file:line` for every finding; mark each finding as `screen`, `shared` or `product`; treat **Prefer** lines as
suggestions; do not edit any file. End with the shared-component items, the open questions, and the runtime checks
still to do.
