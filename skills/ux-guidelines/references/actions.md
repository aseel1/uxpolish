# Actions & buttons

Part of the ux-guidelines skill · rule prefix `ACT` · each rule's Research line says how well published research backs it.

This chapter covers which action is primary and how many actions a screen shows, how buttons are styled, labelled, ordered and sized, what their states tell the user, and how far the main action sits from where the user is working. Two rules are owned by other chapters and stay here only as cross-references (ACT-14, ACT-19).

## Summary

| ID | Rule | Research |
| --- | --- | --- |
| ACT-01 | One filled primary per button group; every other button outlined or text | supported |
| ACT-02 | Use one button order everywhere, described as start and end | partial |
| ACT-03 | Keep the exit visible beside the primary; never weakest when it is the goal | supported |
| ACT-04 | Never style a destructive action like the primary; never focus it by default | partial |
| ACT-05 | Show a busy state and block repeat presses while a submit runs | supported |
| ACT-06 | Keep submit buttons enabled; validate on press and show what is missing | supported |
| ACT-07 | Label buttons with the outcome they produce, not OK, Submit or Yes | supported |
| ACT-08 | Main actions and navigation icons carry visible text; every icon has a name | supported |
| ACT-09 | Make the whole card or row open the record; keep row buttons light | partial |
| ACT-10 | Give the filled style to the common, lowest-effort path | partial |
| ACT-11 | Show few actions, each once per scope; overflow the rest | partial |
| ACT-12 | Never truncate button labels; let them wrap or stack with matched heights | supported |
| ACT-13 | Keep the commit action pinned within reach on long screens | partial |
| ACT-14 | Committed amount at the commit action - see TOT-04 | no source |
| ACT-15 | Give a choice the user owns two real buttons of equal size | partial |
| ACT-16 | Build every action from a real control with visible pressed and focus states | supported |
| ACT-17 | Place an action right beside the value or state it changes | supported |
| ACT-18 | Name where a step's forward button leads | supported |
| ACT-19 | Executing versus navigating menu items - see NAV-12 and SAF-04 | partial |

## Rules

### ACT-01 · One filled primary per button group

