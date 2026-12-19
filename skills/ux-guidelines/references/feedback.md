# Feedback & system status

Part of the ux-guidelines skill · rule prefix `FBK` · each rule's Research line says how well published research backs it.

This chapter covers how a product tells people that something worked, is still working, or could not be done: success messages, what happens after a commit, loading indicators and skeletons, optimistic updates and inline notices. The busy state of a commit button belongs to the actions chapter (ACT-05), the state an empty list shows belongs to the states chapter (STA-01), and message wording belongs to the words chapter (WRD-07).

## Summary

| ID | Rule | Research |
| --- | --- | --- |
| FBK-01 | Success messages name the exact action and the record it touched | supported |
| FBK-02 | Report success for money or server-numbered actions only after the server answers | supported |
| FBK-03 | Delay the loader briefly, hold it once shown, keep the old rows | partial |
| FBK-04 | Skeleton when the layout is known; neutral spinner when the response decides it | partial |
| FBK-05 | End a multi-step flow on a completion that names the result and next steps | supported |
| FBK-06 | Confirm durably and in place, never by a vanishing toast alone | supported |
| FBK-07 | Stay in place after intermediate adds; leave only after the final step | supported |
| FBK-08 | Feedback gives the verdict, the reason with figures, and one way on | supported |
| FBK-09 | Show a calm positive state when a running total reaches its target | supported |
| FBK-10 | Skeletons follow the real layout, one design per shared component | partial |
| FBK-11 | Optimistic updates only for frequent, low-risk, reversible changes | partial |
| FBK-12 | A skeleton changes how a wait feels, not how long it is | supported |
| FBK-13 | For work finished later, say who handles it, when, and where | supported |
| FBK-14 | Echo a chosen date range back in words, with its length | not checked |
| FBK-15 | Inline notices look like status messages, not promo strips | not checked |

## Rules

### FBK-01 · Name the exact action and the record it touched

