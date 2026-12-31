# UXPolish

**Research-checked UX and UI rules for Claude Code.** UXPolish makes Claude build screens that real users can finish:
clear buttons, honest totals, forms that don't punish mistakes, loading and empty states that make sense, and safe
confirmations. It also gives you a reviewer that reads your code and lists what a user would stumble on, with the
exact file, line and fix.

Built for people who build websites and apps with AI: freelancers, agencies, e-commerce teams and solo builders who
want the result to feel polished, not just work.

## What you get

| Part | What it does |
| --- | --- |
| **UX guidelines skill** | 259 rules Claude follows while it builds or edits UI: button hierarchy and labels, busy and disabled states, loading, empty and error states, forms and validation, confirmations and destructive actions, lists, tables and cards, prices and totals, product options, cart, delivery and checkout, navigation and search, colour and contrast, spacing, motion, microcopy, right-to-left (RTL) languages, touch targets and mobile. It loads automatically when a task is about UI. |
| **19 reference chapters** | Each rule, its research verdict (checked against NN/g, Baymard, WCAG 2.2, GOV UK, Apple, Material…), its exceptions and how to check it. The shop, totals, form, validation and choice chapters also say how to apply it. |
| **`ux-review` command** | A read-only review of a screen, a component, a buying flow or your current changes, using the `ux-reviewer` agent. It reports each finding with a rule id, `file:line`, what the user experiences, the fix and who should decide. |
| **`ux-polish` command** | Improves an existing component or shop at the level you pick: `light`, `balanced` (the default) or `redesign`. It keeps your brand and never invents prices, taxes, stock, reviews, shipping or payment outcomes. |
| **`checkout-ux` command** | Reviews or improves only the cart and checkout: guest checkout, delivery choice, the order total, payment errors and the confirmation. It reviews unless you ask it to improve. |

## Use

- **While building:** just work as usual. When a task touches UI (a form, a list, a dialog, a checkout, button text),
  Claude loads the rules and follows them.
- **To review:** use the `ux-review` command with a folder, screen or flow after it, or with nothing after it to
  review the files you changed. It never edits anything.
- **To polish:** use the `ux-polish` command, for example with `light` and the product page, or `redesign` and the
  checkout. Every level keeps working controls, navigation and the facts of your shop.
- **Every review and polish ends with a short report:** what was verified, which screens were covered and what was kept
  or lost. For shops it also says how the amount to pay was checked. Everyday UI work gets no fixed report, and shop
  checks stay out of screens that sell nothing.

It works best when Claude knows which design system or component library the project uses, so it can tell which
fixes belong in shared components.

Example prompts:

- "Build a checkout page for this cart."
- "Review the signup form for usability problems."
- "Polish the product page, balanced."
- "Check this dashboard for contrast and empty states."

## Your project's rules come first

UXPolish ranks **below** your project's own instructions and skills, your design
system and any approved design. It never fights decisions your team already made. Rules that start with **Prefer**
are suggestions, not defects.

## How the rules were checked

Most rules were checked against primary research (NN/g, Baymard, WCAG, GOV UK, Apple, Material…) and against a real
production codebase. Not every rule is equally proven, and a few (mostly design-process advice) are marked
`not checked` or `no source`. Each rule's **Research** line says how well it holds: `partial` or `contested` names
exactly which part is supported.

## Privacy and what it runs

UXPolish is plain text: four skills and one agent, all Markdown. It bundles no programs and makes no network calls. It
sends nothing anywhere. The review command and the reviewer agent only read and search your files; they never change
them. The polish command, and the checkout command when you ask it to improve, edit files only within the task you give
them, and never commit, deploy or add dependencies.

## Feedback

Found a rule that's wrong or missing? Open an issue in the GitHub repository.

## License

MIT. See the LICENSE file.