- **Rule:** In any group of buttons that belong together (a dialog footer, a form footer, a toolbar, a card's button row, a sticky action bar), give exactly one button the filled accent style: the action you most want taken next. Every other button in the group is outlined, tonal or text-level, and neutral in colour.
- **Why:** One saturated, filled button pulls the eye to the next step. Two equally loud buttons compete, so neither reads as the main action, and a primary so pale that it looks like a link loses its role.
- **Research:** Supported - [GOV.UK Design System: Button](https://design-system.service.gov.uk/components/button/); [Microsoft Learn: Dialog controls](https://learn.microsoft.com/en-us/windows/apps/design/controls/dialogs-and-flyouts/dialogs); [W3C WAI: Understanding SC 1.4.11 Non-text Contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html). GOV.UK keeps a single default button for the main call to action because several of them weaken each other; Microsoft gives the accent only to a dialog's optional default button. One primary per group is a design-system convention, not a measured effect. Label text on filled and outlined buttons alike must meet 4.5:1 (WCAG 1.4.3).
- **Exceptions:** A destructive confirmation takes the danger style instead of the accent (ACT-04). A choice that belongs to the user may get two same-size buttons (ACT-15). In commerce, demoting a second purchase path (Buy now beside Add to cart) may cost sales, so test it rather than assume.
- **How to apply:** Settle this in the design system. Make the button component's default variant the neutral one, so a second filled button can only appear by an explicit choice and never because a style property was left out (a common trap when a toolbar item or menu-trigger component renders filled by default). On each screen, decide which action is primary before styling anything; if two actions both feel primary, treat it as a flow question, not a styling one.
- **How to check:** In every button group, count the filled or accent buttons: at most one. In code, look for buttons with no explicit variant where the component's default is filled, and for menu triggers or toolbar items that render filled beside the primary.

### ACT-02 · One button order, written as start and end

- **Rule:** Use one order for the buttons in dialogs, footers and card rows across the whole product, following the convention of the platform you build on, and write that convention in logical start/end terms rather than left/right so it mirrors correctly in right-to-left locales. A good default - the safe back-out first and the confirming action last, with the group aligned to the end edge - matches Apple platforms and works well on the web.
- **Why:** A stable position lets users find the confirming action without reading every label.
- **Research:** Partial - [NN/g: OK-Cancel or Cancel-OK? The Trouble With Buttons](https://www.nngroup.com/articles/ok-cancel-or-cancel-ok/); [Microsoft Learn: Dialog controls](https://learn.microsoft.com/en-us/windows/apps/design/controls/dialogs-and-flyouts/dialogs); [Microsoft Learn: Command bar](https://learn.microsoft.com/en-us/windows/apps/design/controls/command-bar). The order is a platform convention, not a universal rule: Apple puts the preferred button on the trailing side, while Windows and GOV.UK put the primary first. NN/g concludes that applying one convention consistently matters more than which one is chosen. Microsoft reverses layouts in right-to-left, which supports describing the order as start/end rather than left/right.
- **Exceptions:** Native system dialogs keep the operating system's order. A product embedded in a host (a Windows desktop shell, a plug-in inside another tool) follows the host's convention.
- **How to apply:** Record the order once in the design system in logical terms (secondary at start, primary at end, or the reverse if your platform demands it) and build it into the dialog, form-footer and sheet components so individual screens cannot reorder it. Use logical layout properties (or the platform's leading/trailing equivalents) so the group mirrors automatically in Hebrew, Arabic and other RTL locales. A destructive button in the same row sits apart from the primary (ACT-04).
- **How to check:** Open every dialog and footer in one LTR and one RTL locale: the primary is in the same logical position everywhere. In code, look for left/right positioning, floats or margins on button groups instead of start/end.

### ACT-03 · The way out stays visible, beside the primary

- **Rule:** Keep the way out (Cancel, Back, Not now, Decline) visible, in the flow and next to the primary. When the exit is a secondary path, it may take the lowest visual weight, even a text-style button, as long as it stays legible and is a real control. When the exit is the very thing the user came to do (cancel a subscription, decline an upsell, unsubscribe), it must never be the weakest element on the screen: give it parity (ACT-15). Avoid a second, redundant exit that competes with the primary when a clear way back already exists, but every dialog keeps at least one safe exit.
- **Why:** The lowest weight keeps the main path clear without hiding the exit. Making the option the user came for small, grey and far away is a known deceptive pattern that manufactures consent: distance hides the alternative and steers the decision. A duplicate escape route takes width and attention away from the primary.
- **Research:** Supported - [FTC: Historic $2.5 Billion Settlement Against Amazon](https://www.ftc.gov/news-events/news/press-releases/2025/09/ftc-secures-historic-25-billion-settlement-against-amazon); [Microsoft Learn: Dialog controls](https://learn.microsoft.com/en-us/windows/apps/design/controls/dialogs-and-flyouts/dialogs); [deceptive.design: Types of deceptive pattern](https://www.deceptive.design/types). The FTC sued Amazon in June 2023 and announced the settlement on 25 September 2025: a $1B civil penalty plus $1.5B in redress to about 35 million consumers. The order requires a clear and conspicuous way to decline and cancellation through the same method used to sign up. Microsoft requires a safe, non-destructive exit in every dialog. An outlined secondary whose text is a pale accent colour (yellow on white, for example) can fall below 2:1 against WCAG 1.4.3's 4.5:1 for an active control - an accessibility defect, not a style preference.
- **Exceptions:** Removing a redundant Back fits screens that already offer an obvious way back (a header back arrow, a close icon); a modal dialog still keeps an explicit Cancel or close control.
- **How to apply:** In the design system, give the low-emphasis button variants (text and outlined) label text that meets 4.5:1 in every theme, and make them real buttons or links with keyboard focus, never styled spans. In flows that sell or retain (upsells, trials, cancellation, consent), review the exit's size, contrast and distance against the accept button. Keep the exit in the same row or stack as the primary, never pushed below the content or into fine print.
- **How to check:** In every footer and dialog the exit is a sibling of the primary in the same container and receives keyboard focus. Measure the exit's text contrast. In retention and consent flows, compare the two options' size, colour and position side by side.

### ACT-04 · Destructive actions never take the primary look

- **Rule:** Never style a destructive or costly action (delete, cancel an order or document, revoke access, reset, revert a posting) like the recommended primary. Give it the danger style at lower emphasis (outlined or text), set it apart from the main button, and let its label say what it destroys. In the confirmation that follows, the confirming button may take the filled danger style rather than the neutral accent, names its outcome, and does not receive default focus. Never let red be the only cue.
- **Why:** A filled, dark or accent button reads as the recommended next step and invites a destructive click.
- **Research:** Partial - [GOV.UK Design System: Button (warning buttons)](https://design-system.service.gov.uk/components/button/); [NN/g: Confirmation Dialogs Can Prevent User Errors](https://www.nngroup.com/articles/confirmation-dialog/); [Apple HIG: Alerts](https://developer.apple.com/design/human-interface-guidelines/alerts). Supported: a destructive action must not look like the recommended primary, its label should name the outcome, and it should not be the default button (Apple; NN/g suggests no default at all on risky confirms). To adjust: GOV.UK keeps the first, triggering button standard and reserves its red warning button for the final confirmation, which runs partly against styling a first-step Delete as danger. Red must not be the only cue (WCAG 1.4.1).
- **Exceptions:** A back-out Cancel or Close is not destructive and takes the neutral secondary style. Where the triggering button sits among many neutral actions, the GOV.UK pattern (neutral trigger, red final confirm) is a valid alternative; what is never valid is the primary look.
- **How to apply:** Give the button component a danger variant in every emphasis level, coloured from a semantic token that adapts to each theme, so no screen hard-codes a red. Give the confirmation-dialog component a destructive mode with outcome labels (ACT-07) and initial focus on the safe button. Destructive menu items get an icon that says what they do and the danger colour, and sit last and apart (SAF-04).
- **How to check:** No button that deletes, cancels a record or revokes uses the filled accent variant. Open each destructive confirm and press Enter at once: nothing is destroyed. Every destructive button has a text label, not colour alone.

### ACT-05 · A submit button is busy while it runs

- **Rule:** While a state-changing request is in flight, show that the button is working (a spinner or progress label inside it), ignore further presses until the request returns, and in a shared footer block the sibling actions as well. Back the client-side guard with server-side duplicate protection.
- **Why:** Users who see no reaction press again, and the second press creates a duplicate record, a double order or a double payment. A spinner in the button also tells them the press was received and the system is working.
- **Research:** Supported - [GOV.UK Design System: Button (preventing double clicks)](https://design-system.service.gov.uk/components/button/); [Smashing Magazine: Usability Pitfalls of Disabled Buttons](https://www.smashingmagazine.com/2021/08/frustrating-design-patterns-disabled-buttons/); [NN/g: Response Times: The 3 Important Limits](https://www.nngroup.com/articles/response-times-3-important-limits/). Disabling a button during submission, with a progress state, is an accepted use of the disabled state. GOV.UK adds that the client guard must be backed by server-side duplicate protection; for payments and other financial postings the API should be idempotent too. A disabled button can drop keyboard focus, so announce completion through a status message (WCAG 4.1.3).
- **Exceptions:** Low-risk actions that nearly always succeed (a like, a star, a row flag, a note, a settings toggle) may be shown optimistically with no blocking spinner, as long as a failure is marked on the item and can be retried (VAL-11). Payments, orders and other money or irreversible actions never qualify.
- **How to apply:** Build the busy state into the shared button and form-footer components (a loading property that shows a spinner, sets an aria-busy state and swallows clicks), so each screen only binds it to its request. Set the busy flag before the call, including any validation that awaits before it, and clear it in a finally block. Give money endpoints an idempotency key.
- **How to check:** Throttle the network and double-click every submit: one request goes out, the button shows progress and its siblings are blocked. In code, every button whose handler awaits a request binds a busy state that clears on both success and failure.

### ACT-06 · Keep the submit enabled; validate on press

- **Rule:** Do not disable Save, Next, Submit or Pay because the form is incomplete. Leave it enabled and, on press, validate and show what is missing (VAL-04). Disable an action only when the input it waits for is visible right beside it and its absence is obvious (a transfer arrow with nothing ticked, an answer not yet chosen), or while it is busy (ACT-05).
- **Why:** A greyed-out button gives no reason and no way forward; pressing it does nothing. Where the missing input is right there on screen, a disabled look does tell users what is still needed.
- **Research:** Supported - [GOV.UK Design System: Button (disabled buttons)](https://design-system.service.gov.uk/components/button/); [Smashing Magazine: Usability Pitfalls of Disabled Buttons](https://www.smashingmagazine.com/2021/08/frustrating-design-patterns-disabled-buttons/); [W3C WAI: Understanding SC 1.4.11 Non-text Contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html). Both design sources advise against disabled submits and recommend validating on press. Smashing lists the acceptable cases as unavailable options, double submission and short, specific inputs, which supports the selection-gated exception. WCAG exempts inactive controls from contrast requirements, so a disabled button is low-visibility by definition. The attribution to Uber's Base could not be verified.
- **Exceptions:** An action the user lacks permission for, or one the record's state forbids, is a different case: hide it, or keep it enabled and explain on press. If it must be shown disabled, put the reason in visible text, because a tooltip on a disabled button is unreachable by touch and often by keyboard.
- **How to apply:** Make validate-on-submit the default behaviour of the shared form component, and give commit buttons no "disable while invalid" option. For permission and state gating, choose one product-wide pattern (hide, or explain on press) and document it.
- **How to check:** No commit button's disabled state is bound to a form-validity expression. Press each submit on an empty form: something tells you what to fix and takes you there.

### ACT-07 · Name the outcome in the label

- **Rule:** Label an action with what it produces - a verb plus its object, or its consequence (*Delete file*, *Place order*, *Save and print*) - rather than a generic OK, Submit, Continue or Yes, or the system's procedure (*Register*). Label both buttons of a confirmation with their outcomes (*Delete file* and *Keep file*). When the cost of an action is not obvious, a second line inside the button can state it (for example the shipping delay on an order button).
- **Why:** Users know what will happen before they press. A procedure verb announces a chore and a commitment, while an outcome verb promises progress toward the user's goal. A bare OK only dismisses.
- **Research:** Supported - [NN/g: Confirmation Dialogs Can Prevent User Errors](https://www.nngroup.com/articles/confirmation-dialog/); [Microsoft Learn: Dialog controls](https://learn.microsoft.com/en-us/windows/apps/design/controls/dialogs-and-flyouts/dialogs); [Jared Spool: The $300 Million Button](https://articles.centercentre.com/three_hund_million_button/). NN/g, Microsoft, Apple and GOV.UK all recommend outcome-named buttons over OK, Yes and No. The Spool story is not evidence about wording: in the 2009 original an unnamed retailer removed mandatory registration (Register was replaced by Continue plus a note that registering was optional), and the +45%, about $15M in the first month and $300M in the first year came from letting people buy without an account. Continue is itself the kind of generic label this rule discourages.
- **Exceptions:** A purely informational message with one button and no choice may use Close or OK. Short fixed labels are a layout concession (ACT-12), not a licence to use Yes and No for a real decision.
- **How to apply:** Keep button labels in the content glossary with one verb form per language. In gendered languages such as Hebrew and Arabic, choose one form for all new labels and never mix it with imperatives; in Hebrew the neutral verbal noun (for example שמירה rather than a masculine imperative) addresses everyone (WRD-02). Keep one translation per source string. Watch for words that double as a domain verb: where the dismiss label also means cancelling a record (Hebrew ביטול covers both), label the dismiss button Back or Keep in that dialog. Give the confirmation-dialog component a way to pass outcome labels instead of a fixed OK/Cancel pair.
- **How to check:** Read every primary button and every dialog button out of context: each one says what it does. Search the strings for generic labels (OK, Yes, No, Submit, Confirm) on buttons that commit something.

### ACT-08 · The main action and navigation icons carry visible text

- **Rule:** When an icon button is the screen's main action, give it a verb-plus-object text label as well (a plus becomes *+ Add expense*). Give navigation icons (tab bars, side navigation) visible text labels. Give every icon-only control an accessible name, and keep icon-only presentation for the few near-universal glyphs.
- **Why:** A labelled main action explains itself; users do not have to guess what the glyph means.
- **Research:** Supported - [NN/g: Icon Usability](https://www.nngroup.com/articles/icon-usability/); [Microsoft Learn: Command bar](https://learn.microsoft.com/en-us/windows/apps/design/controls/command-bar); [W3C WAI: Understanding SC 4.1.2 Name, Role, Value](https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html). Most icons are ambiguous, so keep labels visible: hover tooltips do not exist on touch screens. Only a few icons are near-universal (home, print, search); the hamburger and the three-dot menu are not among them. An icon-only button with no accessible name fails WCAG 4.1.2 and 1.1.1 (Level A).
- **Exceptions:** Universal icon-only controls inside a component (a close X, a three-dot overflow, a search magnifier, compact per-row commands) may stay icon-only, provided they keep an accessible name and a tooltip on pointer devices.
- **How to apply:** In the toolbar and button components, make a text label the default and icon-only an explicit, rarer variant that cannot be used without an accessible name. If a toolbar collapses labels on narrow screens, keep the main action's text, move other actions into an overflow menu where they appear with text, and keep accessible names on whatever stays icon-only.
- **How to check:** Every icon-only control has an accessible name (inspect the accessibility tree). The main action shows visible text at every breakpoint. Navigation items show text labels.

### ACT-09 · The card or row opens the record; keep per-row buttons light

- **Rule:** When a card or list row has one obvious action (open it), make the whole card or row the target instead of adding a per-item button. Keep any remaining per-row actions few, light and visibly secondary (a quiet pill with icon and label, never a solid primary button), and fold the rest into an overflow menu. Never reveal row actions only on hover.
- **Why:** A whole-card target is bigger and removes clutter; a button repeated on every card competes with the content and with the page's real primary, and opening the row already covers a Details action. Actions that appear only on hover are invisible to touch users and hard to discover for everyone else.
- **Research:** Partial - [NN/g: Cards: UI-Component Definition](https://www.nngroup.com/articles/cards-component/); [NN/g: Beyond Blue Links: Making Clickable Elements Recognizable](https://www.nngroup.com/articles/clickable-elements/). A whole-card target leading to the details page is common, and the larger target helps (Fitts' law). NN/g allows secondary calls to action on cards, so "no inline buttons at all" is a design preference; a small set of row actions is fine while it stays visibly secondary. A card built as a clickable div fails WCAG 2.1.1 and 4.1.2, and double-click as the only way to open has no signifier. The Uber case could not be verified.
- **Exceptions:** Lists whose rows have no record to open (pickers, lists of toggles). Data grids where a single click selects or edits a cell; there, give an explicit open affordance as well. A commerce card may keep a quick add-to-cart button when it is always visible, not hover-only.
- **How to apply:** Build the card and row components so the whole surface is one real link or button (for example a stretched link from the title), with secondary actions as separate focusable controls layered above it rather than nested inside it. If desktop tables open records by double-click because a single click selects, also provide a visible open action and support Enter. Put the overflow menu in the shared component so screens do not invent their own.
- **How to check:** Tap anywhere on a card: it opens. Tab through a list: each row's open target and its secondary actions are reachable and announced. No row action appears only on hover. No solid primary button repeats on every row.

### ACT-10 · The primary is the common, low-effort path

- **Rule:** Give the filled primary to the lowest-effort path that most users need (one-tap sign-in, guest checkout, the usual next step), and present the alternatives in a lighter outlined or text style - unless that path is destructive (ACT-04) or the choice belongs to the user (ACT-15).
- **Why:** Visual weight should follow the common route so that it is the obvious one, while the alternatives stay available without competing.
- **Research:** Partial - [GOV.UK Design System: Button](https://design-system.service.gov.uk/components/button/); [Jared Spool: The $300 Million Button](https://articles.centercentre.com/three_hund_million_button/). Hierarchy guidance supports one main call to action, but no source states as a tested rule that the primary belongs to the most common path. The $300M came from removing forced registration, a flow change that enabled guest checkout, not from the wording and not from the styling: it supports offering the low-effort path, but says nothing about which button is filled.
- **Exceptions:** A destructive path never takes the primary, even when it is common. A choice the user owns is not steered by weight.
- **How to apply:** Decide which of two forward actions is primary from task frequency or analytics, and revisit the decision when usage changes. When a screen offers two forward actions (approve versus approve-and-print, buy now versus add to cart), fill the common one and keep the other a clearly labelled secondary.
- **How to check:** For every screen with two forward actions, ask which one most users take; it should be the filled one. Judgement, not checkable in code.

### ACT-11 · Few visible actions, each offered once

- **Rule:** Show only the most important actions in one place and move the rest behind a More or overflow menu, without hiding the frequent ones. Do not offer the same action twice in the same scope: no stack of identical call-to-action buttons down a page, and no floating button that duplicates a control already on the screen.
- **Why:** Fewer, lighter choices, while the frequent actions stay one click away. Repeated calls to action dilute the hierarchy, and a floating duplicate covers content and adds one more equivalent choice.
- **Research:** Partial - [Microsoft Learn: Command bar](https://learn.microsoft.com/en-us/windows/apps/design/controls/command-bar); [GOV.UK Design System: Button](https://design-system.service.gov.uk/components/button/); [NN/g: Proximity Principle in Visual Design](https://www.nngroup.com/articles/gestalt-proximity/). Order commands by importance and overflow the rest; simplify before piling up secondary buttons. "About four" is not a research limit: Microsoft's figure of four is what fits at 320 effective pixels, not a cognitive cap, and commands moved into an overflow lose discoverability. No study of duplication was found; offering each action once is a consistency guideline.
- **Exceptions:** The same action may appear in a row's menu and in the detail screen that row opens, since those are different scopes. A floating action button that replaces a desktop action column on small screens is a swap, not a duplicate. On a long scrolling page, a sticky action (ACT-13) is a better answer than repeating the button in every section.
- **How to apply:** Rank each screen's actions by frequency, keep the top few visible with labels, and put the rest in a shared overflow component that lists them with text. On mobile, choose one placement per action (toolbar, floating button or menu) for each breakpoint.
- **How to check:** Look for any action reachable twice from the same screen state (the same label in a toolbar and a floating button, repeated identical calls to action). The number of visible actions per region is judgement.

### ACT-12 · Labels never truncate; pairs wrap, stack and match heights

- **Rule:** Never cut an action label with an ellipsis. When labels can grow (translation, user-entered text, large-text settings), let buttons wrap or stack full width instead of sitting in fixed half-width slots; keep two buttons in one row only when both labels are short and fixed (OK, Yes, No, Close). When one button in a pair grows taller, grow its neighbour to the same height.
- **Why:** Cutting a label can remove the verb, the only part that tells, say, edit from cancel. A fixed slot cannot absorb growth, and on a narrow screen height is cheap while width is not. A mismatched pair of adjacent buttons looks broken.
- **Research:** Supported - [W3C Internationalization: Text size in translation](https://www.w3.org/International/articles/article-text-size); [Microsoft Learn: Command bar](https://learn.microsoft.com/en-us/windows/apps/design/controls/command-bar); [W3C WAI: Understanding SC 1.4.12 Text Spacing](https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html). Short strings grow the most in translation, up to 200-300% for strings of ten characters or fewer, so avoid small fixed-width containers. Clipping at 200% text size, at 320px reflow or under increased text spacing fails WCAG 1.4.4, 1.4.10 and 1.4.12. Test the longest locale: Arabic often runs longer than Hebrew, and German longer than English.
- **Exceptions:** Short, fixed answers (OK, Yes, No, Close) may stay side by side.
- **How to apply:** Allow label wrapping in the button component; some component libraries set no-wrap plus an ellipsis on button text by default, so override that once in the theme rather than per screen. In the footer and dialog components, let the group wrap or stack below a width threshold and stretch siblings to equal height. Never give a labelled button a fixed width or height. Pseudo-localize strings (30-50% longer) during development and test the longest real locale.
- **How to check:** Switch to the longest locale, zoom text to 200% and narrow the viewport to 320px: no button label shows an ellipsis or is clipped, and paired buttons share one height. In styles, look for an ellipsis, no-wrap or a fixed width on buttons and their containers.

### ACT-13 · Keep the commit action in reach

- **Rule:** On a long screen, pin the main action in view (a sticky footer or bottom bar) so it never scrolls away, with the committed total beside it (TOT-04). Keep a persistent bar to one filled primary plus neutral secondaries. On a phone screen with one main task, the primary can span the width at the bottom; on desktop, keep buttons sized to their text at the end of the bar.
- **Why:** The button and the number stay reachable wherever the user has scrolled, and one filled button in the bar marks the main path.
- **Research:** Partial - [NN/g: Sticky Headers: 5 Ways to Make Them Better](https://www.nngroup.com/articles/sticky-headers/); [W3C WAI: Understanding SC 2.4.11 Focus Not Obscured (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html); [Microsoft Learn: Command bar](https://learn.microsoft.com/en-us/windows/apps/design/controls/command-bar). Persistent bars keep key actions discoverable but cost space: keep them compact and opaque, and at the bottom on handheld devices. A sticky bar must never fully hide the focused element (WCAG 2.4.11; reserve scroll padding equal to the bar's height, technique C43, failure F110). No evidence was found that a sticky total plus button improves completion.
- **Exceptions:** A short screen whose action is always visible needs no sticky bar.
- **How to apply:** Put the pinned footer in the shared page, form or wizard layout (the footer outside the scrolling area, or a sticky element plus matching scroll padding), not in individual screens. Make sure it never covers the focused field, including when the on-screen keyboard is open on mobile.
- **How to check:** Scroll a long form halfway: the commit action and its total are visible. Tab to a field near the bottom: it is not hidden behind the bar.

### ACT-14 · The committed amount at the commit action - see TOT-04

- See TOT-04 (show the count and total beside the commit action); whether the amount also belongs inside the button label is open, and no source settles it.

### ACT-15 · A choice the user owns gets two real, same-size buttons

- **Rule:** When both outcomes of a choice are legitimate for the user (keep shopping or check out, keep or cancel a membership, print now or later, save and close or save and add another), give both outcomes real buttons of the same size, placed together. Their styles may be identical or a filled and outlined pair, but never a big button beside a tiny link.
- **Why:** Visual weight should not push a decision; after an add, the user, not the system, decides when to change context.
- **Research:** Partial - [FTC: Historic $2.5 Billion Settlement Against Amazon](https://www.ftc.gov/news-events/news/press-releases/2025/09/ftc-secures-historic-25-billion-settlement-against-amazon); [deceptive.design: Types of deceptive pattern](https://www.deceptive.design/types); [Microsoft Learn: Dialog controls](https://learn.microsoft.com/en-us/windows/apps/design/controls/dialogs-and-flyouts/dialogs). Styling must not manipulate a choice the user owns: the FTC order requires a clear and conspicuous decline, and deceptive.design names the tactic visual interference. Parity has its strongest backing in consent and cancellation; elsewhere Microsoft and GOV.UK still let one option be the accent default, so parity is a condition-based exception rather than a general rule.
- **Exceptions:** Not for destructive or irreversible confirmations (ACT-04), and not where one path is clearly the recommended next step (ACT-01).
- **How to apply:** Give the dialog and sheet components a parity layout (two equal-width buttons, optionally both outlined) that takes outcome labels (ACT-07). Review consent, cancellation, upsell and post-add screens against it; these are also the screens regulators look at.
- **How to check:** On consent, cancellation and post-add screens, both options are buttons of equal size and comparable contrast, side by side or stacked together.

### ACT-16 · Every clickable thing is a real control with visible feedback

- **Rule:** Build every action from a real interactive element (a button or a link) and give it visible hover, pressed and focus states, so the user sees the press register at once.
- **Why:** Without feedback, users assume the tap failed and try again.
- **Research:** Supported - [NN/g: Beyond Blue Links: Making Clickable Elements Recognizable](https://www.nngroup.com/articles/clickable-elements/); [NN/g: Response Times: The 3 Important Limits](https://www.nngroup.com/articles/response-times-3-important-limits/); [W3C WAI: Understanding SC 2.1.1 Keyboard](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html). Feedback within about 0.1 s feels instantaneous. The real-control half is a WCAG requirement: clickable divs and spans fail 2.1.1 and 4.1.2 (Level A) and usually lack a visible focus indicator (2.4.7); small remove (×) chips should meet the 24×24 px minimum target (2.5.8). The pressed state itself is good practice, not a WCAG criterion. NN/g's 1995 Sun study (+416% clicks on buttons that looked raised) is old evidence only.
- **Exceptions:** none stated.
- **How to apply:** Define hover, pressed, focus-visible and disabled styles for every button variant and emphasis level in the design system, and never remove the focus indicator globally without a replacement. Interactive parts of shared components (step headers, cards, chips, overlays) are buttons or links with keyboard handling, not elements with a click handler.
- **How to check:** Tab through the screen: every action shows a visible focus indicator and activates with Enter or Space. Press and hold each button variant: a pressed state appears. In markup, no click handler sits on a div or span that performs an action.

### ACT-17 · Put an action beside the value or state it changes

- **Rule:** Place the action that changes a value or status directly beside it, on the same line where possible (*Auto-refill is off · Turn on*), keeping the value as plain text and only the short action word clickable. When a screen states a gap (an amount still missing, the distance to a free-shipping threshold), put the action that closes it right there, sized to the gap.
- **Why:** The action stays next to what it acts on, an extra container disappears, and the user does not have to find or compute the next step. A one-word action is easy to spot and leaves the information readable as text.
- **Research:** Supported - [NN/g: Proximity Principle in Visual Design](https://www.nngroup.com/articles/gestalt-proximity/); [W3C WAI: Understanding SC 2.4.4 Link Purpose (In Context)](https://www.w3.org/WAI/WCAG22/Understanding/link-purpose-in-context.html). Actions placed far from their content get overlooked. Condition: a one-word action must have a determinable purpose - several identical Change buttons need hidden context naming the field, as in GOV.UK's summary list - and should meet the 24×24 px target size (WCAG 2.5.8).
- **Exceptions:** none stated.
- **How to apply:** Use a text-style button with a visible affordance (colour plus underline or an icon), not bold text alone. Give repeated short actions an accessible name that includes the field (*Change delivery address*). A close-the-gap action computes the exact gap rather than suggesting an arbitrary item or amount.
- **How to check:** Every changeable status or value has its action adjacent to it, and repeated short action words have unique accessible names. Mostly judgement.

### ACT-18 · Name where a step's forward button leads

- **Rule:** In a multi-step flow, label a step's forward button with its destination (*Continue to payment*), or show the next step's name beside it, rather than a bare Next.
- **Why:** A button that names the next step tells users what pressing it does.
- **Research:** Supported - [NN/g: Wizards: Definition and Design Recommendations](https://www.nngroup.com/articles/wizards/); [GOV.UK Design System: Button](https://design-system.service.gov.uk/components/button/). NN/g notes that generic Next and Previous labels give weak information scent. It also says wizards suit novices and infrequent tasks and become tedious for frequent expert tasks: for people who repeat a flow many times a day, a faster single-screen path does more than a better label.
- **Exceptions:** The last step's button is the commit and is named for its outcome (ACT-07).
- **How to apply:** Have the stepper component build the label from the next step's title through a translatable string with a placeholder (*Continue to {step}*), never by concatenating fragments, because word order differs between languages, including RTL ones.
- **How to check:** Each non-final step's forward button names the next step, and the string uses a placeholder in every locale.

### ACT-19 · Executing versus navigating items - see NAV-12 and SAF-04

- See NAV-12 (a drill-in arrow only on items that open a screen, none on items that run an action) and SAF-04 (the destructive item last and set apart, with a distinct icon and not colour alone).

## Tensions between approaches

- **How much weight the exit gets (ACT-03).** One common pattern demotes a decline to a plain text link; another warns that a small grey link far below the accept button is a dark pattern and gives the exit parity. Deciding condition: a secondary exit may take the lowest weight while it stays legible, adjacent and a real control; an exit that is what the user came to do must never be the weakest element.
- **One emphasised button versus parity (ACT-01, ACT-04, ACT-15).** Some layouts emphasise exactly one button; others give both options the same size and style, or keep equal size with one filled primary. Emphasise when one path is the recommended next step; use same-size buttons when both outcomes are the user's legitimate choice; never parity for a destructive confirm. Research backs parity mainly for consent and cancellation. Designers also dispute whether the safe or the confirming button should be emphasised in a destructive dialog; research separates emphasis (red may sit on the destructive button) from default focus (which should not).
- **Danger style on the first step or only on the confirm (ACT-04).** Some products style the first-step Delete red; GOV.UK keeps the triggering button standard and reserves red for the final confirmation. Either is defensible; the primary look on a destructive action is not.
- **Disable until ready versus always enabled (ACT-06).** One approach greys out the button until an answer exists; another forbids disabling an incomplete form's submit. Disable only when the missing input is visible and obvious; otherwise keep the button enabled and validate on press.
- **Amount in the button versus beside it (ACT-14, TOT-04).** Some checkouts put the amount in the pay button, even with a large total right above it; others drop it and keep the total in the summary just above. No source decides it.
- **Outcome labels versus short Yes / No (ACT-07, ACT-12).** Outcome labels avoid OK, Yes and No; a layout rule of thumb lets short fixed OK / Yes / No sit in one row. They do not conflict: the second is about layout, not wording. Outcome labels win wherever wording is free.
- **Remove the duplicate Back versus keep a safe exit (ACT-03).** Removing a Back that duplicates the header arrow saves space; Microsoft requires a safe exit in every dialog. Remove a redundant exit only where another obvious way back remains on screen.
- **Spinner in the button versus optimistic UI (ACT-05).** An in-button loading state is the safe default; optimistic UI argues against it for actions that almost always succeed. The action's risk decides: money and irreversible actions keep the busy state; low-risk toggles may be optimistic.
- **Button order (ACT-02).** Apple puts the preferred button at the trailing end; Windows and GOV.UK put the primary first. Consistency within the product matters more than the choice.
- **Hover-revealed actions (ACT-09).** Revealing a card's add action on hover shortens the purchase path, but research rejects hover-only actions because they fail on touch and hide the action.

## Open questions a team should decide

- Which button-order convention does the product follow (preferred action at start or at end), and is it written in start/end terms in the design system? (ACT-02)
- What single look does a back-out Cancel or Close have across dialogs, sheets and footers, and does its text meet 4.5:1 in every theme? (ACT-03)
- May toolbar menu triggers (an overflow or More button) be filled beside the primary, or are they always neutral? (ACT-01)
- Is a first-step destructive button danger-styled or neutral, and does every destructive confirmation use outcome labels, a danger style and initial focus on the safe button? (ACT-04)
- Which actions may be optimistic and which keep a blocking busy state, and are the money endpoints idempotent? (ACT-05)
- Are actions the user lacks permission for hidden, shown disabled with a visible reason, or shown enabled and explained on press? (ACT-06)
- Must a single Add or Create button carry a text label, and what happens to toolbar labels on narrow screens? (ACT-08)
- At what width do footer and dialog buttons wrap or stack, and has every locale been tested at 200% text? (ACT-12)
- Should long forms and wizards pin their action bar, with the committed total beside the primary? (ACT-13, TOT-04)
- Should forward buttons in steppers name the next step? (ACT-18)
- May one action appear both as a toolbar button and as a row-menu item on the same screen? (ACT-11)
