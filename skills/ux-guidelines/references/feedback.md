# Feedback & system status

Part of the ux-guidelines skill · rule prefix `FBK` · each rule's Research line says how well published research backs it.

This chapter covers how a product tells people that something worked, is still working, or could not be done: success messages, what happens after a commit, loading indicators and skeletons, optimistic updates and inline notices. The busy state of a commit button belongs to the actions chapter (ACT-05), the state an empty list shows belongs to the states chapter (STA-01), and message wording belongs to the words chapter (WRD-07).

## Rules

### FBK-01 · Name the exact action and the record it touched

- **Rule:** When an action succeeds, the message names the action that actually ran (created, updated, approved, cancelled, archived, deleted). Never reuse a generic success text for a specific action. When the record has an identity the user will check or quote later, the message names that too: the reference or order number the server assigned, the item and its variant, and the key amount, date or time window. After a delete or a move, say where the item went (moved to trash, archived) so the user knows whether it can be recovered.
- **Research:** Supported
- **Exceptions:** When shared code cannot tell whether the action was a create or an edit, neutral wording (saved) is better than a wrong verb; a created message after an edit is exactly the mismatch this rule guards against. Greeting the person by name suits a confirmation addressed to a customer (weak, one demonstration); in a back-office tool where people confirm their own entry it adds nothing.
- **How to check:** In code, the success call in each approve, cancel, archive and delete handler uses a message whose verb matches the handler; messages for records with an assigned number interpolate it; amounts reach the message through the currency formatter; every new message exists in every locale. In the running UI, perform each action and read the message: it names what ran and which record.

### FBK-02 · Report success only after the server has answered

- **Rule:** For an irreversible, money-moving or server-numbered operation (placing an order, paying, submitting a financial document, approving, cancelling), show success only after the awaited request has resolved. Never show the success message first. Block a repeated submission on the client and make the operation idempotent on the server. The busy state of the commit button itself: see ACT-05.
- **Research:** Supported
- **Exceptions:** Frequent, low-risk, reversible changes can skip the wait (FBK-11). A client-side guard never replaces a server-side duplicate check.
- **How to check:** In code, no success notification precedes the awaited request, and menu-commit handlers return early while a request is in flight. In the running UI, throttle the network and double-click submit and a menu commit: the network panel shows one request each. Replaying the same submission against the server does not create a second record or charge.

### FBK-03 · Delay the loader, hold it, and keep the old rows meanwhile

- **Rule:** When a list, panel or detail view loads (first load or reload):
  - show no loading indicator for responses that come back quickly; the source uses about 300 ms and research would accept a longer delay, so set one shared value for the whole product;
  - once an indicator has appeared, keep it for a minimum time (the source uses about 500 ms) so it does not flash;
  - on a reload, keep the previous rows visible until the new ones replace them;
  - never show the empty or no-data text while a request is in flight (STA-01).
- **Research:** Partial
- **Exceptions:** Filtering rows already in memory (a quick-search box, client-side filtering of a loaded page) is instant and never needs a loader.
- **How to check:** In code, no screen-level loader timers or spinners; data is not cleared before a request resolves; the list region toggles `aria-busy`. In the running UI, throttle the network: fast responses show no flash, slow ones show a loader that does not blink, old rows stay until replaced, and a screen reader announces the result count.

### FBK-04 · Skeleton when the layout is known, neutral spinner when the response decides it

