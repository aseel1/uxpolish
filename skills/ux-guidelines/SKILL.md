---
name: ux-guidelines
description: "Research-backed UX and UI rules for designing, building and reviewing screens in any web or mobile product: button hierarchy, order and labels, busy and disabled states, loading, empty, no-result and error states, success feedback and undo, forms, labels, placeholders, defaults and validation, confirmations and destructive actions, lists, tables, cards, numbers, prices and totals, multi-step flows and checkout, navigation and search, color, contrast, spacing and hierarchy, motion, microcopy, RTL and localization, touch targets, and e-commerce patterns. Use when designing, building or reviewing a screen, form, list, dialog, checkout or flow, when wording UI text, or when asked to review UX or usability."
---

# UX Guidelines

What a screen should show, say and do. Most rules were checked against research (Nielsen Norman Group, Baymard,
WCAG 2.2, GOV.UK, Apple, Material), a few are marked not checked, and all are written to be framework-neutral. The id after a rule (for example
[ACT-05][ACT]) links to its reference chapter: the reasoning, the research verdict with sources, the exceptions, and
how to check it.

## Precedence — this skill comes last

Use it **together with** the project's own rules, not instead of them. When a rule here disagrees with a higher rung,
the higher rung wins:

1. The project's instructions (`CLAUDE.md`, `AGENTS.md`, its own skills) and its lint, hook and test rules.
2. Its design system or component library: what the shared components already do (dialogs, buttons, tables,
   toasts, form fields) is decided there.
3. An approved design or mockup, and the product's established wording and flows. A departure needs the owner's OK.
4. The platform's conventions when building native (Apple Human Interface Guidelines, Material Design).
5. This skill.

- **Scope:** new work, and the parts of a screen you are changing. Existing screens are not reworked unless asked; a
  review reports what it finds, and fixing it is a separate decision.
- **Build it once:** when a rule needs a change to a shared component (a loading state, an empty state, a field
  marker, a dialog option), make it in the design system or component library, not by hand on one screen, and say so
  if you cannot.
- **Notation:** lines marked with a check or a cross can be verified by reading the code or the running UI. Lines that
  start with **Prefer** are judgement: weigh them, they are not defects.

## Buttons and actions

- ✅ One primary (filled, accent) button per group or view; the others are secondary or text. A destructive confirm
  takes the danger style instead of the primary. [ACT-01][ACT]
- ✅ In a dialog, form footer or button row, use one order everywhere: commonly the back-out first and the commit last
  at the end edge (mirrored in RTL), unless the platform or design system fixes another. [ACT-02][ACT]
- ✅ The way out is a real labelled button next to the primary, not only a corner X or a tiny link. When leaving is
  what the user came to do (cancel a subscription, cancel a document), it gets equal weight. [ACT-03][ACT]
  [SAF-06][SAF]
- ❌ A destructive or costly action (delete, cancel, refund, revert) never looks like the primary: danger style, lower
  emphasis, set apart, and a label that says what it does. [ACT-04][ACT]
- ✅ A button that starts a request shows a pressed and a busy state, disables itself and ignores repeat clicks until
  the request returns; then it moves on, or restores itself with a message that says what went wrong and how to fix
  it. [ACT-05][ACT] [FBK-02][FBK]
- ❌ A submit button is not disabled just because the form is incomplete: keep it enabled, validate on press, and
  point to what is missing. Disable only while busy, or when the missing input is visible and obvious (nothing
  selected). [ACT-06][ACT]
- ✅ Every action is a real button or link (not a clickable `div`), with visible hover, pressed and focus states, and
  every icon-only control has an accessible name and a tooltip; the main action carries text. [ACT-16][ACT]
  [ACT-08][ACT]
- ❌ A button label is never cut with an ellipsis: let it wrap or stack full width, and test the longest translation.
  [ACT-12][ACT] [WRD-06][WRD]
- **Prefer** labels that name the outcome (verb plus object: "Save invoice", "Cancel ride") over OK, Submit, Yes or No.
  [ACT-07][ACT]
- **Prefer** few visible actions, the rest in an overflow menu, one entry per action per scope; the row or card itself
  opens the record, with per-row buttons kept light. [ACT-11][ACT] [ACT-09][ACT]
