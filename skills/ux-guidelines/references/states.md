# Empty, zero-result & dead-end states

Part of the ux-guidelines skill · rule prefix `STA` · each rule's Research line says how well published research backs it.

This chapter covers what a screen shows when it has nothing to show: a list that is still loading, failed, matched nothing or has no records yet. It also covers actions and steps that cannot go ahead, and records or products that have become unavailable. Loading visuals themselves belong to the feedback chapter (FBK-03, FBK-04).

## Summary

| ID | Rule | Research |
| --- | --- | --- |
| STA-01 | Work out why a list is empty before choosing its text and action | supported |
| STA-02 | Criteria matched nothing: say so, and offer a reset that removes the cause | supported |
| STA-03 | Never offer an action certain to reproduce the current state | supported |
| STA-04 | A failed load is its own state, with a plain cause line and retry | partial |
| STA-05 | Nothing yet: say what will appear, offer one primary labelled next step | supported |
| STA-06 | A blocked action says why, what to do instead, and offers the alternative | supported |
| STA-07 | Keep unavailable records findable and marked with their status | partial |
| STA-08 | Give a full-page empty state a muted visual anchor and clear hierarchy | partial |

## Rules

### STA-01 · Diagnose the cause of an empty list first

- **Rule:** Before writing an empty list's message or choosing its action, decide which case applies: the list is still loading, the request failed, the criteria matched nothing, or no records exist yet. Each case gets its own text and remedy. A loading list shows a loading state, never the no-data text.
- **Why:** No matches and a failed request need opposite remedies, so one generic empty state misleads in at least one of the cases.
- **Research:** Supported - [NN/g: Designing Empty States in Complex Applications (Kaplan, 2021)](https://www.nngroup.com/articles/empty-state-interface-design/) · [IBM Carbon: Empty states pattern](https://carbondesignsystem.com/patterns/empty-states-pattern/) · [W3C: Understanding SC 4.1.3 Status Messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html). NN/g's first empty-state guideline names this exact failure: a container that says there are no items while content is still loading misleads users, some of whom never wait for the real content, and breeds distrust. Carbon and PatternFly treat no data, no results and back-end failure as separate states with separate content. WCAG 2.2 SC 4.1.3 (AA) uses searching, no-results and result-count messages as its own examples, so whichever state shows must be exposed programmatically (for example `role="status"`) without taking focus. Limit: NN/g's skeleton-screen article warns that a placeholder flashed on a very short wait annoys users, so the loading indicator should appear only after a short delay (FBK-03).
- **Exceptions:** None stated.
- **How to apply:**
  - Build one shared state block in the list component that covers every layout of the list (the desktop table and the mobile card list alike). Screens pass the cause and their texts, not their own empty markup.
  - Track the request explicitly (idle, loading, succeeded, failed) and whether any criteria are active, so the block can tell the four cases apart. An empty array alone cannot.
  - Expose the state text as a status message; never hide it from assistive technology with `aria-hidden`.
  - A table library's built-in load overlay that covers only the desktop table is not a substitute if the mobile layout goes blank meanwhile.
  - If a failed reload keeps the previous rows on screen, keep the visible criteria (filter chips, summary line) describing those rows, or mark the rows as out of date; updating the chips to the new criteria over old rows misleads (inference).
- **How to check:** In code, the list has an explicit loading and failed state, not just an empty array, and its empty text varies by cause. In the running UI: throttle the network and watch the first load (no no-data flash); go offline and reload (a failure state, not an empty list); filter down to zero (a no-match state); use an account with no records (a nothing-yet state); repeat each with a screen reader.

### STA-02 · Zero rows from the criteria: name the cause, offer a reset that removes it

- **Rule:** When search criteria or filters return no rows, the message says the criteria matched nothing and points to relaxing them, naming the criterion when it can, rather than giving generic advice about searching. The primary way back is the action that removes the cause: one action that clears the criteria and reloads, offered only when it is sure to change the result. Keep the active filters visible as removable chips. When the zero comes from a typed query, name the term and point to editing it; do not offer clear-all or retry for that case.
- **Why:** Telling people to try a different search misleads when the term was valid and the filters were the problem.
- **Research:** Supported - [IBM Carbon: Empty states pattern](https://carbondesignsystem.com/patterns/empty-states-pattern/) · [PatternFly: Empty state design guidelines](https://v5-archive.patternfly.org/components/empty-state/design-guidelines) · [Baymard: No Results Page](https://baymard.com/blog/no-results-page). Carbon's user-action empty state gives the reason and follow-up steps such as adjusting filters; PatternFly's no-results state asks users to adjust their filters and try again, and keeps it small, with a secondary rather than a large primary button. Baymard's applied-filters research backs keeping the chips as the quick way to remove a filter. Cautions: NN/g's no-results guidance is about query text, so the filter-specific support comes from design systems, not usability studies. Baymard found users hesitate to relax a search for fear of another no-results page, so the reset should be one that is sure to produce results, or should name the criterion to relax. If the reset moves focus, it lands on the first row or the toolbar, and the no-results text is a status message (WCAG 4.1.3, AA).
- **Exceptions:**
  - When default criteria filter silently (a default date range that shows no chip), a reset to those defaults returns the same empty list and breaks STA-03. Either make defaulted criteria visible as chips, or let the reset widen them.
  - A zero caused by a typed term is not the nothing-yet case (STA-05) and does not get Add or retry.
- **How to apply:**
  - Put the cause-specific message and the reset inside the shared state block (STA-01), not on each screen.
  - The reset reuses the same code path as the search form's own Clear action; never a screen-local reset.
  - Offer it only while at least one criterion differs from what the reset produces.
  - Write one message per cause in each locale, naming the criteria rather than saying no data.
  - If the toolbar already has a persistent reset (NAV-07), point the empty state to it instead of adding a second one (NAV-01).
  - For free-text name searches, a did-you-mean suggestion or tolerant matching (contains, fuzzy) helps with misspellings is weakly evidenced, so treat it as an option where the search backend supports it.
- **How to check:** In code, the empty state's action calls the shared reset, appears only while a criterion is active, and its text is a dedicated message per cause. In the running UI, filter to zero: the message names the filters, the chips stay visible, and one click brings rows back. Then search for a misspelt term: the message names the term and offers no clear-all.

### STA-03 · Do not offer an action certain to reproduce the current state

- **Rule:** Never offer an action that is certain to reproduce the current state, such as a retry that re-runs the identical query on a filter-caused empty list. By the same reasoning, a control that does nothing visible when activated is also a dead end: every offered action either changes the outcome or answers the user.
- **Why:** A button that changes nothing is a dead end, and it teaches people the control is broken.
- **Research:** Supported - [NN/g: Visibility of System Status](https://www.nngroup.com/articles/visibility-system-status/) · [NN/g: Why Disabled Buttons Hurt UX (Wang, 2025)](https://www.nngroup.com/videos/why-disabled-buttons-hurt-ux-and-how-to-fix-them/) · [PatternFly: Empty state design guidelines](https://v5-archive.patternfly.org/components/empty-state/design-guidelines). The first usability heuristic requires timely feedback for every action, and NN/g names controls that look clickable but give no response as a harm; an enabled no-op is the worst case. A warning shown as a toast or inline text rather than a focus-taking dialog must be exposed as a status message (WCAG 4.1.3, AA).
- **Exceptions:** Retry is right after a failed request (STA-04). A user re-running their own search with unchanged criteria is their choice, not an offered remedy.
- **How to apply:**
  - Do not add a refresh or reload button as a remedy for an empty result; it helps only after a failure.
  - Keep unfinished features out of production behind a feature flag. If a control must appear before its backend exists, it answers with a clear not-available-yet message through the shared alert; never an empty handler or a handler that only logs to the console.
  - A stub still carries the permission check the finished action will need (see the actions chapter).
  - A reset that restores defaults which themselves matched nothing is the same dead end (STA-02).
- **How to check:** In code, no menu item or button has an empty handler or a console-only handler, and every menu item id is handled. In the running UI, activate every action on the screen: each one changes something or tells the user why it cannot.

### STA-04 · A failed load is its own state, with retry

- **Rule:** Offer try-again only when the request itself failed, and give a load failure its own icon, heading and plain-language cause line, so it is never mistaken for an empty result. While its request runs, the retry shows progress or is disabled, so repeated clicks do not send duplicate calls.
- **Why:** Retrying sends the same request again, which helps only once a temporary failure has passed.
- **Research:** Partial - [PatternFly: Empty state design guidelines](https://v5-archive.patternfly.org/components/empty-state/design-guidelines) · [IBM Carbon: Empty states pattern](https://carbondesignsystem.com/patterns/empty-states-pattern/) · [W3C: Understanding SC 4.1.3 Status Messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html). Holds: a load failure is a distinct state with an in-place recovery action (PatternFly's back-end-failure variant; Carbon's error-management type; Microsoft's Fluent-based CoreAI template, which is not official Fluent 2 documentation). Does not hold: a retry with no wording at all. The research expects the inline state to name the problem in plain language; once a global error dialog has been dismissed, a lone Retry under an empty-looking list is ambiguous. A focus-taking dialog is not a status message under 4.1.3, but the inline state left behind it should carry `role="status"`. The retry should show progress or be disabled while its request is in flight, to avoid duplicate calls.
- **Exceptions:** None stated.
- **How to apply:**
  - Put the failure state in the shared state block (STA-01), with a short neutral cause line in each locale and a retry that re-runs the same request with the same criteria.
  - Report the server's error once. If a global error dialog or toast already shows the server's message, the inline state keeps its short generic line and the retry rather than repeating the full server text.
  - Screens do not add their own error banners or blocks for a failed load.
- **How to check:** In code, a failed load sets an explicit error state rather than an empty list; the same server message is not shown twice; no screen-local error banner exists. In the running UI, go offline and load: a distinct failure state appears with a cause line and a retry; going back online and retrying restores the rows, and double-clicking retry sends one request.

### STA-05 · Nothing here yet: explain what will appear, offer one primary next step

- **Rule:** When a list is empty because no records exist yet, follow the title with one sentence that says what will appear here and what makes it appear. Then give one primary next step whose label names the action it performs (Start an order, Add a customer), optionally with one secondary link. When a list has several kinds of new item, the step is the same Add entry point the screen already uses (for example the same Add menu), not several buttons. Read-only views get the sentence only.
- **Why:** A bare nothing-here statement leaves people with no picture of what happens next. An empty screen should not strand them: the action turns it into the start of the main task.
- **Research:** Supported - [IBM Carbon: Empty states pattern](https://carbondesignsystem.com/patterns/empty-states-pattern/) · [NN/g: Designing Empty States in Complex Applications (Kaplan, 2021)](https://www.nngroup.com/articles/empty-state-interface-design/) · [PatternFly: Empty state design guidelines](https://v5-archive.patternfly.org/components/empty-state/design-guidelines). Carbon: be specific about what will appear, avoid dead ends, and pick the most important action to focus on; NN/g recommends learning cues and direct pathways into key tasks. The exactly-one part is only partly supported: NN/g's examples and PatternFly allow an optional secondary link under the primary action, and Salesforce Lightning caps calls to action at two. The evidence-based form is one primary action, optionally one secondary link. Carbon also supports a lower-emphasis button where several empty states share a screen. The illustration is decorative, but the message text must stay exposed to assistive technology (WCAG 1.3.1, 4.1.3). No public Uber Base empty-state guideline was found.
- **Exceptions:** Compact contexts (a sub-list inside a panel, a detail tab) use a smaller inline action with a title and a sentence, and no large illustration. Whether to repeat an Add button that sits directly above the empty list is a team decision.
- **How to apply:**
  - Build the title, sentence and action into the shared state block (STA-01); do not copy empty-state markup and styles from screen to screen.
  - The action reuses the toolbar's own Add, with the same permission check and the same handling for users who lack permission. Never hide or show it by different logic from the toolbar.
  - Write the texts in every locale. In gendered languages such as Hebrew and Arabic, prefer gender-neutral or impersonal forms over a masculine imperative (WRD-02). Check the longer translations in the narrowest container that shows the block.
  - Where emptiness can only mean nothing yet (a list with no search form whose data is not still loading), a screen-specific nothing-yet text is safe. Where it can also mean loading, failed or no match, use neutral none-found wording until the shared block can tell the cases apart.
  - Where the empty starting point is an input (a search box, an assistant prompt), a few preset next choices can replace a blank start (weak evidence).
- **How to check:** In code, the empty state's action uses the same handler and permission as the toolbar Add, and its text is not `aria-hidden`. In the running UI, use an account with no records: the empty list says what will appear and offers one labelled action, which a screen reader announces.

### STA-06 · A blocked action or step says why, what to do instead, and offers the alternative

- **Rule:** Do not end a path on a control that cannot proceed and gives no reason. Say why the action or step is unavailable and what the user can do instead; where the fix is somewhere else (a setting, an earlier step, another screen), name that place. Where an equivalent available alternative exists (another source, another eligible item, an in-stock product), offer it right beside the blocked action, not only a pointer elsewhere. Where the goal is only delayed, let the user proceed now with the delay stated (FLW-05).
- **Why:** A disabled control says no without saying what now. An explanation alone, such as a notify-me button, is the weak middle stage.
- **Research:** Supported - [NN/g: Why Disabled Buttons Hurt UX (Wang, 2025)](https://www.nngroup.com/videos/why-disabled-buttons-hurt-ux-and-how-to-fix-them/) · [GOV.UK Design System: Button](https://design-system.service.gov.uk/components/button/) · [Baymard: Handling Out-of-Stock Products](https://baymard.com/blog/handling-out-of-stock-products). NN/g: use disabled buttons sparingly and clearly explain why they are disabled; GOV.UK advises avoiding them (poor contrast, confusion) and deprecated its disabled class in Frontend v4.6.0. A disabled control is exempt from contrast requirements (WCAG 1.4.3), so its reason belongs in visible text, not only in a tooltip on the control (often unreachable by keyboard). For blocks caused by input, WCAG 3.3.1 and 3.3.3 require naming the problem and suggesting a fix.
- **Exceptions:**
  - Disabling a control to prevent double submission or to signal an action in progress is legitimate.
  - A control disabled for a reason that is visible on the same screen, with the fix one step away (move buttons while nothing is selected), needs no separate message (inference).
  - How permission-denied actions behave (hidden, disabled with a visible reason, or shown and explained on click) is a product-wide policy; apply it consistently rather than deciding per screen.
- **How to apply:**
  - Prefer an enabled control that explains itself on activation when the reason is not visible on screen. If the control stays disabled, show the reason as visible text near it.
  - A blocking message names the way out and the alternative action where one exists, not only the reason: an intro that names what is missing and a hint that names the step or settings path that fixes it.
  - When a step has nothing eligible to pick, show an inline notice (cause as the title, what to do as the hint) from the shared notice component (FBK-15), and in a two-pane picker with an empty source, suggest the alternative (choose another source) inside the shared empty state.
  - In a store, a sold-out product page offers ordering with the delay stated where the business allows it, shows in-stock alternatives right under the buy button, and keeps notify-me as a secondary option.
- **How to check:** In code, every new disabled state on a button comes with visible reason text (or a reason visible on the same screen); blocking messages contain a way out. In the running UI, try each blocked action: the screen says why, what to do, and offers the alternative where one exists.

### STA-07 · Keep unavailable records findable and marked with their status

- **Rule:** Do not silently remove records that have become unavailable (sold out, cancelled, closed, inactive, already processed) from places the user remembers them in: wishlists, saved items, lists, histories. Keep them visible with an explicit status in text. Where a list hides them behind a criterion, say so and keep the include-them option one click away (an extension). Options inside pickers: see SEL-09.
- **Why:** Someone who remembers an item and cannot find it gets no explanation and no next step, and leaves. Seeing availability in place means people learn it at a glance instead of after spending effort.
- **Research:** Partial - [Baymard: Handling Out-of-Stock Products (Scott, 2017, updated 2025)](https://baymard.com/blog/handling-out-of-stock-products) · [Baymard: How to Design Applied Filters](https://baymard.com/blog/how-to-design-applied-filters) · [Baymard: Use Buttons for Size Selection](https://baymard.com/blog/use-buttons-for-size-selection). Holds: unavailable options are better visible in place than discovered after opening a list (Baymard's size-selection research, guideline #850), and a visible overview of active filters lets users see and remove what hides results. Baymard reports that when test users were told on the product page that an item was out of stock, about 30% were likely to leave the site to look for it elsewhere. That is usability-test behaviour, not a measured share who bought elsewhere, and the article explicitly does not cover removing items from listings. No authoritative source tested an item vanishing from a remembered list directly. Dimmed or struck-through rows need a cue other than colour and an exposed state (WCAG 1.4.1, 4.1.2), so status text in a column is the more accessible form.
- **Exceptions:** Only data that is genuinely unavailable is in scope; records that are irrelevant rather than temporarily unavailable stay out. Permission is handled on actions, not by hiding records. The sources give no rule for very long lists.
- **How to apply:**
  - Show the status as text (a status column or pill), not colour or dimming alone.
  - Where hiding is the right default, expose the hiding criterion as a visible filter (include cancelled, show inactive) so hidden records are one click away.
  - Do not add a client-side filter that silently drops records the server returned.
  - On small screens, content hidden for space should leave a pointer to where it went, not vanish (see the mobile chapter).
- **How to check:** In code, no new client-side status filter exists without a matching visible criterion, and dimmed rows also carry status text. In the running UI, mark a saved item unavailable and return to the list: it is still there, with its status in words.

### STA-08 · Give a full-page empty state a muted visual anchor and a clear hierarchy

- **Rule:** On a full-page empty state, a visual anchor (an illustration or a large icon) clearly bigger than a toolbar icon gives the eye a place to start. Research treats the illustration as optional, so it is a design-system choice, not an obligation. When there is one, it is muted, so the action from STA-05 carries the emphasis. The empty-state title is clearly larger and bolder than its one-sentence body (the block-title exception to LAY-07). In compact containers (a sub-list in a panel, a detail tab, a list inside a form step), skip the large illustration and use text only.
- **Why:** A larger anchor tells the eye where to start, and a bigger title gives the block an entry point. The illustration should anchor without competing with the action, so a muted image keeps the emphasis on the button.
- **Research:** Partial - [IBM Carbon: Empty states pattern](https://carbondesignsystem.com/patterns/empty-states-pattern/) · [PatternFly: Empty state design guidelines](https://v5-archive.patternfly.org/components/empty-state/design-guidelines) · [Salesforce Lightning: Empty State](https://v1.lightningdesignsystem.com/guidelines/empty-state). Supported: size the visual to the container (Carbon says to use just text when space is limited; PatternFly sizes extra small in cards, small in tables, wizards and modals, large for full pages), and repeated illustrations lose impact. Not supported as an obligation: an anchor on every full-page empty state; Carbon, SAP Fiori (from a search snippet; the page returned 403) and Lightning treat the illustration as optional, and Lightning says to skip it if it adds nothing. Lightning's advice to keep illustration characters in the background supports the muted anchor. The illustration is decorative (`alt=""` or `aria-hidden` on the image only, never on the text). In RTL only directional icons are mirrored ([Material: Bidirectionality](https://m2.material.io/design/usability/bidirectionality.html)): a cloud-off or filter-off glyph stays as is, an arrow in the action flips.
- **Exceptions:** Compact contexts get text only. Hierarchy rules for ordinary lists are owned by the layout chapter (LAY-07); this rule only covers the empty-state block's own title.
- **How to apply:** Give the shared empty-state component a full and a compact variant, coloured through existing theme tokens. Use one illustration asset per state rather than per screen, and do not copy empty-state styles into screen stylesheets.
- **How to check:** In code, no screen stylesheet defines its own empty-state block or illustration; the image is marked decorative and the text is not. In the running UI, compare a full-page empty list with an empty sub-list in a panel: the first has a muted anchor and a clear title, the second is text only; switch to an RTL locale and confirm only directional icons flip.

## Tensions between approaches

- **Which action an empty state offers.** It can be the main creation task or clearing the filters. The cause decides: no records yet leads to Add (STA-05), criteria that matched nothing lead to the reset (STA-02), a failed request leads to retry (STA-04). When default criteria show no chip, the cause is not readable from the screen, which is why defaults should be visible (STA-02).
- **One action versus several ways back.** A single action is cleanest; some screens show removable chips, a clear-all button and a persistent reset pill together. Resolution: the empty block holds one primary action, the per-criterion chips stay in the toolbar, and research allows an optional secondary link (STA-05).
- **Disabled and explained versus enabled and answered.** Unavailable choices stay visible and visibly unavailable (dimmed, struck through), and a disabled control must not end the path. GOV.UK and NN/g lean against disabled buttons. Resolution: status styling is for data that is genuinely unavailable (STA-07); a blocked action either explains itself on activation or shows its reason as visible text (STA-06).
- **Failure message channels.** A failure gets its own heading and cause line. Products that also show the server's error in a global dialog risk saying it twice. Resolution: the inline state keeps a short generic cause line plus the retry, and the server message appears once (STA-04).
- **Illustration emphasis.** A full-colour illustration draws the eye; a muted one lets the button lead. Resolved in favour of the muted anchor, which Salesforce Lightning supports; whether there is an illustration at all stays a design-system choice (STA-08).

## Open questions a team should decide

- Does the list component get one shared state block (loading, failed, no matches, nothing yet) for every layout, and who owns its texts?
- Which generic text wins where the cause cannot yet be told apart, and is it the same on desktop and mobile?
- Should the empty state's reset restore the search form's defaults or clear every criterion, given that a default (such as a date range) can itself match nothing? Research leans towards an action sure to produce results, or one that names the criterion to relax.
- Are default criteria shown as chips, so users can see what is filtering their list?
- After a failed reload, does a list keep its previous rows (marked out of date) or clear them? Each misleads in a different way.
- Should an empty list repeat the toolbar's Add when that Add is already on screen just above it, especially in compact containers?
- For state-blocked actions, which form is the default: enabled and answered with a message, or disabled with a visible reason? And what is the product-wide policy for permission-denied actions?
- Should pickers show inactive or closed records with a status (SEL-09)?
- Should name searches use contains or fuzzy matching, and offer did-you-mean suggestions?
- Should search forms or empty starting points offer preset suggestions?
