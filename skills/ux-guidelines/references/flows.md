# Multi-step flows & wizards

Part of the ux-guidelines skill · rule prefix `FLW` · each rule's Research line says how well published research backs it.

This chapter covers how a long task is cut into named steps, how the user sees where they are, which step comes first, how mistakes are fixed without starting over, how the user stays inside the flow, and what the top of the flow says about the thing being committed. It applies to checkouts, bookings, onboarding, sign-up and data-entry wizards alike; where a rule's form is an inference rather than an established pattern, it says so.

## Summary

| ID | Rule | Research |
| --- | --- | --- |
| FLW-01 | Show the step position in text and a done / current / upcoming state | partial |
| FLW-02 | Going back keeps input; finished steps collapse to live summaries that reopen them | supported |
| FLW-03 | Give every step a short noun title, shown with its marker | supported |
| FLW-04 | Put the step that delivers the goal before administrative or optional steps | partial |
| FLW-05 | Never gate the task on an unneeded prerequisite; keep the user inside the flow | partial |
| FLW-06 | Split content into steps by its structure; length is a secondary hint | partial |
| FLW-07 | One decision (or decision group) per step, with the title as its instruction | partial |
| FLW-08 | Offer optional commitments only after success, clearly marked optional | supported |
| FLW-09 | Show what is being committed at the top, including what is still missing | not checked |

## Rules

### FLW-01 · Show where the user is, in words and in state