- **Prefer** the frequent main action within thumb reach on phones (bottom of the screen), with rare actions in menus.
  [ACT-13][ACT] [MOB-05][MOB]
- **Prefer** two equal buttons when both choices are legitimate (print now or later), not a big button and a tiny link.
  [ACT-15][ACT]

## Loading, empty, error and success

- ✅ Success is reported only after the server has confirmed it, and the message names what happened and to which record
  (the number, the amount), not a generic "Success". [FBK-01][FBK] [FBK-02][FBK]
- ✅ After an add, confirm in place (the new item visible, the count or total updated) and keep the user where they
  were; do not jump to another page after every add. A cart or panel that slides in and stays open beats both a
  redirect and a toast that vanishes. [FBK-07][FBK] [FBK-06][FBK]
- ❌ A message the user must read or act on (an error, a warning, a result) never disappears on a timer, and nothing
  the user must read auto-rotates. A short toast is fine for low-stakes confirmations, and an undo snackbar shows its
  remaining time. [SRF-01][SRF] [FBK-06][FBK] [SAF-10][SAF]
- ✅ Loading: show no indicator for fast responses (around 300 ms), keep it at least around 500 ms once shown so it does
  not flash, and keep the old content on screen during a reload. [FBK-03][FBK]
- ✅ A skeleton only when the final layout is known in advance; a neutral spinner when the data decides the layout.
  Waits over about 10 seconds show progress or an estimate. [FBK-04][FBK] [FBK-10][FBK] [FBK-12][FBK]
- ✅ An empty list tells its cause apart: still loading, nothing exists yet, nothing matches the filters, or the request
  failed. Each gets its own text and remedy: nothing yet → one sentence on what will appear plus the action that adds
  it; no match → say the filters matched nothing and offer to clear them; failed → its own look and a retry.
  [STA-01][STA] [STA-02][STA] [STA-04][STA] [STA-05][STA]
- ❌ No offered action that does nothing or reproduces the same state (a retry of the same empty query, a button whose
  backend is missing): it either changes the outcome or tells the user why not. [STA-03][STA]
- ✅ A blocked action or step says why, what to do instead, and where; unavailable items stay visible with their status
  and, where possible, an alternative next to them. [STA-06][STA] [STA-07][STA]
- ✅ A multi-step flow ends on a success state that names the result and offers the likely next step, with one primary.
  [FBK-05][FBK]
- **Prefer** optimistic updates only for frequent, low-risk, reversible actions; money and irreversible actions wait
  for the server. [FBK-11][FBK]

## Forms and validation

- ✅ Every input has a visible label that stays while it is empty, focused, filled and invalid; a placeholder is never
  the label. [FRM-01][FRM]
- ❌ No instructions or format rules in placeholder text: they vanish while typing. Put them in helper text under the
  field, and keep any placeholder to a marked example. [FRM-03][FRM]
- ✅ Ask only for what the task needs: every optional field costs completions. Prefill what the system already knows,
  keep it editable, and leave a field empty rather than faking a default (no `0` in a required amount). [FRM-06][FRM]
  [FRM-04][FRM]
- ✅ Errors appear at the field that caused them, after the user leaves the field or submits, not on every keystroke;
  they clear as soon as the input is fixed. [VAL-01][VAL] [VAL-02][VAL]
- ✅ An error says what is wrong and what to do ("Enter your email"), in sentence case, with color plus an icon and text
  that needs no hover; no capitals, no shouting. [VAL-06][VAL] [VAL-08][VAL] [VAL-09][VAL]
- ✅ A failed submit keeps every value the user entered, and focus moves to the first problem. [VAL-03][VAL]
  [VAL-04][VAL]
- ✅ Up to about four mutually exclusive options are shown at once (radio buttons or segmented buttons), not hidden in a
  dropdown; long, data-driven lists use a dropdown or picker. Radio for one-of-many, checkbox for independent flags,
  never either/or checkboxes. [SEL-03][SEL] [SEL-04][SEL]
