# Empty, zero-result & dead-end states

Part of the ux-guidelines skill · rule prefix `STA` · each rule's Research line says how well published research backs it.

This chapter covers what a screen shows when it has nothing to show: a list that is still loading, failed, matched nothing or has no records yet. It also covers actions and steps that cannot go ahead, and records or products that have become unavailable. Loading visuals themselves belong to the feedback chapter (FBK-03, FBK-04).

## Rules

### STA-01 · Diagnose the cause of an empty list first

- **Rule:** Before writing an empty list's message or choosing its action, decide which case applies: the list is still loading, the request failed, the criteria matched nothing, or no records exist yet. The source names the middle two; loading and nothing-yet complete the set. Each case gets its own text and remedy. A loading list shows a loading state, never the no-data text.
- **Research:** Supported
- **Exceptions:** None stated.
- **How to check:** In code, the list has an explicit loading and failed state, not just an empty array, and its empty text varies by cause. In the running UI: throttle the network and watch the first load (no no-data flash); go offline and reload (a failure state, not an empty list); filter down to zero (a no-match state); use an account with no records (a nothing-yet state); repeat each with a screen reader.

### STA-02 · Zero rows from the criteria: name the cause, offer a reset that removes it

- **Rule:** When search criteria or filters return no rows, the message says the criteria matched nothing and points to relaxing them, naming the criterion when it can, rather than giving generic advice about searching. The primary way back is the action that removes the cause: one action that clears the criteria and reloads, offered only when it is sure to change the result. Keep the active filters visible as removable chips. When the zero comes from a typed query, name the term and point to editing it; do not offer clear-all or retry for that case.
- **Research:** Supported
- **Exceptions:**
  - When default criteria filter silently (a default date range that shows no chip), a reset to those defaults returns the same empty list and breaks STA-03. Either make defaulted criteria visible as chips, or let the reset widen them.
  - A zero caused by a typed term is not the nothing-yet case (STA-05) and does not get Add or retry.
- **How to check:** In code, the empty state's action calls the shared reset, appears only while a criterion is active, and its text is a dedicated message per cause. In the running UI, filter to zero: the message names the filters, the chips stay visible, and one click brings rows back. Then search for a misspelt term: the message names the term and offers no clear-all.

### STA-03 · Do not offer an action certain to reproduce the current state

- **Rule:** Never offer an action that is certain to reproduce the current state, such as a retry that re-runs the identical query on a filter-caused empty list (the source's rule). By the same reasoning, a control that does nothing visible when activated is also a dead end (an extension): every offered action either changes the outcome or answers the user.
- **Research:** Supported
- **Exceptions:** Retry is right after a failed request (STA-04). A user re-running their own search with unchanged criteria is their choice, not an offered remedy.
- **How to check:** In code, no menu item or button has an empty handler or a console-only handler, and every menu item id is handled. In the running UI, activate every action on the screen: each one changes something or tells the user why it cannot.

### STA-04 · A failed load is its own state, with retry

- **Rule:** Offer try-again only when the request itself failed, and give a load failure its own icon, heading and plain-language cause line, so it is never mistaken for an empty result. While its request runs, the retry shows progress or is disabled, so repeated clicks do not send duplicate calls.
- **Research:** Partial
- **Exceptions:** None stated.
- **How to check:** In code, a failed load sets an explicit error state rather than an empty list; the same server message is not shown twice; no screen-local error banner exists. In the running UI, go offline and load: a distinct failure state appears with a cause line and a retry; going back online and retrying restores the rows, and double-clicking retry sends one request.

### STA-05 · Nothing here yet: explain what will appear, offer one primary next step

- **Rule:** When a list is empty because no records exist yet, follow the title with one sentence that says what will appear here and what makes it appear. Then give one primary next step whose label names the action it performs (Start an order, Add a customer), optionally with one secondary link. When a list has several kinds of new item, the step is the same Add entry point the screen already uses (for example the same Add menu), not several buttons. Read-only views get the sentence only.
- **Research:** Supported
- **Exceptions:** Compact contexts (a sub-list inside a panel, a detail tab) use a smaller inline action with a title and a sentence, and no large illustration. Whether to repeat an Add button that sits directly above the empty list is a team decision.
- **How to check:** In code, the empty state's action uses the same handler and permission as the toolbar Add, and its text is not `aria-hidden`. In the running UI, use an account with no records: the empty list says what will appear and offers one labelled action, which a screen reader announces.

### STA-06 · A blocked action or step says why, what to do instead, and offers the alternative

- **Rule:** Do not end a path on a control that cannot proceed and gives no reason. Say why the action or step is unavailable and what the user can do instead; where the fix is somewhere else (a setting, an earlier step, another screen), name that place. Where an equivalent available alternative exists (another source, another eligible item, an in-stock product), offer it right beside the blocked action, not only a pointer elsewhere. Where the goal is only delayed, let the user proceed now with the delay stated (FLW-05).
- **Research:** Supported
- **Exceptions:**
  - Disabling a control to prevent double submission or to signal an action in progress is legitimate.
  - A control disabled for a reason that is visible on the same screen, with the fix one step away (move buttons while nothing is selected), needs no separate message (inference).
  - How permission-denied actions behave (hidden, disabled with a visible reason, or shown and explained on click) is a product-wide policy; apply it consistently rather than deciding per screen.
- **How to check:** In code, every new disabled state on a button comes with visible reason text (or a reason visible on the same screen); blocking messages contain a way out. In the running UI, try each blocked action: the screen says why, what to do, and offers the alternative where one exists.

### STA-07 · Keep unavailable records findable and marked with their status

- **Rule:** Do not silently remove records that have become unavailable (sold out, cancelled, closed, inactive, already processed) from places the user remembers them in: wishlists, saved items, lists, histories. Keep them visible with an explicit status in text. Where a list hides them behind a criterion, say so and keep the include-them option one click away (an extension). Options inside pickers: see SEL-09.
- **Research:** Partial
- **Exceptions:** Only data that is genuinely unavailable is in scope; records that are irrelevant rather than temporarily unavailable stay out. Permission is handled on actions, not by hiding records. The sources give no rule for very long lists.
- **How to check:** In code, no new client-side status filter exists without a matching visible criterion, and dimmed rows also carry status text. In the running UI, mark a saved item unavailable and return to the list: it is still there, with its status in words.

### STA-08 · Give a full-page empty state a muted visual anchor and a clear hierarchy

- **Rule:** On a full-page empty state, a visual anchor (an illustration or a large icon) clearly bigger than a toolbar icon gives the eye a place to start. Research treats the illustration as optional, so it is a design-system choice, not an obligation. When there is one, it is muted, so the action from STA-05 carries the emphasis. The empty-state title is clearly larger and bolder than its one-sentence body (the block-title exception to LAY-07). In compact containers (a sub-list in a panel, a detail tab, a list inside a form step), skip the large illustration and use text only.
- **Research:** Partial
- **Exceptions:** Compact contexts get text only. Hierarchy rules for ordinary lists are owned by the layout chapter (LAY-07); this rule only covers the empty-state block's own title.
- **How to check:** In code, no screen stylesheet defines its own empty-state block or illustration; the image is marked decorative and the text is not. In the running UI, compare a full-page empty list with an empty sub-list in a panel: the first has a muted anchor and a clear title, the second is text only; switch to an RTL locale and confirm only directional icons flip.