- **Rule:** In a multi-step flow, show the position as text (step n of N, with the current step's name). Give every step one of three distinct states, done, current or upcoming, and expose each state in text or programmatically, not only through colour or an icon. Keep some position cue visible on every step and at every width, including when steps are collapsed. Put the forward action only on the current step. Draw a step as locked only when it truly cannot be opened yet.
- **Why:** The indicator orients the user: it shows how far they have come, how much remains and what the current step is called. That completion claim is contested by field data (see Research and Tensions), so the rule rests on orientation and accessibility, not on completion rates.
- **Research:** Partial - [W3C WAI: Multi-page Forms](https://www.w3.org/WAI/tutorials/forms/multi-page/); [NN/g: Wizards: Definition and Design Recommendations (2017)](https://www.nngroup.com/articles/wizards/); [GOV.UK Design System: Question pages](https://design-system.service.gov.uk/patterns/question-pages). The form of the indicator holds. WAI puts step n of N with its name in the page title and the main heading, marks the step list with visually hidden completed / current text and links completed steps. NN/g says to show all steps, highlight the current one and say how many there are. Baymard says the indicator must map one-to-one onto the real steps. The completion argument does not hold: GOV.UK's Carer's Allowance removed its progress indicators with no difference to completion ([Jarrett 2015](https://userresearch.blog.gov.uk/2015/08/13/no-more-accordions-how-to-choose-a-form-structure/)), and a 2013 meta-analysis of 32 experiments found that constant indicators did not significantly reduce breakoff. Relevant criteria: WCAG 1.3.1 and 1.4.1 (A) for states shown in more than colour, 2.1.1 and 4.1.2 (A) for clickable step markers, 1.4.11 (AA) for the outline of an upcoming marker, 1.4.10 Reflow (AA) for narrow screens, and 2.4.8 Location (AAA). For RTL, Wikimedia Codex says to mirror step sequences so they follow the reading direction. GOV.UK shows n of N only when N is reliable; a flow whose length depends on answers should not promise a number.
- **Exceptions:** A locked state applies only where a step really depends on earlier input. Where later steps can be opened freely, draw them as upcoming, not locked.
- **How to apply:**
  - Build the counter, the three states and a compact narrow-screen indicator into the shared stepper component, so every flow gets them at once. Screens do not add their own counters or progress bars.
  - Expose the states as text: visually hidden labels, and `aria-current="step"` on the current step.
  - Make clickable step markers real buttons with keyboard access.
  - In RTL locales, a horizontal indicator puts step 1 at the inline start (the right), uses logical properties only, and mirrors any directional arrow or chevron.
  - Do not prefix step titles with their number when the indicator already shows it; the number would appear twice.
- **How to check:** In code, the indicator lives in one shared component; the current step carries `aria-current="step"`; step markers are buttons; no step title starts with a step number. In the running UI, move through the flow at desktop and phone widths: the position text and the three states are always visible; a screen reader announces the step and its state; in an RTL locale the sequence runs right to left.

### FLW-02 · Going back never costs the user their input

- **Rule:** Let the user return to any finished step from the progress indicator or the step itself, with everything they entered still there. When a step is finished, collapse it into a short read-only summary of its key values, bound to what was actually chosen (never a static label), with a clear way to reopen it for editing, instead of leaving the step's editable fields on screen. On a final review, each summary item leads back to the step it came from.
- **Why:** Fixing an earlier mistake should not feel like starting over or scrolling back through the whole form. Showing the current value on a collapsed item saves opening it just to check.
- **Research:** Supported - [Baymard: Always Collapse Completed Accordion Checkout Steps into Summaries (2023)](https://baymard.com/research-articles/accordion-checkout-usability); [W3C WAI: Multi-page Forms](https://www.w3.org/WAI/tutorials/forms/multi-page/); [W3C: Understanding SC 3.3.7 Redundant Entry](https://www.w3.org/WAI/WCAG22/Understanding/redundant-entry.html). Baymard found that a completed step showing only its header forced users to reopen it to check it, which led to errors and abandonment; summaries fixed this and also strengthened the sense of progress. WAI links completed steps and keeps the current step's data. GOV.UK says Back must return users to a page in the state they last saw it. For orders, payments and other financial submissions, WCAG 3.3.4 Error Prevention (Legal, Financial, Data) (AA) wants the submission to be reviewable and confirmable before it is final, and collapsed summaries before the final submit are one way to meet it. Baymard also warns that on a single-URL flow the browser Back button can throw users out of the flow and lose their work.
- **Exceptions:** In a read-only view of a finished record, summaries have nothing to edit.
- **How to apply:**
  - Keep each step's state alive when it collapses: hide the step's content rather than destroying and recreating it, and keep its values in state that survives navigation between steps.
  - Have every step that can collapse provide a summary of the values a reader needs to recognise it (payer or customer, method, total, number of items), bound to the step's data.
  - Give the summary an explicit edit affordance: an Edit link, or a clickable header announced as a button.
  - Prefer collapsed summaries over a separate hand-built review list; where a final review step exists, link each item back to its step.
  - Make the browser Back button move between steps (one history entry per step) or warn before it leaves the flow (SAF-03).
- **How to check:** In code, steps are hidden rather than destroyed on collapse; each collapsible step returns at least one summary value read from its data. In the running UI, fill step 1, move on, reopen step 1: everything is still there; collapse a step and read its summary: it shows the actual values; press the browser Back button mid-flow: no work is lost.

### FLW-03 · Name every step with a short noun

- **Rule:** Give each step a short, plain title that says what the step asks for (Contact, Delivery, Payment), and show it with the step's marker as well as on the step itself, so the user can see what is coming and not only its number. Mark optional steps as optional.
- **Why:** A number alone does not tell the user what the next step will ask for. A name lets them predict the work that remains.
- **Research:** Supported - [NN/g: Wizards: Definition and Design Recommendations (2017)](https://www.nngroup.com/articles/wizards/); [W3C WAI: Multi-page Forms](https://www.w3.org/WAI/tutorials/forms/multi-page/); [Material Design (M1): Steppers](https://m1.material.io/components/steppers.html). NN/g asks for short, descriptive step labels that say what the user will do next. WAI's example uses short noun names paired with the position, and Baymard's examples use nouns such as Contact and Delivery. No source requires a noun specifically rather than a verb phrase; that part is house style. Material marks optional steps as optional. WCAG 2.4.6 Headings and Labels (AA) requires the title to describe the step's purpose.
- **Exceptions:** When users already know an established name for a step (from a paper form, a regulation or an earlier version of the product), keeping that name can matter more than brevity (inference).
- **How to apply:**
  - Prefer a noun phrase of about one to three words that names what the step asks for; do not repeat the name of the whole flow in each step.
  - Do not prefix the title with its step number (FLW-01).
  - Keep translated titles short enough to share a collapsed header with the step's summary, and check the longest locale.
  - Show the name in the compact narrow-screen indicator too.
- **How to check:** Judgement. In the running UI, read the step names alone, in order: they predict what each step asks for, and optional steps say so.

### FLW-04 · Put what the user came to do first

- **Rule:** Order a flow so that the step that delivers the user's goal comes before administrative, registration or optional data requests, as long as nothing asked later would invalidate what was entered earlier. Inside a step, put the deciding fields first and notes and optional fields last. When administrative fields are filled with defaults so they do not block the flow, default only values that are safe to assume, never a money amount, and keep every defaulted value visible so a wrong default gets noticed.
- **Why:** For repeat users the reason that carries over is less effort before the core task (inference). Defaults keep the flow moving, but users rarely change them, so a hidden wrong default slips through.
- **Research:** Partial - [First Round Review: The Tenets of A/B Testing from Duolingo's Master Growth Hacker (2017)](https://review.firstround.com/the-tenets-of-a-b-testing-from-duolingos-master-growth-hacker/); [NN/g: The EAS Framework for Simplifying Forms (2025)](https://www.nngroup.com/articles/eas-framework-simplify-forms/); [NN/g: Login Walls Stop Users in Their Tracks](https://www.nngroup.com/articles/login-walls/). The +20% figure traces to Gina Gotthilf, Duolingo's former VP of Growth, in a 2017 interview: moving the sign-up screen back a few steps gave about a 20% increase in daily active users. The figure is self-reported, with no test date, baseline or sample. NN/g supports deferring or defaulting non-urgent fields and prefilling from existing data, but warns that users rarely change defaults, so a poor default causes errors. Goal-first was shown in consumer onboarding and does not automatically carry over to staff data entry. WCAG 3.3.1 and 3.3.2 (A) apply when a required field hidden in a collapsed section surfaces only at submit: the message must name the field.
- **Exceptions:** When an established flow's order is familiar to its users, reordering it has a retraining cost; weigh that before changing it (inference). A step that later steps depend on (choosing the customer before their open invoices) has to come first.
- **How to apply:**
  - In consumer onboarding, deliver the core value before asking for an account (see FLW-05 and FLW-08).
  - In a new data-entry flow, put the step the user came for first and optional input last.
  - Seed ids and dates from settings or context (today's date for a new record, the user's default location or account) where that is what users would pick anyway. Leave money amounts and anything the user must decide empty: an empty required field is the signal, and the submit check names what is missing.
  - Keep defaulted and required fields visible even when their section is collapsed (FLW-09).
- **How to check:** In code, no money amount is given a default value; defaulted fields appear in the flow's visible summary or header. Step order is a judgement call: in the running UI, count the fields a user must fill before reaching the step they came for.

### FLW-05 · Keep the user inside the flow

- **Rule:** Do not put a prerequisite that the task itself does not need in front of the main task: let people buy as a guest by default with sign-in as a secondary link, do not make a password the gate to paying for returning users, and offer account creation after success (FLW-08). When the task does need a related record (a customer, a supplier, an address), let the user create it without leaving the flow. When the goal is blocked only temporarily, let the user proceed now with the delay stated, rather than sending them away to come back later. When a prerequisite cannot be met inside the flow, say so on entry, before any work, and name where to fix it.
- **Why:** Finding out at the final step that a precondition was never possible wastes everything entered.
- **Research:** Partial - [Jared Spool: The $300 Million Button (2009)](https://articles.centercentre.com/three_hund_million_button/); [NN/g: Login Walls Stop Users in Their Tracks](https://www.nngroup.com/articles/login-walls/); [Baymard: Cart Abandonment Rate statistics](https://baymard.com/lists/cart-abandonment-rate). Spool's figures are accurate as quoted: 45% duplicate registrations, about 160,000 password requests a day, 75% of requesters never bought, then +45% purchasing customers, +$15M in the first month and +$300M in the first year. But the retailer is unnamed and the case is a single consultant anecdote; the two 45% figures measure different things. Baymard currently reports that 18% of US shoppers abandoned because they were made to create an account. NN/g backs no registration before use and making each step self-sufficient. No authoritative source was found for proceeding now with the delay stated instead of notify-me, nor for creating a related record from inside a picker. For a financial transaction, WCAG 3.3.4 (AA) makes do-what-can-be-done-then-warn acceptable only if what was left out is stated at or before confirmation.
- **Exceptions:** Sign-in is legitimate where the product requires an identity (internal tools, account-bound services). Proceeding with a stated consequence applies only where the business rule allows it; a hard rule still refuses, and the submit check stays the gate. A related record the task genuinely needs (a payer on a receipt) is not an unneeded gate; creating it in-flow is an inference.
- **How to apply:**
  - In checkout, make guest the default path and sign-in a secondary link; offer account creation on the confirmation (FLW-08).
  - Add an add-new option to the shared picker components (customer, supplier, address) rather than hand-building one next to a picker on one screen. A nested dialog keeps the flow's data and returns focus to the picker when it closes (WCAG 2.4.3).
  - Seed defaults that usually satisfy a prerequisite (FLW-04).
  - When a prerequisite can be met only outside the flow (a setting nobody has configured), check it when the flow opens, say what is missing and where to fix it, and do not let the user fill in the flow first.
  - Where a partial result is allowed, do what can be done, then say clearly what was left out and why.
  - When the final submit is refused, name what is missing and how to fix it (FBK-08).
- **How to check:** Judgement for most of it. In code, no screen hand-builds an add-new control beside a shared picker, and an entry check runs before the form for prerequisites that can only be fixed elsewhere. In the running UI, start the flow as a new user or with a missing related record: you can finish without leaving, or you are told on entry what to fix.

### FLW-06 · Split by structure; keep short content on one screen

- **Rule:** Choose between one screen and several steps by the content's structure: distinct stages become steps; one header plus one working area stays on one screen; a short form stays on one screen. Length is only a secondary hint: when a form runs to several screens of scrolling, splitting it into a few steps (each about one viewport) can help. Cut unneeded fields before restructuring.
- **Why:** What holds is that field count matters more than step count, and that wizards suit novice or infrequent work better than frequent expert work.
- **Research:** Partial - [Baymard: One-page checkout](https://baymard.com/research-articles/one-page-checkout); [Baymard: Checkout Flow Average Form Fields (2024)](https://baymard.com/research-articles/checkout-flow-average-form-fields); [NN/g: Wizards: Definition and Design Recommendations (2017)](https://www.nngroup.com/articles/wizards/). The figures check out: Baymard currently gives 17% for a too long or complicated checkout, and the 2024 checkout average is 11.3 fields (11.8 in 2021, 12.7 in 2019), with about 8 enough; do not mix that with the older 14.88-field benchmark. Baymard says a one-page checkout is not inherently better than an optimized multi-step one, and that field count matters more than step count. The split-when-it-scrolls trigger has no authoritative source. GOV.UK leans further towards splitting (one thing per page, with grouping decided by research). NN/g says wizards suit novices and infrequent tasks and make frequent expert work tedious, which matters for people who repeat the same task all day.
- **Exceptions:** Short forms stay on one screen. Frequent expert users may be better served by one dense screen than by a wizard.
- **How to apply:**
  - Decide the surface by structure first: a stepped wizard for distinct stages, a single screen with a header and a working area for one-record-plus-lines tasks, a side panel or dialog for editing one record from a list.
  - Remove fields that are not needed before adding steps.
  - When a single-screen form grows past about two viewports, revisit the surface choice rather than adding an in-page section index as a patch.
- **How to check:** Judgement. Count the fields and the steps; check whether each step is a real stage of the task rather than an arbitrary cut.

### FLW-07 · One decision group per step, and the title says what it needs

- **Rule:** Give each step one clear task, stated briefly; where a hint is needed, it points the way without doing the work. For first-time guided flows (onboarding, setup), one decision per screen works well. For repeat data entry, use one logical decision group per step, with the step title as its instruction, rather than one field per screen. Keep any intro before the first interaction short: a one-line hook, a short list of what the user will get or need, and a time estimate.
- **Why:** One decision at a time feels light, while a form feels like work. A single instruction removes doubt about what to do. People who repeat the same task many times a day are slowed down by one question per screen (inference, backed by NN/g).
- **Research:** Partial - [GOV.UK Design System: Question pages](https://design-system.service.gov.uk/patterns/question-pages); [DWP Design System: Hint text](https://design-system.dwp.gov.uk/guidance/hint-text/); [NN/g: Wizards: Definition and Design Recommendations (2017)](https://www.nngroup.com/articles/wizards/). A single task per step, stated briefly, holds: GOV.UK starts with one question per page and makes the question the page heading, and DWP keeps hint text to a few words, ideally one sentence. One decision per screen is contested for repeat users (NN/g: wizards are tedious for experts; GOV.UK groups questions when research supports it), so the grouped form fits data entry. No authoritative source was found for a hint that points the way without doing the work; it comes from learning design. WCAG 3.3.2 (A) requires an instruction where a step's task is not obvious from its title, and 1.3.1 (A) wants a grouped set of fields announced as a group.
- **Exceptions:** The hint idea is about learning products and carries over to other products only as short help text.
- **How to apply:**
  - Match the granularity to the audience: one decision per screen for first-time guided flows; one decision group per step for repeat work.
  - Use the step's noun title (FLW-03) as its instruction; add a one-line instruction only where the task is not obvious from the title.
  - Group a step's fields so the group's purpose is announced (for example `fieldset` with `legend`, or `role="group"` with a label).
  - Keep any instruction to one line, wrapping rather than truncating in longer locales. In Hebrew and Arabic, prefer an impersonal or gender-neutral instruction over a masculine imperative.
- **How to check:** Judgement. In the running UI, read each step's title and first line: they say what the step needs; a screen reader announces each group of fields with its purpose; no step opens with paragraphs before the first field.

### FLW-08 · Keep optional extras out of the task form

- **Rule:** Keep optional commitments (creating an account, saving details, saving as a template, remembering filters) out of the form that does the task. Offer them only after the task has succeeded, clearly marked optional, with any opt-in defaulting to off. How a success state presents these offers is owned by FBK-05.
- **Why:** Asked after the value has been delivered, the request no longer blocks the task.
- **Research:** Supported - [Baymard: Offer 'Delayed Account Creation' at the Confirmation Step](https://baymard.com/research-articles/delayed-account-creation); [NN/g: The EAS Framework for Simplifying Forms (2025)](https://www.nngroup.com/articles/eas-framework-simplify-forms/). Baymard found that the confirmation step is the best place for an optional account, and that asking up front burdens users. NN/g defers password creation to the confirmation page and makes saving input for later an explicit opt-in. Spool's 2009 case removed a Register gate; it did not test a save card after the order, so it is not evidence for this rule. Baymard's pages give different shares of sites that fail at this (38% to 56% across studies), so cite a specific page and year if a number is used. An opt-in such as remember filters should default to off.
- **Exceptions:** A follow-up that always has to happen (printing a required receipt) can run automatically after success; it is not an optional extra (FBK-05).
- **How to apply:**
  - Move optional checkboxes and fields out of the task form and onto the completion state, reusing what the user already entered (the email for an account, the entered filters for a saved view).
  - Ask for at most one extra field, and always offer a plain decline (FBK-05).
  - Default every opt-in to off.
- **How to check:** In code, the task form has no optional account, save-as-template or remember-me fields; opt-ins default to off. In the running UI, complete the task without touching any optional offer: nothing extra was required.

### FLW-09 · Show what is being committed at the top

- **Rule:** Show the subject of the transaction at the top of the flow: what is being bought, booked or recorded (product, variant, quantity and price in a checkout; customer, record type, date and key identifiers in a data-entry wizard). Keep that summary visible while the detailed fields below are collapsed, include every defaulted value so it can be checked, and show a required field that is still empty as missing rather than leaving it out.
- **Why:** The user confirms exactly what they are committing to before entering anything. Showing the current value where it is set saves opening the form just to check it. Showing what is still empty moves a missing required field from a refusal at submit to where the user can see it early (inference).
- **Research:** Not checked.
- **Exceptions:** Show only data the record actually carries; do not add a datum to the header that the transaction does not have. In a read-only view there is nothing left to fill.
- **How to apply:**
  - Use one shared header or summary component for flows, fed from the live values so it follows edits; screens do not build their own summary strips.
  - In a flow whose administrative fields sit in a collapsible section, show each required or defaulted field in the header.
  - Give the shared header a missing state for an empty required field (a visible placeholder with text, not colour alone), instead of dropping the item.
- **How to check:** In code, the header is computed from the flow's live state and includes every required or defaulted field. In the running UI, collapse the details and read the header: it says what is being committed, shows the defaults, and marks anything still missing.

## Tensions between approaches

- **Steps versus one page.** Steps give orientation, but one page feels faster with fewer clicks. Baymard says a one-page checkout is not inherently better or worse; field count and clarity matter more than page count. The decider is the content's structure, with length as a secondary hint (FLW-06).
- **Does seeing the end keep people going?** A common claim is that a visible end prevents abandonment. GOV.UK removed progress indicators from Carer's Allowance with no change in completion, and a 2013 meta-analysis of 32 experiments (Villar, Callegaro and Yang) found that constant indicators did not reduce breakoff. The completion claim is therefore not carried; FLW-01 and FLW-06 rest on orientation, accessibility and field count instead.
- **One question per screen versus one viewport per step.** Onboarding often shows one decision per screen, while data entry uses steps holding several related fields. The first comes from onboarding for first-time users; the second fits data entry by repeat users (FLW-07; backed by NN/g's novice-versus-expert finding).
- **Locked upcoming steps versus free navigation.** Some flows dim and lock steps that are not yet reachable; others let users tap completed steps and say nothing about upcoming ones. Lock only where a step really depends on earlier input (FLW-01).
- **Defaults keep the user moving, but nobody checks them.** Defaulting administrative fields keeps the flow moving; NN/g warns that users rarely change defaults, and a pre-filled amount can sail through review unseen. Default only what is safe to assume, never money, and keep defaults visible (FLW-04, FLW-09).

## Open questions a team should decide

- Does the shared stepper show a step n of N line, three exposed states and a compact indicator on narrow screens? Is N reliable for every flow, or do some flows branch?
- Are step markers and step headers real buttons with keyboard access?
- Does Cancel ask before discarding entered data in every flow (SAF-03), and what does the browser Back button do inside a flow?
- Should the shared pickers offer to create a missing related record without leaving the flow?
- When a required field in a collapsed section has no value, should the section open by itself, or should the header show the field as missing?
- Should the Next button name the next step instead of a bare Next? (The label belongs to the actions chapter.)
- At what length should a single-screen form become a wizard or a separate page?
- Which follow-ups and optional offers does each flow's completion state carry (FBK-05)?
