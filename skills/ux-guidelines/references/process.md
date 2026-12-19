# Design process & case studies

Part of the ux-guidelines skill · rule prefix `PRC` · each rule's Research line says how well published research backs it.

This chapter covers how a screen gets designed and checked rather than how it looks: what to design first, which paths and content to test before shipping, where a behaviour is specified, how small the visual system stays, and how design disputes are settled. No external research check was run for these rules, so each Research line reads not checked unless a related rule in another chapter was checked.

## Summary

| ID | Rule | Research |
| --- | --- | --- |
| PRC-01 | Design the commit path first, with its success and failure outcomes | not checked |
| PRC-02 | Walk the unhappy path of every gate before shipping it | not checked |
| PRC-03 | Specify loading-state timing next to the state (see FBK-03) | not checked |
| PRC-04 | One shared block per job, never a variant per screen | not checked |
| PRC-05 | Stress-check with worst-case content before shipping | not checked |
| PRC-06 | Walk the whole flow in the running product with realistic data and timing | not checked |
| PRC-07 | A tidier screen is not better if it removes needed context | not checked |
| PRC-08 | Keep the visual system small and apply it everywhere | not checked |
| PRC-09 | Sketch alternatives where nothing decides; record the choice | not checked |
| PRC-10 | Spend polish where use is most frequent | not checked |
| PRC-11 | Anchor a new module with its purpose and two or three goals | not checked |
| PRC-12 | Settle structure in neutral boxes before colour | not checked |
| PRC-13 | Audit how something is presented before rebuilding it | not checked |
| PRC-14 | Settle design disputes with observed behaviour, one change at a time | not checked |
| PRC-15 | When teaching a skill, have people practise on realistic artefacts | not checked |

## Rules

### PRC-01 · Design the commit path first, with both of its outcomes

- **Rule:** When designing a new flow, document screen or form, build the main entry, its validation feedback and the commit action (Save, Pay, Submit) before the secondary parts. Plan the commit's two outcomes in the same pass: forward to a confirmation that names the result, or back to a usable button with the reason and a way on. The button's own pressed and busy states are ACT-05.
- **Why:** An outcome that was never planned shows up as a dead end: no confirmation after success, or a failure that leaves the user with no reason and no way on.
- **Research:** Not checked.
- **Exceptions:** None stated.
- **How to apply:** Give each commit action a short outcome table in the spec: on success, where the user lands and what it says; on a validation failure, which fields and which message; on a server failure, the message, the data kept and the retry. Let the shared form, footer or checkout component own that plumbing so each screen only supplies its texts. Report success only after the server confirms it (FBK-02), and keep a failure message the user must read until it is dismissed or fixed, not on a timer (FBK-06).
- **How to check:** Each commit action has a designed success state and a designed failure state. In the running product, force a failure (offline, a server error) and see the button restored, the input kept and a reason shown.

### PRC-02 · Walk the unhappy path of every gate before shipping it

- **Rule:** Before shipping a gate or required step (sign-in, verification, a required set of fields, an approval rule, a payment step), walk its failure branch end to end: wrong or missing input, the refusal message, recovery (reset, resend), waiting, session expiry and leaving halfway. The happy path alone does not show what the gate costs.
- **Why:** The happy path hides the cost. People give up in the failure branch (forgotten credentials, a reset email, a countdown) and often never come back.
- **Research:** Not checked for this rule.
- **Exceptions:** None stated. Whether the gate should exist at all is FLW-05 (and COM-12 for checkout).
- **How to apply:** Add an unhappy-path walk to the review checklist for every gate. Each refusal names what is missing and where to fix it; input survives a failed submit and a re-login; leaving halfway asks before discarding entered data (SAF-03). Fix gaps that a shared component owns (session expiry, the unsaved-changes question) in that component, not on one screen.
- **How to check:** For each gate, the reviewer can list its failure branches and has seen each one in the running product; in code, every refusal path shows a message that says why before it stops.

### PRC-03 · Specify loading-state timing next to the state - see FBK-03

