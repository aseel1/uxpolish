# UXProof — a Claude Code plugin

Research-backed UX and UI rules for designing, building and reviewing screens in **any** web or mobile project.

| Part | What it does |
| --- | --- |
| `skills/ux-guidelines/SKILL.md` | The rules Claude follows while building or reviewing UI: buttons, states, forms, validation, confirmations, lists, numbers and totals, flows and checkout, navigation, color and layout, motion, wording, RTL, mobile, e-commerce. Loads automatically when the task is about UI. |
| `skills/ux-guidelines/references/` | One chapter per theme (19), with every rule's reasoning, an independent research verdict with sources (NN/g, Baymard, WCAG, Apple, Material…), exceptions and how to check it. |
| `agents/ux-reviewer.md` | A read-only reviewer agent: reports what a user would stumble on, with rule id, file and line, and the fix. |
| `commands/ux-review.md` | `/ux-review [path]` — runs the reviewer on a screen, or on your current changes. |

The rules rank **below** your project's own rules (`CLAUDE.md`, `AGENTS.md`, its skills), its design system and any
approved design, so the plugin never fights a project's decisions.

## Install (Claude Code)

In Claude Code, run these two commands:

```
/plugin marketplace add aseel1/uxproof
/plugin install uxproof@uxproof
```

Then restart Claude Code (or open a new session). Check with `/plugin` that `uxproof` is enabled.

To get a newer version later: `/plugin marketplace update uxproof`, then `/plugin update uxproof@uxproof`.

### Without the plugin system

Copy the folders by hand instead:

| Where | Copy | Effect |
| --- | --- | --- |
| `%USERPROFILE%\.claude\skills\ux-guidelines\` | the `skills/ux-guidelines` folder | the skill in every project on this machine |
| `%USERPROFILE%\.claude\agents\` | `agents/ux-reviewer.md` | the reviewer agent everywhere |
| `<project>\.claude\skills\ux-guidelines\` | the `skills/ux-guidelines` folder | only that project (commit it to share with the team) |

## Use

- **Building:** just work. When the task touches UI (a form, a list, a dialog, a checkout, button text), Claude loads
  the skill and follows it.
- **Reviewing:** `/ux-review src/app/checkout` — or `/ux-review` with no argument to review the changed files. Or ask:
  "use the ux-reviewer agent on the settings page".
- **Why a rule exists:** follow its id (for example `SAF-01`) to the chapter in `references/`.

A good first step in a new project: tell Claude the project's design system / component library, so it knows which
fixes belong in shared components (the reviewer marks those as `shared`).

## How the rules were checked

Most rules were checked against primary research (NN/g, Baymard, WCAG, GOV.UK, Apple, Material…) and against a real
production codebase. Not every rule is equally proven, and a few (mostly design-process advice) are marked
`not checked` or `no source`. Read a rule's **Research** line: `partial` or `contested` says exactly which part holds.

## License

MIT. See [LICENSE](LICENSE).
