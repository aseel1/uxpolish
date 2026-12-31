# Actions & buttons

Part of the ux-guidelines skill · rule prefix `ACT` · each rule's Research line says how well published research backs it.

This chapter covers which action is primary and how many actions a screen shows, how buttons are styled, labelled, ordered and sized, what their states tell the user, and how far the main action sits from where the user is working. Two rules are owned by other chapters and stay here only as cross-references (ACT-14, ACT-19).

## Rules

### ACT-01 · One filled primary per button group

- **Rule:** In any group of buttons that belong together (a dialog footer, a form footer, a toolbar, a card's button row, a sticky action bar), give exactly one button the filled accent style: the action you most want taken next. Every other button in the group is outlined, tonal or text-level, and neutral in colour.
- **Research:** Supported
- **Exceptions:** A destructive confirmation takes the danger style instead of the accent (ACT-04). A choice that belongs to the user may get two same-size buttons (ACT-15). In commerce, demoting a second purchase path (Buy now beside Add to cart) may cost sales; test it rather than assume.
- **How to check:** In every button group, count the filled or accent buttons: at most one. In code, look for buttons with no explicit variant where the component's default is filled, and for menu triggers or toolbar items that render filled beside the primary.

### ACT-02 · One button order, written as start and end

- **Rule:** Use one order for the buttons in dialogs, footers and card rows across the whole product, following the convention of the platform you build on, and write that convention in logical start/end terms rather than left/right so it mirrors correctly in right-to-left locales. The order the source keeps - the safe back-out first and the confirming action last, with the group aligned to the end edge - matches Apple platforms and is a sound default on the web.
- **Research:** Partial
- **Exceptions:** Native system dialogs keep the operating system's order. A product embedded in a host (a Windows desktop shell, a plug-in inside another tool) follows the host's convention.
- **How to check:** Open every dialog and footer in one LTR and one RTL locale: the primary is in the same logical position everywhere. In code, look for left/right positioning, floats or margins on button groups instead of start/end.

### ACT-03 · The way out stays visible, beside the primary

- **Rule:** Keep the way out (Cancel, Back, Not now, Decline) visible, in the flow and next to the primary. When the exit is a secondary path, it may take the lowest visual weight, even a text-style button, as long as it stays legible and is a real control. When the exit is the very thing the user came to do (cancel a subscription, decline an upsell, unsubscribe), it must never be the weakest element on the screen: give it parity (ACT-15). Avoid a second, redundant exit that competes with the primary when a clear way back already exists, but every dialog keeps at least one safe exit.
- **Research:** Supported
- **Exceptions:** Removing a redundant Back fits screens that already offer an obvious way back (a header back arrow, a close icon); a modal dialog still keeps an explicit Cancel or close control.
- **How to check:** In every footer and dialog the exit is a sibling of the primary in the same container and receives keyboard focus. Measure the exit's text contrast. In retention and consent flows, compare the two options' size, colour and position side by side.

### ACT-04 · Destructive actions never take the primary look

- **Rule:** Never style a destructive or costly action (delete, cancel an order or document, revoke access, reset, revert a posting) like the recommended primary. Give it the danger style at lower emphasis (outlined or text), set it apart from the main button, and let its label say what it destroys. In the confirmation that follows, the confirming button may take the filled danger style rather than the neutral accent, names its outcome, and does not receive default focus. Never let red be the only cue.
- **Research:** Partial
- **Exceptions:** A back-out Cancel or Close is not destructive and takes the neutral secondary style. Where the triggering button sits among many neutral actions, the GOV UK pattern (neutral trigger, red final confirm) is a valid alternative; what is never valid is the primary look.
- **How to check:** No button that deletes, cancels a record or revokes uses the filled accent variant. Open each destructive confirm and press Enter at once: nothing is destroyed. Every destructive button has a text label, not colour alone.

### ACT-05 · A submit button is busy while it runs

- **Rule:** While a state-changing request is in flight, show that the button is working (a spinner or progress label inside it), ignore further presses until the request returns, and in a shared footer block the sibling actions as well. Back the client-side guard with server-side duplicate protection.
- **Research:** Supported
- **Exceptions:** Low-risk actions that nearly always succeed (a like, a star, a row flag, a note, a settings toggle) may be shown optimistically with no blocking spinner, as long as a failure is marked on the item and can be retried (VAL-11). Payments, orders and other money or irreversible actions never qualify.
- **How to check:** Throttle the network and double-click every submit: one request goes out, the button shows progress and its siblings are blocked. In code, every button whose handler awaits a request binds a busy state that clears on both success and failure.

### ACT-06 · Keep the submit enabled; validate on press

- **Rule:** Do not disable Save, Next, Submit or Pay because the form is incomplete. Leave it enabled and, on press, validate and show what is missing (VAL-04). Disable an action only when the input it waits for is visible right beside it and its absence is obvious (a transfer arrow with nothing ticked, a quiz answer not yet chosen), or while it is busy (ACT-05).
- **Research:** Supported
- **Exceptions:** An action the user lacks permission for, or one the record's state forbids, is a different case: hide it, or keep it enabled and explain on press. If it must be shown disabled, put the reason in visible text, because a tooltip on a disabled button is unreachable by touch and often by keyboard.
- **How to check:** No commit button's disabled state is bound to a form-validity expression. Press each submit on an empty form: something tells you what to fix and takes you there.

### ACT-07 · Name the outcome in the label

- **Rule:** Label an action with what it produces - a verb plus its object, or its consequence (*Delete file*, *Place order*, *Save and print*) - rather than a generic OK, Submit, Continue or Yes, or the system's procedure (*Register*). Label both buttons of a confirmation with their outcomes (*Delete file* and *Keep file*). When the cost of an action is not obvious, a second line inside the button can state it (for example the shipping delay on an order button).
- **Research:** Supported
- **Exceptions:** A purely informational message with one button and no choice may use Close or OK. Short fixed labels are a layout concession (ACT-12), not a licence to use Yes and No for a real decision.
- **How to check:** Read every primary button and every dialog button out of context: each one says what it does. Search the strings for generic labels (OK, Yes, No, Submit, Confirm) on buttons that commit something.

### ACT-08 · The main action and navigation icons carry visible text

- **Rule:** When an icon button is the screen's main action, give it a verb-plus-object text label as well (a plus becomes *+ Add expense*). Give navigation icons (tab bars, side navigation) visible text labels. Give every icon-only control an accessible name, and keep icon-only presentation for the few near-universal glyphs.
- **Research:** Supported
- **Exceptions:** Universal icon-only controls inside a component (a close X, a three-dot overflow, a search magnifier, compact per-row commands) may stay icon-only, provided they keep an accessible name and a tooltip on pointer devices.
- **How to check:** Every icon-only control has an accessible name (inspect the accessibility tree). The main action shows visible text at every breakpoint. Navigation items show text labels.

### ACT-09 · The card or row opens the record; keep per-row buttons light

- **Rule:** When a card or list row has one obvious action (open it), make the whole card or row the target instead of adding a per-item button. Keep any remaining per-row actions few, light and visibly secondary (a quiet pill with icon and label, never a solid primary button), and fold the rest into an overflow menu. Never reveal row actions only on hover.
- **Research:** Partial
- **Exceptions:** Lists whose rows have no record to open (pickers, lists of toggles). Data grids where a single click selects or edits a cell; there, give an explicit open affordance as well. A commerce card may keep a quick add-to-cart button when it is always visible, not hover-only.
- **How to check:** Tap anywhere on a card: it opens. Tab through a list: each row's open target and its secondary actions are reachable and announced. No row action appears only on hover. No solid primary button repeats on every row.

### ACT-10 · The primary is the common, low-effort path

- **Rule:** Give the filled primary to the lowest-effort path that most users need (one-tap sign-in, guest checkout, the usual next step), and present the alternatives in a lighter outlined or text style - unless that path is destructive (ACT-04) or the choice belongs to the user (ACT-15).
- **Research:** Partial
- **Exceptions:** A destructive path never takes the primary, even when it is common. A choice the user owns is not steered by weight.
- **How to check:** For every screen with two forward actions, ask which one most users take; it should be the filled one. Judgement, not checkable in code.

### ACT-11 · Few visible actions, each offered once

- **Rule:** Show only the most important actions in one place and move the rest behind a More or overflow menu, without hiding the frequent ones. Do not offer the same action twice in the same scope: no stack of identical call-to-action buttons down a page, and no floating button that duplicates a control already on the screen.
- **Research:** Partial
- **Exceptions:** The same action may appear in a row's menu and in the detail screen that row opens, since those are different scopes. A floating action button that replaces a desktop action column on small screens is a swap, not a duplicate. On a long scrolling page, a sticky action (ACT-13) is a better answer than repeating the button in every section.
- **How to check:** Look for any action reachable twice from the same screen state (the same label in a toolbar and a floating button, repeated identical calls to action). The number of visible actions per region is judgement.

### ACT-12 · Labels never truncate; pairs wrap, stack and match heights

- **Rule:** Never cut an action label with an ellipsis. When labels can grow (translation, user-entered text, large-text settings), let buttons wrap or stack full width instead of sitting in fixed half-width slots; keep two buttons in one row only when both labels are short and fixed (OK, Yes, No, Close). When one button in a pair grows taller, grow its neighbour to the same height.
- **Research:** Supported
- **Exceptions:** Short, fixed answers (OK, Yes, No, Close) may stay side by side.
- **How to check:** Switch to the longest locale, zoom text to 200% and narrow the viewport to 320px: no button label shows an ellipsis or is clipped, and paired buttons share one height. In styles, look for an ellipsis, no-wrap or a fixed width on buttons and their containers.

### ACT-13 · Keep the commit action in reach

- **Rule:** On a long screen, pin the main action in view (a sticky footer or bottom bar) so it never scrolls away, with the committed total beside it (TOT-04). Keep a persistent bar to one filled primary plus neutral secondaries. On a phone screen with one main task, the primary can span the width at the bottom; on desktop, keep buttons sized to their text at the end of the bar.
- **Research:** Partial
- **Exceptions:** A short screen whose action is always visible needs no sticky bar.
- **How to check:** Scroll a long form halfway: the commit action and its total are visible. Tab to a field near the bottom: it is not hidden behind the bar.

### ACT-14 · The committed amount at the commit action - see TOT-04

- See TOT-04 (show the count and total beside the commit action); the sources disagree on whether the amount also belongs inside the button label, and no source settles it.

### ACT-15 · A choice the user owns gets two real, same-size buttons

- **Rule:** When both outcomes of a choice are legitimate for the user (keep shopping or check out, keep or cancel a membership, print now or later, save and close or save and add another), give both outcomes real buttons of the same size, placed together. Their styles may be identical or a filled and outlined pair, but never a big button beside a tiny link.
- **Research:** Partial
- **Exceptions:** Not for destructive or irreversible confirmations (ACT-04), and not where one path is clearly the recommended next step (ACT-01).
- **How to check:** On consent, cancellation and post-add screens, both options are buttons of equal size and comparable contrast, side by side or stacked together.

### ACT-16 · Every clickable thing is a real control with visible feedback

- **Rule:** Build every action from a real interactive element (a button or a link) and give it visible hover, pressed and focus states, so the user sees the press register at once. The source states this for primary buttons; extending it to every action is the drafter's inference.
- **Research:** Supported
- **Exceptions:** none stated.
- **How to check:** Tab through the screen: every action shows a visible focus indicator and activates with Enter or Space. Press and hold each button variant: a pressed state appears. In markup, no click handler sits on a div or span that performs an action.

### ACT-17 · Put an action beside the value or state it changes

- **Rule:** Place the action that changes a value or status directly beside it, on the same line where possible (*Auto-refill is off · Turn on*), keeping the value as plain text and only the short action word clickable. When a screen states a gap (an amount still missing, the distance to a free-shipping threshold), put the action that closes it right there, sized to the gap.
- **Research:** Supported
- **Exceptions:** none stated.
- **How to check:** Every changeable status or value has its action adjacent to it, and repeated short action words have unique accessible names. Mostly judgement.

### ACT-18 · Name where a step's forward button leads

- **Rule:** In a multi-step flow, label a step's forward button with its destination (*Continue to payment*), or show the next step's name beside it, rather than a bare Next.
- **Research:** Supported
- **Exceptions:** The last step's button is the commit and is named for its outcome (ACT-07).
- **How to check:** Each non-final step's forward button names the next step, and the string uses a placeholder in every locale.

### ACT-19 · Executing versus navigating items - see NAV-12 and SAF-04

- See NAV-12 (a drill-in arrow only on items that open a screen, none on items that run an action) and SAF-04 (the destructive item last and set apart, with a distinct icon and not colour alone).