- Write loading timing (show-after delay, minimum display time, what stays visible meanwhile) as explicit values beside the loading state in the spec or the shared component, so developers do not guess; the values and their reasoning are FBK-03's. A good place is an annotation pinned to the loading frame in the design file, marked ready for development.

### PRC-04 · One shared block per job, never a variant per screen

- **Rule:** When the same kind of block appears on many comparable screens (a summary, an empty state, a dialog footer, a status line, a totals panel), build it once as a shared component and use it everywhere, varying only its content.
- **Why:** A consistent pattern is learned once and recognised everywhere, and a fix in one place reaches every screen.
- **Research:** Not checked.
- **Exceptions:** None stated. A genuinely different job deserves its own component.
- **How to apply:** Before building a block, search the design system and the codebase for one that already does the job. If none exists, add it to the shared library rather than making a local copy, and replace local copies when you next touch those screens.
- **How to check:** No new screen defines its own version of a block the library already has (empty state, dialog footer, totals panel); searching the styles and components finds no near-duplicate of a shared block.

### PRC-05 · Stress-check with worst-case content before shipping

- **Rule:** Before shipping a component, try it with the hardest content it will meet, not the friendly demo sample: the longest label in every supported language, the largest value, an empty value, the brightest or busiest image behind text, and the narrowest width combined with the largest amount. The width, zoom and text-size thresholds are MOB-08; sizing a label for the longest locale is WRD-06.
- **Why:** Truncation conflicts and clipping appear only at the narrow width with worst-case content.
- **Research:** Not checked here. The width and text-size thresholds are checked under MOB-08 (supported).
- **Exceptions:** None stated. The fix for text on photos (a scrim) is CLR-12.
- **How to apply:** Keep worst-case fixtures next to each shared component (the longest strings per language, maximum values, empty optional fields, a bright image) and render them in the component catalogue and in visual tests. Review with them, not with placeholder text.
- **How to check:** A component's stories or fixtures include worst-case content, and screenshots with it show nothing clipped, overlapping or unreadable.

### PRC-06 · Walk the whole flow in the running product, with realistic data and timing

- **Rule:** Before calling a flow done, click through all of it and look at the screens with realistic content. A clickable prototype finds gaps between screens; timing and data behaviour need the running product against a real or realistic backend, including one slow and one failing request. Prototype delays, mock data and usage numbers do not stand in for that.
- **Why:** Gaps between screens appear only when the flow is clicked through. Looking at the actual content can find a cause that a metrics dashboard does not: the Airbnb founders found theirs in the listings.
- **Research:** Not checked. The Airbnb story is corrected under COM-08 (company weekly revenue, listings reshot by the founders).
- **Exceptions:** None stated.
- **How to apply:** Walk the first load, create, edit, view, delete, the commit, cancel, a throttled slow request and a forced failing request, with realistic data volumes and text rather than a mock loader. Where an approved design exists, compare the running screens with it crop by crop. The content and width checks are PRC-05 and MOB-08.
- **How to check:** Judgement: the reviewer has run the whole flow with realistic data, with throttling and with a forced error.

### PRC-07 · A tidier screen is not better if it removes the context people need

- **Rule:** Do not judge a layout or navigation choice by how clean it looks. Check that it still gives people what they need to decide and act: visible destinations, comparison values, captions, labels on icons. Prefer the version that measurably helps the task over the one with fewer elements.
- **Why:** The cleaner, fewer-elements version often loses: hidden tabs are forgotten because what is out of sight is out of mind, and a lone price gives no reference to judge it by.
- **Research:** Not checked here. Reference prices are checked under COM-11 and TOT-07 (supported).
- **Exceptions:** This is not an argument for clutter. Hidden menus remain right for rarely used items, and a reference value must be real (COM-11).
- **How to apply:** In design reviews, list what a simplification removes (captions, comparison values, visible actions, text on icon buttons) and keep each one unless it is shown to be unused. Prefer a measure (task time, error rate, findability) to taste.
- **How to check:** Judgement: compare the before and after versions for removed captions, comparison values and labelled actions.

### PRC-08 · Keep the visual system small and apply it everywhere

