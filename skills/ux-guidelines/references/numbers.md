# Numbers, amounts & truncation

Part of the ux-guidelines skill · rule prefix `NUM` · each rule's Research line says how well published research backs it.

This chapter covers how amounts, identifiers and dates are set, aligned, emphasised and kept safe from truncation, wherever people read, compare, pay or check figures. Placement is described by start and end edges (left and right in a left-to-right layout, right and left in a right-to-left one); digits in Hebrew and Arabic text still run left to right, so where the physical side matters the rule says so.

## Rules

### NUM-01 · Never cut an amount

- **Rule:** When a row, card or chip runs out of width, keep every exact amount, balance and total whole and on one line, and let the descriptive label beside it give way. The label takes an end ellipsis when something else on the row already identifies it (a logo, an identifier, a second line); when the label is the only identifier, it wraps to at most two lines instead. A truncated label must reveal its full text (on hover and focus, on tap, or in a detail view). Never shrink the amount's font to make it fit.
- **Why:** People act on, and pay, the amount they see. What remains of a clipped amount reads as a different value, so a cut amount is a wrong amount. A partial name still identifies the row when a logo or a second line backs it up; a partial exact value never does.
- **Research:** Partial - [W3C: Understanding SC 1.4.10 Reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html) · [W3C: Understanding SC 1.4.4 Resize Text](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html) · [W3C: Understanding SC 1.4.12 Text Spacing](https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html). Keeping amounts whole and not shrinking text to fit is supported: under WCAG 1.4.4, 1.4.10 and 1.4.12 (all AA), clipping or truncating content is a failure (F69, F104).
- **Exceptions:** None for exact values. Approximate counts follow NUM-12 instead.
- **How to apply:** In the shared card, list-row, chip and summary components, give the amount slot no shrink and no truncation, let the label absorb the shortage, and make an ellipsised label reveal its full text; a screen cannot fix this when the shared component truncates. In tables, hide or narrow descriptive columns before money columns get narrow, and give money columns a minimum width. In one-off markup, never put a truncation style on an element that holds an amount. Test at 360 px with the longest realistic name and a seven-digit amount, and at 200% zoom.
- **How to check:** In code, no element bound to a formatted amount carries a truncation or ellipsis style, and none uses shrink-to-fit text. In the running UI at 360 px width and at 200% zoom, every amount shows in full and every truncated label can reveal its full text.

### NUM-02 · Tabular figures for changing and compared numbers