- ✅ A toggle applies instantly; a checkbox waits for the form's submit. [SEL-05][SEL]
- ✅ A required choice is never hidden in a collapsed section or a closed dropdown; a default is only the usual value,
  and a consequential default stays visible where the user commits. [VAL-05][VAL] [SEL-01][SEL]
- **Prefer** typing known dates into a masked field and a calendar for undecided dates and ranges; typing known amounts
  into a number field, with a slider only for exploring, paired with an exact field. [FRM-08][FRM] [FRM-10][FRM]
- **Prefer** one marking convention for the whole product, decided once in the shared field component: write
  "optional" in words on optional fields, and in longer forms mark the required ones too (marking only the optional
  fields suits short forms). [FRM-02][FRM]
- **Prefer**, in long forms, an error summary at the top that links to each field, in addition to the inline errors.
  [VAL-01][VAL]
- **Prefer** the selected count beside a bulk action, and a check digit tested only when the number is complete or the
  field is left. [SEL-02][SEL] [VAL-10][VAL]

## Confirmations and destructive actions

- ✅ Confirm only what cannot be undone or costs something real, and ask once per action; never chain "are you sure?"
  or retention screens. [SAF-05][SAF]
- ✅ For a reversible action, do it at once and offer undo instead of asking first. [SAF-09][SAF]
- ✅ A confirmation's title names the action and its object ("Delete 3 invoices?"); the body states the consequence with
  the real figure; the buttons are named by outcome, and the dismiss button never shares a word with the action
  ("Keep ride" / "Cancel ride", not "Cancel" / "OK"). [SAF-01][SAF] [SAF-02][SAF]
- ✅ Closing with unsaved changes asks only when something changed, with explicit choices: discard, keep editing, save.
  [SAF-03][SAF]
- ✅ A bulk destructive action repeats the exact number of records it will touch. [SAF-08][SAF]
- **Prefer** the destructive item last in a menu, set apart and marked by more than color; leaving or cancelling as easy
  as joining, worded neutrally (no confirmshaming). [SAF-04][SAF] [SAF-07][SAF] [WRD-01][WRD]

## Lists, numbers and totals

- ✅ Lists people search, compare or come back to use pages or a user-triggered "Load more", not endless auto-scroll
  (keep that for feeds), and always show position and total ("1-50 of 2,431"). [DAT-04][DAT] [DAT-05][DAT]
- ❌ An amount, balance or price is never truncated: the label beside it takes the ellipsis or wraps. Truncate an
  identifier in the middle (keep its unique end) and prose at the end. [NUM-01][NUM] [NUM-10][NUM] [NUM-06][NUM]
- ✅ Changing numbers and numeric columns use tabular (fixed-width) digits, and a numeric column keeps one consistent
  alignment so place values line up. [NUM-02][NUM] [NUM-03][NUM]
- ✅ An amount is the single string the platform's formatter produces: no hand-built currency symbol, no literal minus
  glued in front (in RTL it can land on the wrong side); amounts are never compact-abbreviated (K, M). [NUM-07][NUM]
  [NUM-08][NUM] [NUM-12][NUM]
- ✅ Amounts stay in the neutral text color and the sign carries the direction; color never carries meaning alone, and
  red/green is checked against the locale's convention. [NUM-08][NUM] [CLR-03][CLR] [CLR-05][CLR]
- ✅ The all-in total shows from the first screen where it is known and is the same figure everywhere (list, map,
  summary, pay button), read from one source; a breakdown visibly adds up to it. [TOT-01][TOT] [TOT-02][TOT]
  [TOT-09][TOT]
- ✅ When the user has to reach a target amount, show the remaining difference live, as its own number. [TOT-03][TOT]
- **Prefer** emphasis on the grand total only, the count and total kept beside the commit button, and a statement of
  what the figures include (tax, fees, period). [TOT-05][TOT] [TOT-04][TOT] [NUM-09][NUM]
- **Prefer** rows titled by what people remember (a name, a place) with ids secondary, one status per row shown only for
  exceptions, key facts first and the full detail one click away, and aggregates with their basis. [DAT-01][DAT]
  [DAT-03][DAT] [DAT-06][DAT] [DAT-07][DAT]