- **Rule:** When an action succeeds, the message names the action that actually ran (created, updated, approved, cancelled, archived, deleted). Never reuse a generic success text for a specific action. When the record has an identity the user will check or quote later, the message names that too: the reference or order number the server assigned, the item and its variant, and the key amount, date or time window. After a delete or a move, say where the item went (moved to trash, archived) so the user knows whether it can be recovered.
- **Why:** Repeating the request back tells the user the system understood it, so they stop wondering whether it worked. Identifying details such as item, variant and price let them verify that the right thing happened without leaving. A message that names the exact action exposes a mis-tap at once, for example deleted when the user meant archived. A truthful result also tells the user where the item went. For anyone who files, quotes or looks up the record later, the reference number is the one fact they need, and a bare saved message leaves it out.
- **Research:** Supported - [NN/g: Visibility of System Status](https://www.nngroup.com/articles/visibility-system-status/), [NN/g: Adding an Item to a Shopping Cart (Laubheimer 2018)](https://www.nngroup.com/articles/cart-feedback/), [GOV.UK Design System: Confirmation pages](https://design-system.service.gov.uk/patterns/confirmation-pages/). People need to know at once whether an action succeeded; a confirmation that carries identifying details lets them verify it, and GOV.UK requires the reference number when there is one. The archived-versus-deleted point fits NN/g's slip-prevention guidance, but no study tests it directly. A modal success dialog takes focus and is announced; a non-modal success text needs `role="status"` (WCAG 2.2 SC 4.1.3, AA).
- **Exceptions:** When shared code cannot tell whether the action was a create or an edit, neutral wording (saved) is better than a wrong verb; a created message after an edit is exactly the mismatch this rule guards against. Greeting the person by name suits a confirmation addressed to a customer (weak, one demonstration); in a back-office tool where people confirm their own entry it adds nothing.
- **How to apply:**
  - Make the API that creates or changes a record return what the message needs (the assigned number, the final amount). If it returns nothing, fix the backend rather than fall back to generic text.
  - Give the shared notification or dialog component parameters, so each action passes its identifier and amount instead of each screen building strings.
  - Write one complete sentence per record type and verb in each locale. In gendered languages such as Hebrew and Arabic the verb agrees with the noun, so never compose a generic `{entity} + verb` template.
  - Format money with a locale-aware currency formatter (for example `Intl.NumberFormat`), never by concatenating a symbol to a fixed-decimal number.
  - In RTL locales, wrap a composite identifier (year/number, a code with a hyphen or slash) in Unicode isolates (U+2068 ... U+2069), or in a `<bdi>` element where the message allows markup. A currency value from a locale formatter already carries its own direction marks (NUM-08).
  - A delete reports a delete; it never shows a generic saved message.
- **How to check:** In code, the success call in each approve, cancel, archive and delete handler uses a message whose verb matches the handler; messages for records with an assigned number interpolate it; amounts reach the message through the currency formatter; every new message exists in every locale. In the running UI, perform each action and read the message: it names what ran and which record.

### FBK-02 · Report success only after the server has answered

- **Rule:** For an irreversible, money-moving or server-numbered operation (placing an order, paying, submitting a financial document, approving, cancelling), show success only after the awaited request has resolved. Never show the success message first. Block a repeated submission on the client and make the operation idempotent on the server. The busy state of the commit button itself: see ACT-05.
- **Why:** A doubtful user taps again, and a button that accepts the extra tap risks a duplicate payment. Taking back a success the user has already acted on is worse than a short visible wait. FBK-11 carves out the low-risk cases where an optimistic update is fine.
- **Research:** Supported - [NN/g: Response Times: The 3 Important Limits](https://www.nngroup.com/articles/response-times-3-important-limits/), [GOV.UK Design System: Button (preventDoubleClick)](https://design-system.service.gov.uk/components/button/), [gov.gr design system: Button](https://guide.services.gov.gr/docs/components/button). Past about 1 s feedback is needed; GOV.UK ships a double-click guard, and gov.gr warns that a client-side guard needs a server-side counterpart (an idempotent save). WCAG SC 3.3.4 Error Prevention (Legal, Financial, Data) (AA) independently supports never being optimistic with financial submissions.
- **Exceptions:** Frequent, low-risk, reversible changes can skip the wait (FBK-11). A client-side guard never replaces a server-side duplicate check.
- **How to apply:**
  - Every commit handler awaits the request and shows success only after it resolves; on failure it shows the error and leaves the user's input intact.
  - Put the double-submit guard in the shared submit button or form component so every screen gets it.
  - A commit started from a menu item, a link or a keyboard shortcut has no button to make busy: guard the handler with an in-flight flag so a second activation returns early, and give the shared menu component a way to show progress.
  - Send an idempotency key, or rely on an equivalent server-side duplicate check, with payments, orders and document submissions.
- **How to check:** In code, no success notification precedes the awaited request, and menu-commit handlers return early while a request is in flight. In the running UI, throttle the network and double-click submit and a menu commit: the network panel shows one request each. Replaying the same submission against the server does not create a second record or charge.

### FBK-03 · Delay the loader, hold it, and keep the old rows meanwhile

- **Rule:** When a list, panel or detail view loads (first load or reload):
  - show no loading indicator for responses that come back quickly; about 300 ms is a common choice and research would accept a longer delay, so set one shared value for the whole product;
  - once an indicator has appeared, keep it for a minimum time (about 500 ms is common) so it does not flash;
  - on a reload, keep the previous rows visible until the new ones replace them;
  - never show the empty or no-data text while a request is in flight (STA-01).
- **Why:** A loader that flashes for a frame on a fast response reads as a glitch, not information. Blanking and refilling a list makes it blink. A loader held for a minimum time reads as a deliberate loading state.
- **Research:** Partial - [NN/g: Progress Indicators Make a Slow System Less Insufferable (Sherwin 2014)](https://www.nngroup.com/articles/progress-indicators/), [GitHub Primer: Loading](https://primer.style/ui-patterns/loading/), [W3C: ARIA22 role=status](https://www.w3.org/WAI/WCAG22/Techniques/aria/ARIA22). NN/g says a looping animation distracts for anything under 1 s, and Primer says not to show a loading state under 1 s. Firefox's Acorn design system uses 200 ms / 400 ms (from a search snippet; the page could not be fetched). So 300/500 sits inside the practitioner range, but no study backs it. Searching and result-count texts are status messages (WCAG SC 4.1.3, AA): a zero-results text with no status role is failure F103, and the list region should carry `aria-busy` while it reloads.
- **Exceptions:** Filtering rows already in memory (a quick-search box, client-side filtering of a loaded page) is instant and never needs a loader.
- **How to apply:**
  - Implement the delay and the hold once, in the shared list component or data-fetching layer. Screens add no spinner, overlay or timer of their own.
  - Disabling the control that started the request while it runs is fine (ACT-05); it is not a loading visual.
  - Never assign an empty result to the list before the request resolves.
  - Set `aria-busy="true"` on the region while it reloads, and announce the outcome (searching, n results, no results) through a status region.
  - Write the chosen delay and hold values into the design spec so design and build agree.
- **How to check:** In code, no screen-level loader timers or spinners; data is not cleared before a request resolves; the list region toggles `aria-busy`. In the running UI, throttle the network: fast responses show no flash, slow ones show a loader that does not blink, old rows stay until replaced, and a screen reader announces the result count.

### FBK-04 · Skeleton when the layout is known, neutral spinner when the response decides it

- **Rule:** Choose the loading state by whether the final layout is known before the data arrives:
  - Known (a table's columns, a card grid, fixed dashboard tiles, a product-page template): preview that layout while loading. For a list this means the first load into an empty frame; a reload keeps its old rows (FBK-03).
  - Decided by the response (record found or not found, draft or approved, allowed or denied, a balance page or an offer page): show a layout-neutral spinner. Alternatively, render the shared shell first and wait only in the area that varies, or fetch which variant applies first and then show its matching skeleton.
- **Why:** A skeleton commits to a shape. When the real content differs, the screen jumps and the skeleton has misled the user. The claim that a structural preview makes the same wait feel shorter is weak and contested (FBK-12), so the rule rests on avoiding the jump, not on felt speed.
- **Research:** Partial - [NN/g: Skeleton Screens 101 (Tankala 2023)](https://www.nngroup.com/articles/skeleton-screens/), [GitHub Primer: Loading](https://primer.style/ui-patterns/loading/), [Mejtoft, Långström & Söderström, ECCE 2018](https://doi.org/10.1145/3232078.3232086). NN/g reserves skeletons for full-page loads and spinners for a single module, and says a skeleton follows the final structure; Primer reserves skeletons for large content areas and warns against layout shift. The response-decides-the-layout criterion is a fair synthesis that no source states in those words. The perceived-speed benefit is not firm: Mejtoft et al. report a higher average, but secondary accounts say it was not significant, and the often-repeated up-to-30% figure is not supported. Announce loading once for a group of placeholders, not per bar.
- **Exceptions:** Short actions (save, approve, pay) use the button's busy state (ACT-05), not a skeleton.
- **How to apply:**
  - Keep loading, not found, failed and loaded as distinct values in each view's state (an explicit status field, or separate values for loading and not found), so the right visual can attach.
  - Put loading visuals in the shared components (list, card list, form panel, detail layout, wizard shell), not in individual screens.
  - For a view whose content depends on the record's status, render the stable frame (header, title, tabs) at once and show the spinner only in the area that varies.
- **How to check:** In code, no view uses one value for both loading and not found, and no skeleton is drawn for a view whose layout depends on the response. In the running UI, throttle the network and compare the placeholder with the loaded screen for a jump; open a record that does not exist and a record in each status.

### FBK-05 · End a multi-step flow on a completion that names the result and offers the next step

- **Rule:** After the final commit of a multi-step flow (checkout, booking, sign-up, a document wizard), show a completion state: a dedicated success screen, or a dialog that stays until the user dismisses it. It:
  - names what was created: the reference number, and the amount, date or time window where they matter;
  - says what happens next;
  - offers the likely follow-ups with one clear primary (track the order, print, create another, open the record, back to the list, resume the task that was interrupted) and a way to keep a record (print, download, email, add to calendar).

  A follow-up started from there confirms again with its concrete result. Optional extras are offered only after success, reuse what was already entered, ask for at most one field, and always have a plain way to decline. Never navigate away while the success message is still opening.
- **Why:** A dead-end message ends the interaction, and with nothing to do next the user leaves. Offering the follow-up while intent is high captures it. A primary button that names the interrupted task brings the user straight back to it. Concrete details such as date and time make the result checkable, and a keep action lets the user hold on to it. After success the user is no longer blocked, so an optional offer costs little (inference).
- **Research:** Supported - [GOV.UK Design System: Confirmation pages](https://design-system.service.gov.uk/patterns/confirmation-pages/), [Baymard: Order confirmation page](https://baymard.com/blog/order-confirmation-page), [NN/g: Designing for Long Waits and Interruptions (Kaplan 2021)](https://www.nngroup.com/articles/designing-for-waits-and-interruptions/). GOV.UK requires a reference number, what happens next, links to likely next tasks and a way to keep a record; Baymard puts optional offers only after the transaction; NN/g says success messages should stay until dismissed and carry the outcome.
- **Exceptions:** When a follow-up is always required (a receipt that must be printed every time), it may run automatically; the completion state then confirms it instead of offering it (inference). Leaving the flow after the final step is fine (FBK-07).
- **How to apply:**
  - Build the completion once, in the shared wizard or checkout shell, so every flow gets it.
  - Have the final submit return the assigned number, so the shell can show it.
  - If the completion is a dialog, wait for it to be dismissed (await its result) before navigating; a dialog that opens while the page changes beneath it is easily missed.
  - Sequence background follow-ups (generating a document, starting a print) so they do not raise a second overlay behind the success state.
  - Reuse existing labels for follow-up buttons, and keep exactly one primary.
- **How to check:** In code, no flow shows a second success message after the shell's own, and navigation waits until the success state is dismissed. In the running UI, complete the flow: the completion names the record and its number, offers at least one next step, stays until dismissed, and a screen reader announces it.

### FBK-06 · Confirm durably and in place, never by a vanishing toast alone

- **Rule:** Never confirm a state-changing action only with a short, self-dismissing message. Confirm it with its durable result where the user acted: the new row, the updated count or running total, the item visible in a cart panel that stays open. A non-modal toast or snackbar may accompany that result. A snackbar that carries an Undo is a valid pattern (SAF-09) when it shows how long it remains, meets WCAG 2.2.1 (it does not auto-dismiss while it carries an action, or its time can be extended; SAF-10), is announced as a status message, and is never used for an error the user must act on. Keep a blocking success modal for the end of a significant flow (FBK-05), not for frequent saves.
- **Why:** A confirmation that stays gives certainty, and after a save the user wants proof the effort was kept. A modal on every save is the opposite failure: it interrupts, and users learn to dismiss it unread.
- **Research:** Supported - [NN/g: Adding an Item to a Shopping Cart (Laubheimer 2018)](https://www.nngroup.com/articles/cart-feedback/), [NN/g: Modal & Nonmodal Dialogs](https://www.nngroup.com/articles/modal-nonmodal-dialog/), [GitHub Primer: Accessible toasts](https://primer.style/accessibility/toasts/). NN/g reserves modals for critical or irreversible moments and warns that overuse trains users to ignore them, so a blocking modal on every save is not the cure. Whether an auto-dismissing informational toast fails WCAG SC 2.2.1 is still disputed. An in-place total change should be announced as a status message (SC 4.1.3, AA), or screen-reader users get no confirmation.
- **Exceptions:** An error that needs action never goes in a toast; it belongs inline or in a dialog.
- **How to apply:**
  - Make sure the durable result is visible next to where the user is working: keep the new row in view, update the total beside the list, and briefly highlight what changed.
  - Announce changes to a total or count through a status region in the shared totals component.
  - A brief state change on the button that triggered the add (a check and an added label) is a demonstrated in-place channel. Keep it short, return the button to its action label, and announce it. It supplements the durable result; it does not replace it.
  - Put toast timing, announcement and the no-errors rule in the shared notification component, so individual screens cannot get them wrong.
- **How to check:** In code, no state change is confirmed only by an auto-dismissing toast; a toast with an action does not auto-dismiss (or offers more time); toasts render in a polite live region; errors that need action are not sent to the toast channel. In the running UI, add an item, look away for three seconds, then look back: it is still obvious that it worked.

### FBK-07 · Stay in place after intermediate adds; leave only after the final step

- **Rule:** When people add several items in a row (cart items, document lines, payment methods, items moved between two lists), keep them on the same screen with their position, filters and context. Move on to the next stage only after the action that normally ends the task. After a side flow, return the user to the task that was interrupted, with a primary button naming it. When the final step returns to a list, restore that list's filters, page and scroll (NAV-08).
- **Why:** Redirecting after every add makes users go back, scroll and find their place each time. A single-item user wants to move on anyway, so a jump after the final step costs nothing. After a side flow, returning straight to the interrupted task saves searching for it.
- **Research:** Supported - [NN/g: Adding an Item to a Shopping Cart (Laubheimer 2018)](https://www.nngroup.com/articles/cart-feedback/), [NN/g: Visibility of System Status](https://www.nngroup.com/articles/visibility-system-status/). Returning to an interrupted task fits general flow guidance; no study of that specific point was found. A new row that does not match the active filter will not appear after a reload, so the user loses the in-place confirmation this rule depends on.
- **Exceptions:** A redirect is fine when the add is normally the last step.
- **How to apply:**
  - After an add or a move, do not navigate, switch steps or collapse the current step.
  - After saving from a panel opened over a list, reload with the user's current criteria. Reset filters only when the task really requires it, and say so.
  - Restoring a list's state on return belongs in the shared navigation or list layer, not in each screen.
  - When a newly added record does not match the active filter, tell the user it was saved but is hidden by the filter, or keep it pinned until the next search.
- **How to check:** In code, after-add handlers do not navigate or change steps, and a reload after save reuses the current criteria. In the running UI, filter and scroll a list, add three items, and confirm position and filters are kept; complete the flow and confirm the list comes back as it was left.

### FBK-08 · Give the verdict, the reason with its figures, and one way forward

- **Rule:** When feedback reports a result or a refusal, it contains:
  - the verdict;
  - the reason, worded per WRD-07 (cause then fix, about two sentences), carrying the concrete figures (both amounts and the difference);
  - where space allows, a small visual comparison of the two figures;
  - one primary way to continue;
  - a secondary way to deeper help, only when a help target exists.
- **Why:** A reason teaches, while a bare verdict leaves the person guessing. The explanation lands at the moment of interest. Help placed inside the feedback is one step away exactly when the question comes up.
- **Research:** Supported - [NN/g: Error-Message Guidelines (Neusesser & Sunwall 2023)](https://www.nngroup.com/articles/error-message-guidelines/), [GOV.UK Design System: Error message](https://design-system.service.gov.uk/components/error-message/). Describe the exact problem, offer a remedy, and link to help sparingly; avoid vague words like invalid. Limiting the message to one primary way on is not stated as such by any source. When a refusal concerns user input, WCAG SC 3.3.1 (A) and SC 3.3.3 (AA) apply. Identifiers and composite values inside Hebrew or Arabic sentences need bidi isolation; a currency value from a locale formatter already carries its own direction marks (NUM-08, WRD-10).
- **Exceptions:** The structure was designed for success feedback; extending it to refusals is an adaptation. A refusal about a single field belongs next to that field, not in a dialog (see the validation chapter). A failed request is reported once, in one channel.
- **How to apply:**
  - Give the shared dialog component variants for the common refusals: an amount mismatch (two labelled amounts and the difference computed for the user, all formatted by the currency formatter with thousands separators) and missing data (an intro naming what is missing and a hint naming where to fix it). Let both take parameters, so a figure can appear in the text.
  - Keep a single primary button. Add a help link only when there is a real help page or article to link to.
  - In learning products only, asking a quick check question before revealing an answer, then confirming with a one-sentence reason, can help (the testing effect).
- **How to check:** In code, a refusal that compares two totals passes both amounts (and the difference) to the message, and no amount is formatted by string concatenation. In the running UI, trigger each refusal: the message names the cause, shows the figures, and offers one way forward.

### FBK-09 · Show a calm positive state when a running total reaches its target

- **Rule:** When a running sum reaches its target, switch the difference or progress indicator to a calm success state: an icon, wording and the updated figures. Examples: a payment covers the balance, a deposit equals the selected items, the remainder reaches zero, a cart crosses a free-shipping threshold. Do not signal only when the sums are wrong. Never use colour alone. Celebration effects such as confetti suit a consumer milestone at most, never a bookkeeping or professional tool, and always honour reduced-motion settings.
- **Why:** Clear feedback confirms that the goal was reached and that the value is exactly what the user meant. Otherwise the user only ever learns about mismatches.
- **Research:** Supported - [Baymard: Usability Testing of Inline Form Validation](https://baymard.com/blog/inline-form-validation), [A List Apart: Inline Validation in Web Forms (Wroblewski 2009)](https://alistapart.com/article/inline-validation-in-web-forms/), [NN/g: Indicators, Validations, and Notifications](https://www.nngroup.com/articles/indicators-validations-notifications/). Positive validation gives a sense of progress and spares re-checking; Wroblewski found success messages confuse only when the system cannot know a value is correct, and a sum equal to its target is something it does know. NN/g says to use success indicators sparingly. WCAG SC 1.4.1 (A) needs the icon and wording, not green alone; SC 1.4.11 (AA) applies to the icon; the change to balanced should be announced (SC 4.1.3, AA). A success colour that does not follow the theme is a dark-mode contrast risk.
- **Exceptions:** Do not show a positive state for a value the system cannot know is correct (a name, an address); confirm only what can be verified.
- **How to apply:** Build the balanced state into the shared totals or progress component, with a success token that adapts to light and dark themes, an icon, wording in every locale (gender-neutral in Hebrew and Arabic), and an announcement through a status region. Screens do not add their own colours for it.
- **How to check:** In code, the balanced state uses theme tokens, not colour literals, and carries text, not only colour. In the running UI, bring the difference to zero and back: the state changes visibly with an icon and words, a screen reader announces it, and contrast holds in dark mode.

### FBK-10 · Make loading placeholders follow the real layout, one design per shared component

- **Rule:** A skeleton follows the loaded layout: the same positions, column widths and row height, with bars aligned to the inline start (logical start/end properties, so it mirrors in RTL locales). It fills the visible area with rows rather than promising a row count, which cannot be known before the response. Use shapes by content type: short bars for dates and amounts, longer bars for names and text, circles for avatars, blocks for media, gauges and cards. Each shared component gets its own skeleton (table rows, card list, form panel, detail cards). Totals show neutral bars, never a placeholder figure such as 0.00. Any shimmer honours reduced motion and stops when loading ends.
- **Why:** When the placeholder matches, the user pre-reads the structure and nothing shifts when content arrives; any mismatch shows up as a jump.
- **Research:** Partial - [NN/g: Skeleton Screens 101 (Tankala 2023)](https://www.nngroup.com/articles/skeleton-screens/), [W3C WAI: Understanding SC 2.2.2 Pause, Stop, Hide](https://www.w3.org/WAI/WCAG21/Understanding/pause-stop-hide.html), [W3C i18n: Structural markup and right-to-left text](https://www.w3.org/International/questions/qa-html-dir). NN/g says skeletons mimic the final layout with content-type shapes, rejects frame-only skeletons, and notes that shimmer can distract or cause accessibility problems. No source requires an exact row count, the shape-alone claim has no source, and the perception benefit is contested (FBK-04, FBK-12). Auto-starting shimmer that runs over 5 s falls under SC 2.2.2 (A); honouring `prefers-reduced-motion` is the usual technique (SC 2.3.3, AAA). W3C i18n supports start/end over left/right.
- **Exceptions:** Where the layout is not known in advance, use FBK-04's spinner instead.
- **How to apply:**
  - Build skeletons once, in the shared list, card list, form panel, detail and wizard components, with one loading announcement per group of placeholders rather than one per bar.
  - Keep the real headers, column titles and section titles; grey bars stand in only for values.
  - Where a list switches to cards on small screens, provide both skeletons.
  - In a continuously scrolling feed that fetches more over the network, show the next item's skeleton at the end of the list before it arrives (demonstration, weak). A list that pages data already in memory has no wait to cover.
- **How to check:** In code, no skeleton markup or shimmer styles live inside individual screens; skeleton styles use logical properties; shimmer stops under `prefers-reduced-motion`. In the running UI, throttle the network and compare screenshots of the skeleton and the loaded screen: nothing shifts. Switch to an RTL locale: the bars start on the right.

### FBK-11 · Optimistic updates only for frequent, low-risk, reversible changes

- **Rule:** Show a result before the server confirms it only for frequent, low-risk, reversible actions that almost always succeed: sending a chat message, liking or starring, toggling a non-money flag, adding a note, ticking a settings checkbox, adding to a wishlist. The trigger returns to idle at once instead of showing a blocking spinner. Mark the item with a small, quiet pending sign until the server confirms. If the call fails, keep the user's change on the item, flag that item in the error style and offer a retry in place. Never do this for payments, orders, money documents, server-numbered records or anything that prints (FBK-02, ACT-05).
- **Why:** A spinner on the trigger makes the user watch a round trip whose outcome is almost always success. The pending sign stays honest about the real state without demanding attention. On failure, retyping is costly, and the error sits where the user's attention already is.
- **Research:** Partial - [React: useOptimistic](https://react.dev/reference/react/useOptimistic), [NN/g: Response Times: The 3 Important Limits](https://www.nngroup.com/articles/response-times-3-important-limits/). The mechanism is documented (a per-item pending flag; fall back and show the error on failure), and the 0.1 s limit for an instant feel motivates it. Limiting optimism to frequent, low-risk, reversible actions is consistent practitioner consensus, but no NN/g, Baymard or peer-reviewed study of optimistic UI was found. WCAG SC 3.3.4 (AA) supports excluding money documents. A rollback or failure must be announced (SC 4.1.3, AA), and the pending sign needs a text alternative.
- **Exceptions:** Money, server-numbered records and anything that prints follow FBK-02 and ACT-05. For a toggle in a table row, reverting the row on failure instead of keeping the change is an acceptable variant.
- **How to apply:** Build the pending marker, failure flag and retry once, in the shared list or data layer (React's `useOptimistic` is one example of the mechanism), so screens only declare which actions are optimistic. Keep the user's input on failure. Give the pending and failed signs text alternatives, and announce failures.
- **How to check:** In code, optimistic updates are limited to declared low-risk actions; no money or numbered record is shown as saved before its request resolves; failures restore or flag the item and are announced. In the running UI, go offline and perform an optimistic action: the item shows pending, then failed with a retry, and the input is not lost.

### FBK-12 · A skeleton changes how a wait feels, not how long it is

- **Rule:** Treat loading placeholders as a perception aid only, and keep fixing slow requests. A wait over about 10 s needs a percent-done indicator or a time estimate, whatever the placeholder.
- **Why:** Two variants can take the same 2.0 s while only the felt wait changes.
- **Research:** Supported - [NN/g: Skeleton Screens 101 (Tankala 2023)](https://www.nngroup.com/articles/skeleton-screens/), [Mejtoft, Långström & Söderström, ECCE 2018](https://doi.org/10.1145/3232078.3232086), [NN/g: Response Times: The 3 Important Limits](https://www.nngroup.com/articles/response-times-3-important-limits/). NN/g says skeletons "do not replace performance-optimization efforts". Even the perception gain is uncertain (Mejtoft et al. report a higher average that secondary accounts call not significant; a 2017 Viget study reportedly found the opposite, unverified), which strengthens the rule. Over 10 s, percent-done feedback is needed; that applies to slow report, export and import jobs as well as lists.
- **Exceptions:** None stated.
- **How to apply:** Log a slow request as a performance issue, not as a loading-visual task. For operations that can exceed about 10 s, show percent done or an estimate, and offer to continue in the background (FBK-13).
- **How to check:** Judgement. In the running UI, time the slowest common loads; anything over about 10 s shows progress or an estimate.

### FBK-13 · For work finished later, say who handles it, when, and where the result appears

- **Rule:** When an operation is accepted but finishes later, say who or what handles it, when to expect the result, and where it will appear, instead of a vague acknowledgement. On the receiving side, route the request to its owner at once with enough context to act, so the promised time can be kept.
- **Why:** A named owner and a time promise replace uncertainty with an expectation the user can rely on. A fast, context-rich hand-off is what makes a fast response possible.
- **Research:** Supported - [GOV.UK Design System: Confirmation pages](https://design-system.service.gov.uk/patterns/confirmation-pages/), [NN/g: Designing for Long Waits and Interruptions (Kaplan 2021)](https://www.nngroup.com/articles/designing-for-waits-and-interruptions/), [GitHub Primer: Loading](https://primer.style/ui-patterns/loading/). GOV.UK requires what happens next and when; NN/g and Primer treat work over about 10 s as a background task with an estimate and a salient completion message.
- **Exceptions:** None stated. A card with a real person's photo suits consumer service; in an internal tool, a team or process name and a time are enough.
- **How to apply:**
  - Write the confirmation for deferred work with three facts: the owner (a person, team or process), a realistic time (reply time, shipping window, ready in about n minutes), and where the result will appear (email, notifications, a downloads page, the order page).
  - For long jobs (exports, imports, batch runs, report builds), offer background processing with percent done and a clear completion notice that links to the result.
  - Notify whoever must act on an inbound request immediately, with the request's details and a direct way to respond.
- **How to check:** Judgement. In the running UI, submit each deferred operation and read the confirmation for owner, time and location; check that the completion notice links to the result.

### FBK-14 · Echo a chosen date range back in words, with its length

- **Rule:** After a date range is chosen, echo it back as a formatted range with its length (days, or nights for stays). Add weekday names where they matter, as in bookings and travel; a filter needs the dates and, at most, the day count.
- **Why:** It confirms the selection without re-reading the calendar.
- **Research:** Not checked.
- **Exceptions:** None stated.
- **How to apply:** Build the echo once, in the shared date-range picker and in the filter-chip component that displays an active range; do not re-format it on each screen. Format dates with the locale's date formatter, write the day count as a plural-aware message (Arabic has dual and few/many forms), and in RTL locales isolate each date so the range reads in the right order.
- **How to check:** In code, range text comes from one shared formatter. In the running UI, pick a range in each locale, including an RTL one: the dates read in order, and the count reads correctly for one day, two days and many days.

### FBK-15 · Inline notices look like status messages, not promo strips

- **Rule:** Inline notices (in a form step, above a list, inside a panel) look like plain status messages placed next to the content they concern: an icon, a short title, an optional hint, and a tone from the shared set (info, success, warning, error). Never style important content like a coloured promotional strip or banner. How the notice looks is owned by LAY-17.
- **Why:** Banner blindness: people learn to route their eyes around anything that looks like an ad.
- **Research:** Not checked.
- **Exceptions:** None stated. Weak: the evidence is about store homepages, and transferring it to inline notices is an inference.
- **How to apply:** Provide one shared notice component with all four tones as theme tokens; screens use it and do not restyle it locally. Convey tone with an icon and text as well as colour. Announce a notice that appears dynamically through a status region.
- **How to check:** In code, no screen-level notice styles or colour literals. In the running UI, notices sit beside the content they describe and do not look like ads or carousels.

## Tensions between approaches

- **Optimistic update or busy button.** Optimistic UI argues against a spinner on the trigger; a pay button needs one. What decides it: is the action frequent, low-risk and almost always successful, and also reversible and not server-numbered? Then optimistic (FBK-11); otherwise success only after the server answers (FBK-02) with a busy button (ACT-05). Money always falls in the second group.
- **Skeleton or spinner.** Skeletons are often recommended, but a skeleton can also mislead the user. What decides it: is the layout known before the response arrives (FBK-04)?
- **Navigate after success or stay.** A payment moves the user forward to a confirmation; an add-to-cart should not leave the page. What decides it: was the action the final step of the task or an intermediate one (FBK-07)?
- **Delay the loader or show a skeleton at once.** One approach shows nothing under 300 ms; another shows a skeleton from the first moment. NN/g's skeleton article warns that a skeleton on a very quick load feels jarring, which favours waiting.
- **The loader's delay value.** A common choice is 300 ms / 500 ms; NN/g and Primer put the no-indicator threshold near 1 s; Firefox Acorn uses 200 ms / 400 ms. FBK-03 keeps the principle and leaves the value to the team.
- **The confirmation channel.** Products use a toast, a persistent side panel, a button state and a full success screen. They fit together by role: intermediate adds confirm in place (FBK-06), a reversible action may add a snackbar with Undo (SAF-09), and the end of a significant flow gets a completion state (FBK-05).
- **A modal for every save (common practice against research).** Some products confirm every save with a blocking success dialog. NN/g reserves modals for critical or irreversible moments and warns that overuse trains users to ignore them; FBK-06 favours in-place confirmation for frequent saves.
- **Auto-dismissing toasts and WCAG 2.2.1.** Whether an informational toast that disappears on its own fails Timing Adjustable is disputed; a toast that carries an action clearly needs time the user controls (Material 3 / Flutter stopped auto-dismissing such snackbars, see SAF-10).

## Open questions a team should decide

- What loader delay and minimum display time does the product use: 300 ms / 500 ms, or a longer delay nearer NN/g's and Primer's 1 s? Where is it implemented once (list component, data layer)?
- For list pages, a skeleton or a load indicator over the existing frame? Does a skeleton also wait out the delay?
- How are frequent saves confirmed: in place plus a status message, a toast, or a dialog? Which actions get a snackbar with Undo?
- Is the end of each multi-step flow a dedicated success screen or a persistent dialog, and which follow-up actions does each flow offer?
- After an add under an active filter, the new record may not appear: should the message say so, should the record stay pinned, or should the reload widen the filter?
- Does the shared totals component get a balanced state, and does the success colour follow the theme?
- Which actions, if any, qualify for optimistic updates?
- Is there a help target (help centre, articles) that refusal messages can link to?
- Should date-range filters show the day count?