- **Rule:** Use fixed-width (tabular) digits for every number that updates while it is on screen (running totals, counters, timers, sums in a selection pane, amounts inside buttons or chips) and for every numeric table column, footer total and amount input. Numbers in running text, and static numbers that are neither compared nor updated, keep proportional digits. Set it once in the shared numeric text style, not screen by screen.
- **Why:** In most fonts a 1 is narrower than an 8, so a proportional number changes width every time it updates and the text around it jumps. In a column, unequal widths stop decimal points and place values from lining up. Prose reads more naturally with proportional figures (also an inference).
- **Research:** Partial - [MDN: font-variant-numeric](https://developer.mozilla.org/en-US/docs/Web/CSS/font-variant-numeric). The mechanism is confirmed: tabular-nums maps to the OpenType tnum feature and gives equal-width figures for alignment.
- **Exceptions:** Numbers in dialog messages and descriptive sentences, and static numbers that are neither compared nor updated.
- **How to apply:** Add tabular figures to the design system's numeric text style or token (on the web, font-variant-numeric: tabular-nums; iOS and Android have equivalents) and apply it in shared components to table cells, totals, number inputs and amount slots. Confirm that every loaded font, including the fonts for other scripts, actually provides tabular figures; if not, the setting does nothing and the font choice needs revisiting. Once the shared style has it, drop per-screen copies.
- **How to check:** In the running UI, a live total does not change width as it updates, and decimal points line up down a money column. In code, the shared numeric style declares tabular figures, and the loaded fonts include the tnum feature.

### NUM-03 · Money in its own aligned numeric column

- **Rule:** Keep amounts in their own numeric column, never inside a description, with the same number of decimals on every row and the same alignment in every table. Align money so that equal place values stack: with left-to-right digits that means the physical right edge, in a right-to-left layout too (where the right is the start edge). Before styling a list's numbers, decide what the list is for: an aligned column invites comparison, which checking tasks need; a persuasive list such as a restaurant menu may set each price inline after its item to keep attention on the item.
- **Why:** A shared edge plus equal digit widths gives a straight column that can be scanned and compared at a glance. Hebrew and Arabic pages still lay digits out left to right, so only physical right alignment puts digits of the same place value, and the decimal points, under each other; aligning to the end edge (left) in a right-to-left table lines up the leftmost digits and staggers the decimals. Equal decimals follow from lining up decimal points.
- **Research:** Supported - [GOV.UK Design System: Table][r1]. GOV.UK says to right-align numbers when comparing columns of numbers, on header and data cells alike.
- **Exceptions:** A persuasive list where comparing prices is not wanted, such as a menu.
- **How to apply:** Declare money columns as numeric in the table configuration, so they sort, filter and align as numbers; type inference from the first loaded rows can treat nulls, strings or mixed values as text. Set alignment and decimals once, in the shared table settings and the shared formatter, not column by column. Never concatenate an amount into a text column or another column's display text. Align each header with its column.
- **How to check:** Money columns are typed numeric, sit on the physical right in both directions, and show the same decimals in every row and in their totals; no amount is interpolated into another column's text; no per-column alignment override fights the shared setting.

### NUM-04 · Breakdowns as label/value rows

- **Rule:** Show a breakdown of amounts, or a read-only summary, as short label/value rows: the label at the start edge, the value (an amount or a short date) at the end edge, and all values in one column. Where explanatory sentences only carry a value, replace them with such rows. Drop the colon after a label when the layout already separates it from its value; keep the colon where label and value run inline (a chip, a sentence). Keep the block narrow, or add row dividers, so each label still visibly pairs with its value.
- **Why:** The eye runs down one edge instead of hunting for each figure, so the numbers can be compared and checked quickly, and two-column rows can be scanned without parsing sentences.
- **Research:** Partial - [Microsoft Writing Style Guide: Colons](https://learn.microsoft.com/en-us/style-guide/punctuation/colons). The Microsoft guide says not to put a colon at the end of UI headings, input labels or option labels; it does not cover inline label:value pairs, so the exception for chips and sentences is a reasonable reading.
- **Exceptions:** Inline pairs where no column exists (filter chips, a profile bar) keep the colon. If a shared component adds the colon for inline display, the translatable label itself never ends in one. Table money columns follow NUM-03. A sentence that introduces a list keeps its colon.
- **How to apply:** Provide one shared label/value (summary list) component in the design system, usable in flows, panels, detail views and printed documents, instead of each screen hand-rolling one. Store labels without trailing colons and let the component add one only in inline mode. In right-to-left layouts, decide once whether the value column lines up decimals (fixed width, physical right) or leftmost digits.
- **How to check:** Read-only breakdowns outside tables use the shared label/value component; no summary uses a bold label and colon followed inline by an amount; values line up in one column.

### NUM-05 · The figure that matters is the boldest

- **Rule:** In a statistic, KPI, total or summary card, make the value the most prominent element of its row (the heaviest weight, and a larger size where it is the single key figure of a screen) and set its label smaller and muted, though still readable. Inside a breakdown, only the grand total takes the emphasis (TOT-05). When a reference value goes with the main figure (an original price before a discount, a previous figure), place it right beside the main value but subordinate, so the figure that counts is read first; what makes a reference honest, and its basis line, is owned by TOT-07. A non-money unit beside a number (km, a count's noun) may be smaller and muted.
- **Why:** The number is the reason people look; labels are secondary metadata. A comparison should inform without competing with the figure that matters, and a reference value is only fair when it is true and its basis is stated.
- **Research:** Supported - [NN/g: Visual Hierarchy in UX][r2] · [NN/g: Dashboards: Making Charts and Graphs Easier to Understand](https://www.nngroup.com/articles/dashboards-preattentive/). NN/g says size, weight and contrast signal importance, recommends keeping to about three type sizes, and warns that contrasting everything leaves nothing standing out.
- **Exceptions:** Dense tables, where every row has equal weight and the footer total is the emphasised line.
- **How to apply:** Encode the hierarchy in shared components (stat tile, summary row, card amount slot) so screens do not restyle values. In commerce, a was-and-now price keeps the current price dominant, the old price smaller beside it, a visually hidden text equivalent for screen readers, and a basis line. In finance and accounting, prefer a labelled secondary line (original amount) over strikethrough. Where one table cell must hold two amounts (payable and original), stack them with the payable first and caption both; where the two are compared row by row, two columns are better.
- **How to check:** In each KPI or summary, the value outranks its label in weight or size; labels pass 4.5:1 contrast; a struck-through reference has a text equivalent; only one figure per block is emphasised.

### NUM-06 · Keep the part that tells rows apart

- **Rule:** Before letting a label truncate in a list, card or picker, find the part that tells one row apart from its neighbours and make sure it stays visible. Do not count on a secondary line (a date, a size) to rescue rows that truncation made identical; fix the title itself.
- **Why:** Truncation that removes the distinguishing part makes rows look identical and the list impossible to scan. People scan the title; that the differing metadata underneath did not help them find the target is an inference from the hover sequence.
- **Research:** Supported - [NN/g: First 2 Words: A Signal for the Scanning Eye][r3]. NN/g found that people scanning a list take in about the first 11 characters of each item, and that items whose informative words come first perform best.
- **Exceptions:** Short fixed-length identifiers that fit their column never need truncating; give them the width instead.
- **How to apply:** Where you control the text, put the distinguishing words first. Keep codes and identifiers in their own column, or show code and name together in pickers (code, then description), rather than appending them to a name that can be truncated. Where many names share an opening word (common for account, category or product names), allow two lines or use middle truncation (NUM-10). On cards derived from table columns, make sure the identifying field reaches the card. Prefer visible structure over per-screen tooltips, while keeping the full text reachable.
- **How to check:** With realistic data at phone width, no two neighbouring rows look the same, and the identifier is visible on every row or card.

### NUM-07 · An amount is one formatted run at one size

- **Rule:** Show an exact amount as the single string the shared formatter produces, at one size and weight: no superscript currency sign or cents, no shrunken decimals, no separately muted currency sign, in tables, forms, summaries, receipts and statements. The one tolerated exception is a single hero figure on a consumer screen (an account balance) whose decimals or sign are set smaller for emphasis; build it from the formatter's parts, never by slicing the formatted string, and keep the small part readable.
- **Why:** Mixed sizes inside one number add a needless type size and hurt legibility. Hand-splitting the formatted string means hand-formatting money, which drifts from the shared format, and in right-to-left locales it can break the order of sign, digits and symbol.
- **Research:** No source - [NN/g: Visual Hierarchy in UX][r2] · [W3C i18n: Inline markup and bidirectional text in HTML][r4]. No authoritative usability source was found.
- **Exceptions:** Non-money units beside a number may be quieter (NUM-05). The single hero figure described in the rule.
- **How to apply:** Route every amount through one shared formatter owned by the design system. If the team wants a styled hero figure, build one shared hero-amount component on the formatter's part-by-part output (on the web, for example, Intl.NumberFormat's formatToParts), so separators, sign and direction marks survive; never style it per screen. Never write a currency sign by hand beside a number.
- **How to check:** No template splits a formatted amount (a split on the decimal point, separate spans for cents or symbol) or adds a hand-written currency sign; any hero-amount component builds from formatter parts.

### NUM-08 · Neutral transaction amounts; sign or column carries direction

- **Rule:** Show transaction and document amounts in rows in the neutral text colour, and let the sign the shared formatter renders (a minus, or accounting parentheses where the product uses them), or separate debit and credit columns, carry the direction. If the product colours balances (owed versus in credit), use one colour meaning everywhere, take the colours from status tokens, and make the sign, column or a word say the same thing as the colour. Never prefix a literal minus to a formatted amount; format the negative value instead.
- **Why:** Colour alone fails colour-blind users. People who keep books may rely on colour for debit and credit, so the sign must always be present, and existing colour should not be removed without checking with them.
- **Research:** Partial - [W3C: Understanding SC 1.4.1 Use of Color](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html) · [NN/g: Visual Hierarchy in UX][r2]. Never colour without a sign or column follows from WCAG 1.4.1 Use of Color (Level A), and a red-green pair is the classic colour-blindness case.
- **Exceptions:** A single deduction or exception line in a summary may add the danger colour on top of its deduction label or minus sign.
- **How to apply:** Make neutral amounts the default in shared table and card styles. Choose explicitly whether negatives show a minus or accounting parentheses (some formatters default to parentheses in some locales) and use the same choice on every surface and in every UI language. Do not force a direction on amounts screen by screen when the formatter already handles it; identifiers and composite values do need bidi isolation (see WRD-10). Treat neutral amounts as the default for new screens and check with users before removing colour they rely on in existing ledgers.
- **How to check:** No colour literal on an amount; any colour comes from status tokens and repeats what a sign, column or word says; no literal minus is prefixed to a formatted amount; in a right-to-left locale a negative renders with the minus attached to its digits; a table and a summary show the same negative the same way.

### NUM-09 · State what the amounts include

- **Rule:** State at list or column level what the figures include and the period they cover (totals for four nights with taxes included, prices excluding VAT, a balance as of a given date). Where items are also seen one at a time (cards on a phone, a shared single item), repeat a short inclusion note on each value.
- **Why:** One caption explains the basis of every figure in the list, so each value need not repeat it.
- **Research:** Partial - [GOV.UK Design System: Table][r1] · [Baymard: Cart & Checkout Abandonment Rate Statistics](https://baymard.com/lists/cart-abandonment-rate). Baymard's checkout data shows what an unclear basis costs in e-commerce: 40% of abandonment reasons were extra costs, and 12% were not being able to see the total up front (shares of reasons, excluding people who were just browsing).
- **Exceptions:** None stated.
- **How to apply:** Put the basis where it covers the whole list: the page or table caption, a column header, or the total row's caption (TOT-11 owns stating the basis beside a total). A column header disappears when a table turns into cards on a phone, so repeat the basis in the list header or on each card there. Captions grow in translation and can be truncated in auto-sized columns; keep them short and add every language. In commerce, say whether listed prices include tax and fees on the listing itself, not only at checkout (TOT-01).
- **How to check:** Each list of amounts says what they include and which period they cover, visibly at desktop and phone widths and in every language.

### NUM-10 · Where the ellipsis goes

- **Rule:** Choose where to truncate by where identity lives. Identifiers with a shared start and a unique ending (file names, numbered documents, serial numbers, paths) are cut in the middle, keeping the start and the ending, and a file name keeps its extension. Natural-language text (remarks, descriptions, message previews) is cut at the end. In every case the full string stays reachable.
- **Why:** The start gives context and the ending gives identity, and a familiar platform does the same. Sentences put their gist first, so cutting the end still makes sense, while a gap mid-sentence would not.
- **Research:** Partial - [Apple: NSLineBreakMode.byTruncatingMiddle](https://developer.apple.com/documentation/uikit/nslinebreakmode/bytruncatingmiddle) · [NN/g: First 2 Words][r3] · [W3C i18n: Inline markup and bidirectional text][r4]. Middle truncation of identifiers is an established platform convention (Apple's middle truncation mode keeps the start and the end; only the API's existence was confirmed).
- **Exceptions:** Short identifiers: give the column enough width instead of truncating at all.
- **How to apply:** CSS offers only end truncation, so middle truncation needs a shared component (a head and a tail fragment, or measuring and cutting in script); build it once in the design system and use it for file names, reference codes and paths. Test it in both scripts: in a right-to-left container the end-edge ellipsis falls on the left, so a right-to-left name loses its ending while a left-to-right run (a Latin file name or code) loses its start and keeps its extension.
- **How to check:** Lists of similar identifiers keep both the shared start and the unique ending visible; file names keep their extensions; free text truncates at the end; both right-to-left and left-to-right names were tested.

### NUM-11 · Dates, not durations

- **Rule:** Express future events (due dates, billing dates, the end of a trial, instalments, post-dated payments, the end of a period) as calendar dates rather than durations or counts. Where a deadline is imminent, a relative cue may sit beside the date, never in its place.
- **Why:** A date leaves no room for surprise, such as an unexpected bill. A duration makes the reader count (an inference).
- **Research:** No source - [GOV.UK: A to Z style guide][r5]. GOV.UK's style guide covers how to write dates but not dates versus durations.
- **Exceptions:** An imminent deadline may add a relative cue beside the date.
- **How to apply:** Show a schedule as dated rows (each instalment with its date and amount) rather than a count of payments. Use the product's shared date formatter and a format the audience cannot misread (month names, or one fixed numeric pattern per locale), so 03/04 is never ambiguous. For trials and subscriptions, show the date and the amount of the first charge (TOT-08, TOT-10).
- **How to check:** Every schedule and future event shows a date; relative phrases appear only beside dates.

### NUM-12 · Compact notation only for approximate counts

- **Rule:** When an approximate value is enough (play or view counts, followers, a count of records on a dashboard tile), it may be abbreviated with compact notation (K, M, B) to free width for its label. Money, balances, identifiers and document numbers are never abbreviated.
- **Why:** Nobody needs every digit of a play count, and the freed width lets the label that drives the decision show. An exact value cannot lose digits (NUM-01).
- **Research:** Supported - [GOV.UK: A to Z style guide][r5] · [NN/g: Show Numbers as Numerals](https://www.nngroup.com/articles/web-writing-show-numbers-as-numerals/). The GOV.UK style guide says never to abbreviate million or billion in money, not even to m.
- **Exceptions:** Everything financial.
- **How to apply:** Use the platform's locale-aware compact formatter rather than hand-built K/M suffixes, and check each locale's output; prefer the long display where the short form would put foreign letters into the text. Offer the exact value on hover, focus or in the detail view.
- **How to check:** No compact notation is applied to money, balances or identifiers; compact counts come from the locale formatter.

### NUM-13 · Trimming the currency sign and .00 on persuasive price lists

- **Rule:** On a persuasive price list where the currency is obvious from context (a restaurant menu, a single-currency catalogue), you may state the currency once rather than on every row, and drop a trailing .00 when every price in the list is a whole number. Never do either on statements, invoices, receipts, carts, checkouts, tables people reconcile, multi-currency screens, or anywhere price-display rules require the currency on each price: there every amount keeps its symbol and the same decimals.
- **Why:** Dropping a repeated currency symbol and the .00 tail makes a persuasive list read faster and makes cost less salient. Both aims are persuasion and less noise. Where people check figures, a consistent full format prevents misreading and keeps decimals aligned (NUM-03).
- **Research:** Partial - [Cornell eCommons: Menu-Price Presentation Influences on Consumer Purchase Behavior](https://hdl.handle.net/1813/71169) · [GOV.UK: A to Z style guide][r5]. The study exists and its direction is confirmed: at lunch at St.
- **Exceptions:** Everything listed in the rule's never clause.
- **How to apply:** Treat this as a deliberate pricing-design choice for persuasive surfaces only, made once in the shared price component or menu template, with the currency stated visibly once (in a header or legend). Keep the full format in the cart, checkout, receipt and anything printed for the customer. Use it to remove noise, never to hide what something costs, and check local price-display regulations before adopting it.
- **How to check:** Any screen that drops the currency symbol or .00 is a persuasive list that states the currency once and holds only whole prices; carts, checkouts, statements and tables show every amount in the full format.

[r1]: https://design-system.service.gov.uk/components/table/
[r2]: https://www.nngroup.com/articles/visual-hierarchy-ux-definition/
[r3]: https://www.nngroup.com/articles/first-2-words-a-signal-for-scanning/
[r4]: https://www.w3.org/International/articles/inline-bidi-markup/
[r5]: https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/style-guides/a-to-z-style-guide/