- **Prefer** bars for categories and lines for time series, bars starting at zero, and a headline figure that matches the
  chart. [DAT-10][DAT] [DAT-11][DAT]
- **Prefer** future events as dates, not durations ("ends 12 March", not "ends in 30 days"). [NUM-11][NUM]

## Multi-step flows and checkout

- ✅ A long task is split into a few named steps with the position shown in text ("Step 2 of 3: Delivery") and done /
  current / upcoming states that do not rely on color alone. [FLW-01][FLW] [FLW-06][FLW]
- ✅ The user can return to any finished step without losing input; a finished step collapses into a summary of the real
  values it holds. [FLW-02][FLW]
- ✅ Value comes before asking: no forced sign-up before the user gets what they came for (guest checkout, sign-up after
  the first success). [FLW-04][FLW] [FLW-05][FLW]
- **Prefer** the subject of the transaction (what is bought or recorded) visible at the top of the flow, one decision
  per step, and optional extras offered after success. [FLW-09][FLW] [FLW-07][FLW] [FLW-08][FLW]

## Navigation and search

- ✅ One entry point per job: no second search box or duplicate button that does the same thing. [NAV-01][NAV]
- ✅ Applied filters stay visible as removable chips with their values, also above an empty result, and results show
  right away without a configuration step first. [NAV-02][NAV] [NAV-09][NAV]
- **Prefer** visible navigation (tabs) for daily destinations and hidden menus only for rare ones; fewer choices per
  screen; the main job first and open; long lists grouped under short titles; a trailing arrow only on items that open
  another screen. [NAV-05][NAV] [NAV-04][NAV] [NAV-11][NAV] [NAV-12][NAV]

## Color, contrast, layout and motion

- ✅ Body text, including muted, helper, placeholder and empty-state text, reaches 4.5:1 contrast against its actual
  background; large text and UI parts 3:1. Measure it, in every theme. [CLR-01][CLR] [CLR-10][CLR]
- ✅ A filled button's label color is chosen by its contrast with the fill (dark text on light fills). [CLR-02][CLR]
- ✅ Text or icons over images you do not control get a scrim or an opaque backing. [CLR-12][CLR]
- ✅ Each color has one job: one accent for the primary action, the selected item and at most one key figure; links
  look like links; status color only on exceptions, as tinted badges. [CLR-06][CLR] [CLR-07][CLR] [CLR-09][CLR]
  [CLR-04][CLR] [CLR-08][CLR]
- ✅ Spacing inside a group is clearly smaller than between groups (about 4 against 16-24), with one gap value between
  siblings; no bordered box inside a card unless it means something; dividers only between sibling rows. [LAY-01][LAY]
  [LAY-05][LAY] [LAY-03][LAY] [LAY-11][LAY]
- ✅ At most about three text sizes per component, emphasis by weight before color or size, multi-line text start-aligned
  (logical start / end, so RTL mirrors), and space removed together with a removed element. [LAY-08][LAY]
  [LAY-07][LAY] [LAY-09][LAY] [LAY-12][LAY]
- ✅ A nested corner radius is the outer radius minus the padding; elevation grows by shadow offset and blur, not by a
  darker shadow; in dark themes higher layers get lighter surfaces; content behind a modal is dimmed. [SRF-09][SRF]
  [SRF-04][SRF] [SRF-03][SRF] [SRF-07][SRF]
- ✅ UI motion eases out on entry and lasts about 200-300 ms, list entrances stagger only the first screenful and play
  once, and every animation respects reduced motion and never delays the user. [SRF-06][SRF] [SRF-10][SRF]
  [SRF-02][SRF]
- **Prefer** a calm first screen: reference data never pushes the main content and action out of view; asymmetric
  glyphs (play, arrows) centred by eye, not by bounding box. [LAY-04][LAY] [SRF-12][SRF]

## Words and localization

- ✅ One name per thing across titles, menus and messages; statuses in plain words, not system terms; facts and figures
  instead of adjectives. [WRD-03][WRD] [WRD-04][WRD] [WRD-09][WRD]
