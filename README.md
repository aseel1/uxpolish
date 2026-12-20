# UXPolish

![UXPolish: research-checked UX rules for Claude Code, with an example review of a checkout screen](assets/banner.png)

**Research-checked UX and UI rules for Claude Code.** UXPolish makes Claude build screens that real users can finish:
clear buttons, honest totals, forms that don't punish mistakes, loading and empty states that make sense, and safe
confirmations. It also gives you a reviewer that reads your code and lists what a user would stumble on, with the
exact file, line and fix.

Built for people who build websites and apps with AI: freelancers, agencies, e-commerce teams and solo builders who
want the result to feel polished, not just work.

## What you get

| Part | What it does |
| --- | --- |
| **UX guidelines skill** | About 240 rules Claude follows while it builds or edits UI: button hierarchy and labels, busy and disabled states, loading, empty and error states, success feedback and undo, forms and validation, confirmations and destructive actions, lists, tables, cards, prices and totals, checkout and multi-step flows, navigation and search, colour and contrast, spacing, motion, microcopy, right-to-left (RTL) languages, touch targets and mobile. It loads automatically when a task is about UI. |
| **19 reference chapters** | Each rule's reasoning, a research verdict with sources (NN/g, Baymard, WCAG 2.2, GOV.UK, Apple, Material…), its exceptions, and how to check it. |
| **`ux-reviewer` agent** | A read-only usability reviewer. It reports each finding with a rule id, `file:line`, what the user experiences, the fix, and whether it belongs in this screen or in your shared components. |
| **`/uxpolish:ux-review` command** | Runs the reviewer on a screen, a folder, or your current changes. |

## Install

In Claude Code, run:

```
/plugin marketplace add aseel1/uxpolish
/plugin install uxpolish@uxpolish
```

Or from your terminal:

```
claude plugin marketplace add aseel1/uxpolish
claude plugin install uxpolish@uxpolish
```

Start a new Claude Code session afterwards. To get updates later, run `claude plugin update uxpolish@uxpolish`.

## Use

- **While building:** just work as usual. When a task touches UI (a form, a list, a dialog, a checkout, button text),
  Claude loads the rules and follows them.
- **To review a screen:** `/uxpolish:ux-review src/app/checkout`, or `/uxpolish:ux-review` with nothing after it to
  review the files you changed. You can also ask: "use the ux-reviewer agent on the settings page".
- **To see why a rule exists:** look up its id (for example `SAF-01`) in the matching chapter under
  `skills/ux-guidelines/references/`.

Tip: in a new project, first tell Claude which design system or component library you use, so it knows which fixes
belong in shared components.

Example prompts:

- "Build a checkout page for this cart."
- "Review the signup form for usability problems."
- "Our delete button has no confirmation. Fix it the right way."
- "Check this dashboard for contrast and empty states."

## Your project's rules come first

UXPolish ranks **below** your project's own instructions (`CLAUDE.md`, `AGENTS.md`, your own skills), your design
system and any approved design. It never fights decisions your team already made. Rules that start with **Prefer**
are suggestions, not defects.

## How the rules were checked

Most rules were checked against primary research (NN/g, Baymard, WCAG, GOV.UK, Apple, Material…) and against a real
production codebase. Not every rule is equally proven, and a few (mostly design-process advice) are marked
`not checked` or `no source`. Each rule's **Research** line says how well it holds: `partial` or `contested` names
exactly which part is supported.

## Privacy and what it runs

UXPolish is plain text: one skill, one agent and one command, all Markdown. It has no hooks, no MCP servers, no
scripts and no network calls. It sends nothing anywhere. The reviewer agent only reads your files and runs read-only
`git` commands to list changed files; it never edits, builds or installs anything.

## Install without the plugin system

Copy the folders by hand instead:

| Where | Copy | Effect |
| --- | --- | --- |
| `~/.claude/skills/ux-guidelines/` | the `skills/ux-guidelines` folder | the rules in every project on this machine |
| `~/.claude/agents/` | `agents/ux-reviewer.md` | the reviewer agent everywhere |
| `<project>/.claude/skills/ux-guidelines/` | the `skills/ux-guidelines` folder | only that project (commit it to share with your team) |

## Feedback

Found a rule that's wrong or missing? [Open an issue](https://github.com/aseel1/uxpolish/issues).

## License

MIT. See [LICENSE](LICENSE).