- **Rule:** Work from a small named system: few colours (at most one accent, a dark and a light neutral, a few status colours), one or two typefaces with fixed roles (optionally a monospaced or tabular cut for figures), and a handful of reusable components, all defined as tokens. Apply it on every screen; never pick a colour, font or size for one screen.
- **Why:** A small system keeps every screen consistent, and a single accent then always means something (the primary action, the current item, the key number).
- **Research:** Not checked.
- **Exceptions:** None stated. Good small systems vary in detail (no accent in one, two typefaces in another), so the counts are a range, not a law.
- **How to apply:** In a new product, define colour, type, spacing and radius tokens up front. In an existing product, the design system is the palette: use its tokens, and when something is missing (a warning colour, a step in the type scale), add it to the system rather than writing a literal on one screen. Use tabular figures for numbers that change or are compared (NUM-02).
- **How to check:** Screen-level styles contain no raw colour values, font families or font sizes; every value comes from a token.

### PRC-09 · Compare alternatives only where nothing decides; record the choice

- **Rule:** Where the interaction model is genuinely open, sketch at least three alternatives cheaply, judge each against the problem, and write down why one was chosen and the others rejected, before building detailed screens. Where an approved design, an established product pattern or the platform convention already decides, follow it instead.
- **Why:** Divergence is cheap on paper and expensive in code. Comparing early exposes trade-offs, such as too many choices, or a path that is clear but slow.
- **Research:** Not checked.
- **Exceptions:** A decided design or pattern (see the precedence order in the skill). An agent working in someone else's product lays out the options with their trade-offs and lets the owner choose, rather than picking silently.
- **How to apply:** Record the decision where the team records decisions (a design doc, a decision record, the pull-request description), with the rejected options and why.
- **How to check:** For a new interaction model, the spec or pull request names the alternatives considered and the reason for the choice.

### PRC-10 · Spend polish where use is most frequent

- **Rule:** Decide how much refinement a detail deserves by how often it is used. Polish the most-used surfaces and the main path (first load, the core task, the commit) before rare branches, and prefer a fix in a shared component used on many screens to polishing one rare screen.
- **Why:** Small details multiplied by very many interactions become large.
- **Research:** Not checked.
- **Exceptions:** None stated. A rare path with high stakes (account recovery, a failed payment, deleting data) deserves care whatever its frequency (inference).
- **How to apply:** Rank surfaces by use from analytics, support tickets or observation, and work down that list; raise shared-component fixes first.
- **How to check:** Judgement: the work queue is ordered by frequency and stakes, not by which screen was touched last.

### PRC-11 · Anchor a new module with its purpose and two or three goals

- **Rule:** Before designing a new module, write its purpose in one sentence and two or three user-facing goals, then check every screen against them.
- **Why:** A stated purpose is a scope anchor that later decisions are tested against, so every stage keeps serving the same outcome.
- **Research:** Not checked.
- **Exceptions:** A screen that replaces an existing one inherits its purpose; write it down if it is not recorded anywhere.
- **How to apply:** Put the purpose and the goals at the top of the spec or the pull-request description. Phrase goals as outcomes a user can verify (the total matches the receipt; an order is found in under a minute), and use them when weighing alternatives (PRC-09).
- **How to check:** A new module's spec opens with its purpose and two or three goals, and review comments refer to them.

### PRC-12 · Settle structure in neutral boxes before colour

- **Rule:** Decide the layout (which sections, in what order, what goes first, where the primary action sits) in plain grey boxes before applying colour or imagery.
- **Why:** The reason is inferred: settling structure first keeps colour from hiding layout problems.
- **Research:** Not checked.
- **Exceptions:** None stated. In a product with a fixed design system the colours are already decided, so the work is structure only.
- **How to apply:** Review wireframes for content order, grouping and the primary action before visual design starts; when reviewing a finished mockup, judge its structure first and its appearance second.
- **How to check:** Judgement.

### PRC-13 · Audit how something is presented before rebuilding it