- ✅ Every label fits the longest supported language in its tightest container (buttons, footers, menus). [WRD-06][WRD]
- ✅ In right-to-left text, identifiers that mix digits with Latin letters, `+`, `-` or `/` are isolated (`<bdi>`, or
  the Unicode isolates U+2068 … U+2069 in plain-text strings); platform-formatted dates and currency need none.
  [WRD-10][WRD]
- ✅ No English label in all capitals (acronyms aside). [WRD-12][WRD]
- **Prefer** stating the consequence once at a risky commit, in a sentence or two, and naming the rule a statement
  relies on. [WRD-08][WRD] [WRD-07][WRD]
- **Prefer**, in Hebrew products, gender-neutral forms for new text: "יש ל…" plus the infinitive in messages, a verbal
  noun on buttons ("שמירה", "הוספת תלמיד"), no masculine or slashed imperative. [WRD-02][WRD]

## Mobile and resilience

- ✅ Every tappable element has a 44 × 44 px touch area (made with padding, not a bigger icon), and neighbouring targets
  do not overlap. [MOB-02][MOB] [MOB-04][MOB]
- ✅ Text containers grow with their text (min-height and padding, no fixed height that clips), and zoom and text size
  are never locked. [MOB-03][MOB] [MOB-09][MOB]
- ✅ Number and date inputs bring up the right keypad (`inputmode`), and a horizontally scrolling strip lets its last
  visible item be cut at the end edge so it reads as scrollable. [MOB-07][MOB] [MOB-10][MOB]
- **Prefer** checking every new screen at 320-360 px, at 200% zoom, in the longest language, with the longest real name
  and the largest amount. [MOB-08][MOB] [PRC-05][PRC]

## E-commerce, booking and subscriptions

- ✅ Prices are honest: the all-in price from the first screen, never a mandatory fee revealed at checkout; a "was" price
  or saving only from a real prior price, with its basis. [COM-01][COM] [COM-11][COM] [TOT-01][TOT]
- ✅ Scarcity and ratings only when true, and critical reviews stay visible (a 4.7 average sells better than a perfect
  5.0). [COM-04][COM]
- ✅ Sold-out items stay visible with a clear status and alternatives, never a dead end. [STA-07][STA] [STA-06][STA]
- ✅ Checkout lets people buy as guests (an account is offered after the order) and asks only what it needs.
  [COM-12][COM] [FRM-06][FRM] [FLW-05][FLW]
- ✅ Plans are few and comparable, any automatic charge is stated and reminded before it happens, and cancelling is as
  short and as visible as subscribing. [COM-07][COM] [COM-13][COM]
- ✅ Adding to the cart is confirmed in place (a panel that stays, with the item, variant and price) without forcing a
  detour through upsells. [COM-09][COM] [FBK-07][FBK]
- **Prefer** the main image as the product (most of the card), the five facts people decide by first with the full spec
  table behind one labelled row, and a size or fit verdict instead of a raw chart. [COM-08][COM] [DAT-06][DAT]
- **Prefer** one still hero with real content over an auto-rotating banner, proof and reassurance beside the action
  they support, and sign-up asked after a first success, framed as keeping what the user made. [COM-03][COM]
  [COM-05][COM] [COM-06][COM]

## Before calling it done

- **Prefer** walking every gate's unhappy path (wrong input, refusal, recovery, leaving halfway), clicking through the
  whole flow with realistic data and one slow and one failing request, and building a repeated block once as a shared
  component instead of a copy per screen. [PRC-02][PRC] [PRC-06][PRC] [PRC-04][PRC]
- To review a screen, use the `ux-reviewer` agent or the `/ux-review` command.

[ACT]: references/actions.md
[FRM]: references/forms.md
[SEL]: references/selection.md
[VAL]: references/validation.md
[FBK]: references/feedback.md
[STA]: references/states.md
[SAF]: references/safety.md
[DAT]: references/data.md
[NUM]: references/numbers.md
[TOT]: references/totals.md
[FLW]: references/flows.md
[NAV]: references/navigation.md
[CLR]: references/color.md
[LAY]: references/layout.md
[SRF]: references/surfaces.md
[WRD]: references/words.md
[MOB]: references/mobile.md
[COM]: references/commerce.md
[PRC]: references/process.md