- **Rule:** Choose the loading state by whether the final layout is known before the data arrives:
  - Known (a table's columns, a card grid, fixed dashboard tiles, a product-page template): preview that layout while loading. For a list this means the first load into an empty frame; a reload keeps its old rows (FBK-03).
  - Decided by the response (record found or not found, draft or approved, allowed or denied, a balance page or an offer page): show a layout-neutral spinner. Alternatively, render the shared shell first and wait only in the area that varies, or fetch which variant applies first and then show its matching skeleton.
- **Research:** Partial
- **Exceptions:** Short actions (save, approve, pay) use the button's busy state (ACT-05), not a skeleton. The shared-shell and two-phase options come from a commenter, not the author.
- **How to check:** In code, no view uses one value for both loading and not found, and no skeleton is drawn for a view whose layout depends on the response. In the running UI, throttle the network and compare the placeholder with the loaded screen for a jump; open a record that does not exist and a record in each status.

### FBK-05 · End a multi-step flow on a completion that names the result and offers the next step

- **Rule:** After the final commit of a multi-step flow (checkout, booking, sign-up, a document wizard), show a completion state: a dedicated success screen, or a dialog that stays until the user dismisses it. It:
  - names what was created: the reference number, and the amount, date or time window where they matter;
  - says what happens next;
  - offers the likely follow-ups with one clear primary (track the order, print, create another, open the record, back to the list, resume the task that was interrupted) and a way to keep a record (print, save a copy, email, add to calendar).

  A follow-up started from there confirms again with its concrete result. Optional extras are offered only after success, reuse what was already entered, ask for at most one field, and always have a plain way to decline. Never navigate away while the success message is still opening.
- **Research:** Supported
- **Exceptions:** When a follow-up is always required (a receipt that must be printed every time), it may run automatically; the completion state then confirms it instead of offering it (inference). Leaving the flow after the final step is fine (FBK-07).
- **How to check:** In code, no flow shows a second success message after the shell's own, and navigation waits until the success state is dismissed. In the running UI, complete the flow: the completion names the record and its number, offers at least one next step, stays until dismissed, and a screen reader announces it.

### FBK-06 · Confirm durably and in place, never by a vanishing toast alone

- **Rule:** Never confirm a state-changing action only with a short, self-dismissing message. Confirm it with its durable result where the user acted: the new row, the updated count or running total, the item visible in a cart panel that stays open. A non-modal toast or snackbar may accompany that result. A snackbar that carries an Undo is a valid pattern (SAF-09) when it shows how long it remains, meets WCAG 2.2.1 (it does not auto-dismiss while it carries an action, or its time can be extended; SAF-10), is announced as a status message, and is never used for an error the user must act on. Keep a blocking success modal for the end of a significant flow (FBK-05), not for frequent saves.
- **Research:** Supported
- **Exceptions:** An error that needs action never goes in a toast; it belongs inline or in a dialog.
- **How to check:** In code, no state change is confirmed only by an auto-dismissing toast; a toast with an action does not auto-dismiss (or offers more time); toasts render in a polite live region; errors that need action are not sent to the toast channel. In the running UI, add an item, look away for three seconds, then look back: it is still obvious that it worked.

### FBK-07 · Stay in place after intermediate adds; leave only after the final step

- **Rule:** When people add several items in a row (cart items, document lines, payment methods, items moved between two lists), keep them on the same screen with their position, filters and context. Move on to the next stage only after the action that normally ends the task. After a side flow, return the user to the task that was interrupted, with a primary button naming it. When the final step returns to a list, restore that list's filters, page and scroll (NAV-08).
- **Research:** Supported
- **Exceptions:** A redirect is fine when the add is normally the last step.
- **How to check:** In code, after-add handlers do not navigate or change steps, and a reload after save reuses the current criteria. In the running UI, filter and scroll a list, add three items, and confirm position and filters are kept; complete the flow and confirm the list comes back as it was left.

### FBK-08 · Give the verdict, the reason with its figures, and one way forward

- **Rule:** When feedback reports a result or a refusal, it contains:
  - the verdict;
  - the reason, worded per WRD-07 (cause then fix, about two sentences), carrying the concrete figures (both amounts and the difference);
  - where space allows, a small visual comparison of the two figures;
  - one primary way to continue;
  - a secondary way to deeper help, only when a help target exists.
- **Research:** Supported
- **Exceptions:** The sources show success-verdict feedback; extending the structure to refusals is an adaptation. A refusal about a single field belongs next to that field, not in a dialog (see the validation chapter). A failed request is reported once, in one channel.
- **How to check:** In code, a refusal that compares two totals passes both amounts (and the difference) to the message, and no amount is formatted by string concatenation. In the running UI, trigger each refusal: the message names the cause, shows the figures, and offers one way forward.

### FBK-09 · Show a calm positive state when a running total reaches its target

- **Rule:** When a running sum reaches its target, switch the difference or progress indicator to a calm success state: an icon, wording and the updated figures. Examples: a payment covers the balance, a deposit equals the selected items, the remainder reaches zero, a cart crosses a free-shipping threshold. Do not signal only when the sums are wrong. Never use colour alone. Celebration effects such as confetti suit a consumer milestone at most, never a bookkeeping or professional tool, and always honour reduced-motion settings.
- **Research:** Supported
- **Exceptions:** Do not show a positive state for a value the system cannot know is correct (a name, an address); confirm only what can be verified.
- **How to check:** In code, the balanced state uses theme tokens, not colour literals, and carries text, not only colour. In the running UI, bring the difference to zero and back: the state changes visibly with an icon and words, a screen reader announces it, and contrast holds in dark mode.

### FBK-10 · Make loading placeholders follow the real layout, one design per shared component

- **Rule:** A skeleton follows the loaded layout: the same positions, column widths and row height, with bars aligned to the inline start (logical start/end properties, so it mirrors in RTL locales). It fills the visible area with rows rather than promising a row count, which cannot be known before the response. Use shapes by content type: short bars for dates and amounts, longer bars for names and text, circles for avatars, blocks for media, gauges and cards. Each shared component gets its own skeleton (table rows, card list, form panel, detail cards). Totals show neutral bars, never a placeholder figure such as 0.00. Any shimmer honours reduced motion and stops when loading ends.
- **Research:** Partial
- **Exceptions:** Where the layout is not known in advance, use FBK-04's spinner instead.
- **How to check:** In code, no skeleton markup or shimmer styles live inside individual screens; skeleton styles use logical properties; shimmer stops under `prefers-reduced-motion`. In the running UI, throttle the network and compare screenshots of the skeleton and the loaded screen: nothing shifts. Switch to an RTL locale: the bars start on the right.

### FBK-11 · Optimistic updates only for frequent, low-risk, reversible changes

- **Rule:** Show a result before the server confirms it only for frequent, low-risk, reversible actions that almost always succeed: sending a chat message, liking or starring, toggling a non-money flag, adding a note, ticking a settings checkbox, adding to a wishlist. The trigger returns to idle at once instead of showing a blocking spinner. Mark the item with a small, quiet pending sign until the server confirms. If the call fails, keep the user's change on the item, flag that item in the error style and offer a retry in place, as the source does. Never do this for payments, orders, money documents, server-numbered records or anything that prints (FBK-02, ACT-05).
- **Research:** Partial
- **Exceptions:** Money, server-numbered records and anything that prints follow FBK-02 and ACT-05. For a toggle in a table row, reverting the row on failure instead of keeping the change is an acceptable variant (an inference, not the source's form).
- **How to check:** In code, optimistic updates are limited to declared low-risk actions; no money or numbered record is shown as saved before its request resolves; failures restore or flag the item and are announced. In the running UI, go offline and perform an optimistic action: the item shows pending, then failed with a retry, and the input is not lost.

### FBK-12 · A skeleton changes how a wait feels, not how long it is

- **Rule:** Treat loading placeholders as a perception aid only, and keep fixing slow requests. A wait over about 10 s needs a percent-done indicator or a time estimate, whatever the placeholder.
- **Research:** Supported
- **Exceptions:** None stated.
- **How to check:** Judgement. In the running UI, time the slowest common loads; anything over about 10 s shows progress or an estimate.

### FBK-13 · For work finished later, say who handles it, when, and where the result appears

- **Rule:** When an operation is accepted but finishes later, say who or what handles it, when to expect the result, and where it will appear, instead of a vague acknowledgement. On the receiving side, route the request to its owner at once with enough context to act, so the promised time can be kept.
- **Research:** Supported
- **Exceptions:** None stated. A card with a real person's photo suits consumer service; in an internal tool, a team or process name and a time are enough.
- **How to check:** Judgement. In the running UI, submit each deferred operation and read the confirmation for owner, time and location; check that the completion notice links to the result.

### FBK-14 · Echo a chosen date range back in words, with its length

- **Rule:** After a date range is chosen, echo it back as a formatted range with its length (days, or nights for stays). Add weekday names where they matter, as in bookings and travel; a filter needs the dates and, at most, the day count.
- **Research:** Not checked
- **Exceptions:** None stated.
- **How to check:** In code, range text comes from one shared formatter. In the running UI, pick a range in each locale, including an RTL one: the dates read in order, and the count reads correctly for one day, two days and many days.

### FBK-15 · Inline notices look like status messages, not promo strips

- **Rule:** Inline notices (in a form step, above a list, inside a panel) look like plain status messages placed next to the content they concern: an icon, a short title, an optional hint, and a tone from the shared set (info, success, warning, error). Never style important content like a coloured promotional strip or banner. How the notice looks is owned by LAY-17.
- **Research:** Not checked
- **Exceptions:** None stated. Weak: the source is about store homepages, and transferring it to inline notices is an inference.
- **How to check:** In code, no screen-level notice styles or colour literals. In the running UI, notices sit beside the content they describe and do not look like ads or carousels.