- **Rule:** When a feature is under-used or underperforms, check its presentation against objective criteria first (its label, its image quality, its placement and discoverability, its empty state, whether it responds at all) before reworking the feature itself.
- **Why:** A presentation defect can look like a demand problem. In the anecdote, the homes were fine and the photos were not.
- **Research:** Not checked.
- **Exceptions:** None stated.
- **How to apply:** Run a short presentation audit: the label in users' words (WRD-03), the image quality (COM-08), the position in the navigation, the empty state (STA-05), and whether the action works at all (STA-03). Only then propose reworking the feature.
- **How to check:** Judgement: a proposal to rebuild an under-used feature includes the presentation audit.

### PRC-14 · Settle design disputes with observed behaviour, one change at a time

- **Rule:** When the team disagrees about a detail that affects a key action, or an idea seems obviously better (more, faster, cleaner), check it against how real users behave instead of debating it. Where there is enough traffic and an outcome metric, run a controlled test; where there is not, default to the conventional option and watch a few real users do the task. When comparing variants, change one thing at a time so the difference can be attributed.
- **Why:** Data settles what opinion cannot. Intuitive wins can lose when measured: Etsy's infinite scroll reduced clicks and purchases. Changing a single variable is what makes an effect attributable.
- **Research:** Not checked.
- **Exceptions:** A controlled test needs traffic and an outcome metric; low-traffic and internal products fall back to the conventional option plus observation.
- **How to apply:** Define the metric before the test and change one element per variant. For a small user base, watch two or three real users do the task (time to find a record, wrong clicks) instead. Compare mockups that differ in one element only.
- **How to check:** Judgement: a decision on a contested detail cites a test result, an observation or the convention, not taste.

### PRC-15 · When teaching a skill, practise on realistic artefacts

- **Rule:** When a product teaches a skill (onboarding, a tutorial, a course), have people act on a realistic artefact - spot the problem, make the change, use the real control - instead of answering abstract questions about rules.
- **Why:** Memorised rules are rarely applied; practising on the kind of screen people will meet tomorrow transfers better (a design judgement).
- **Research:** Not checked; opinion only.
- **Exceptions:** Reference material that people look up rather than learn. A quick knowledge check after the practice is fine.
- **How to apply:** Build tutorial and onboarding steps on the product's real interface, or a faithful replica with realistic data; ask the learner to act, and give feedback on that action.
- **How to check:** Each lesson or onboarding step asks the user to act on a realistic screen or object, not to recall a rule.

## Tensions between approaches

- **Explore alternatives against follow the decided design (PRC-09).** Common advice tells the designer to diverge on paper and pick. When an approved design, an established pattern or the platform convention already fixes the choice, divergence wastes effort. Deciding condition: diverge only where nothing decides, and then the owner of the product picks.
- **A prototype walk against the running product (PRC-06).** Walking a clickable prototype is a good check before the design is judged, but a fixed prototype delay hides real timing behaviour. Deciding condition: a prototype finds gaps between screens; timing and data behaviour need the running product.
- **Measure against convention (PRC-07, PRC-14).** Navigation and pricing experience says not to trust intuition and to measure; the famous link-colour test shows that measurement needs scale. Deciding condition: where there is no traffic to measure, fall back to the conventional option and direct observation, never to it-looks-cleaner.
- **How small is small (PRC-08).** Small systems differ in details. The lesson that survives is that the system stays small and is applied everywhere.

## Open questions a team should decide

- What is the stress-check matrix (widths, zoom and text sizes, languages, one slow and one failing request), and is it part of the definition of done (PRC-05, PRC-06, MOB-08)?
- Where are a module's purpose and goals, and the alternatives considered, recorded: a design doc, a decision record or the pull-request template (PRC-09, PRC-11)?
- Who owns shared blocks, and how are near-duplicates found and consolidated (PRC-04)?
- Does the product have the traffic and the metrics for controlled tests, or will contested details be settled by observation sessions (PRC-14)?
- Which loading-timing values does the shared loading state adopt (PRC-03, FBK-03)?
- Which surfaces count as most frequent, and from which data (PRC-10)?
