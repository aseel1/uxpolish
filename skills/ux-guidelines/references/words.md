# Microcopy, voice & localization

Part of the ux-guidelines skill · rule prefix `WRD` · each rule's Research line says how well published research backs it.

This chapter covers the wording rules that apply on every surface: how labels, messages and dialog text are phrased, plain language and one name per thing, and what happens to text in translation and in right-to-left layouts. Where another chapter owns the behaviour (outcome labels on buttons ACT-07, confirm-dialog labels SAF-02, error content VAL-06, blocked states STA-06 and ACT-06, label truncation ACT-12, success messages FBK-01 and FBK-05), this chapter keeps only the wording point and points there.

## Rules

### WRD-01 · Neutral choices that show their cost

- **Rule:** Name each choice neutrally, by what it does. Never word the decline or exit option as a loss, a guilt trip or a joke at the user's expense. When an option or action has a cost or a side effect (an extra fee, a deduction, it also prints, sends, posts or charges), say so in its label. For outcome labels on buttons in general see ACT-07; for confirm-dialog buttons see SAF-02.
- **Why:** Loss-framed decline wording uses loss aversion to pressure people instead of informing them. A label that shows the trade-off lets people see the cost before they commit. A generic answer such as OK leaves the user to work out from the title what will actually happen.
- **Research:** Supported - [NN/g: OK-Cancel or Cancel-OK?](https://www.nngroup.com/articles/ok-cancel-or-cancel-ok/) · [Deceptive Patterns: Confirmshaming](https://www.deceptive.design/types/confirmshaming) · [FTC: Historic $2.5 Billion Settlement Against Amazon](https://www.ftc.gov/news-events/news/press-releases/2025/09/ftc-secures-historic-25-billion-settlement-against-amazon). Name a button by what it does and replace Yes/No with options that summarise each outcome (NN/g, also in its article on confirmation dialogs).
- **Exceptions:** Short fixed answers can stand only where the question itself names both outcomes; generic answers are not recommended. A native system dialog whose buttons the platform fixes follows the platform.
- **How to apply:** Give a fee, surcharge, discount or deduction a label that says whether it adds or subtracts (a paid express option, a service fee added to the total). Give an action that also prints, sends, posts or charges a label that says so (save and print, pay and place order). Word the decline as plainly as the accept: not now, keep current plan, continue without. If the shared dialog component fixes its button texts, add an option for outcome labels there rather than hand-building a dialog on one screen.
- **How to check:** In the strings, no decline or dismiss label is phrased as losing something or as an admission, and every fee or discount label says add or subtract. In the running UI, read each option without its title: it still says what happens and what it costs.

### WRD-02 · One grammatical form per message; gender-neutral Hebrew

- **Rule:** Within one message or dialog, keep one grammatical person, voice and form. Word an error or refusal as what to do, not only as what is wrong; the content of that instruction (what is wrong, what to do, where) is owned by VAL-06. In Hebrew products, write new text in the gender-neutral form: יש ל… plus an infinitive in messages and hints (יש להזין כתובת דוא״ל תקינה), a verbal noun on buttons and actions (שמירה, הדפסה, הוספת תלמיד, ביטול הזמנה). Never use a masculine imperative (הזן, בחר, שים לב) or a slashed form that spells out both genders (שים/שימי לב). Do not append a sentence in a different form to an existing message.
- **Why:** An instruction gives the next step directly; a bare invalid or required leaves the user to work out the fix. A message that switches between person, gender or register reads as unedited (inference). In a gendered language a masculine-only imperative addresses part of the audience, and a slashed form is clumsy to read (inference; no Hebrew style source was checked).
- **Research:** Supported - [GOV.UK: Error message](https://design-system.service.gov.uk/components/error-message/) · [NN/g: Error-Message Guidelines][r1] · [W3C: Understanding SC 3.3.3 Error Suggestion](https://www.w3.org/WAI/WCAG22/Understanding/error-suggestion). Write empty-field errors as instructions, and avoid a generic this-field-is-required text, invalid and please; WCAG 3.3.3 (AA) requires a known correction to be suggested.
- **Exceptions:** A message that comes from a server or a third party is shown as received, or mapped to your own text. Existing text keeps its form until someone decides to reword it as a whole; a neutral sentence glued onto a masculine message is worse than either.
- **How to apply:** Write the global field-error texts (required, invalid format, out of range) once per language in the shared validation layer, as instructions in the chosen form, rather than per field. In Hebrew: messages and hints use יש ל + infinitive, buttons and menu items use a verbal noun, titles use a noun phrase. Decide the form for other gendered languages (Arabic, for example) the same way and record it in the content style guide.
- **How to check:** Each new message keeps one person and form throughout. In Hebrew strings, no new key uses a masculine imperative, an אתה-form question or a slash between gender forms. Every field error says what to do.

### WRD-03 · No second reading; one name per thing

- **Rule:** Before shipping a label, ask someone outside the feature how they read it next to the fields around it, and pick a word with only the intended reading. Use one name per thing across titles, menus, buttons and messages, and do not use one word for two different things in the same product (for example the same word for dismissing a dialog and for cancelling an order).
- **Why:** Inside a familiar product the team no longer sees the second reading (inference). Two names for one thing make people wonder whether they are two things.
- **Research:** Partial - [NN/g: Plain Language Is for Everyone, Even Experts](https://www.nngroup.com/articles/plain-language-experts/) · [NN/g: 10 Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/) · [ZDNet: Expedia on how one extra data field can cost $12m](https://www.zdnet.com/article/expedia-on-how-one-extra-data-field-can-cost-12m/). Testing a label with outsiders is backed by Furnas et al., The Vocabulary Problem (CACM, 1987): two people pick the same term for the same thing well under 20% of the time (from knowledge, not re-verified).
- **Exceptions:** A domain term the audience already knows and uses stays, even if an outsider would read it differently.
- **How to apply:** Keep a glossary (one row per concept, with its word in each language) in the content style guide or the translation tool, search it before adding a string, and reuse the existing word. Within a flow, keep the entity's name the same in the title, the menu items and the messages. Where an action word would collide with a component word (cancel an order next to a dismiss button), name the object in the action label. For new labels on high-stakes fields (payment, identity, address), run a quick read test with someone outside the team.
- **How to check:** In a feature's strings, no entity appears under two names and no word carries two meanings. In the running UI, each label beside a payment, identity or address field has only one plausible reading.

### WRD-04 · Plain words for statuses and codes

- **Rule:** Write statuses in plain, user-facing words rather than system terms (FAILED, NULL, an enum key, an HTTP code). Where a technical value, abbreviation or code has to appear, show its meaning at least once nearby: a caption, the code with its description, help text or a tooltip.
- **Why:** Jargon on its own does not answer the question the user actually has.
- **Research:** Supported - [NN/g: Error-Message Guidelines][r1] · [W3C: Understanding SC 3.1.4 Abbreviations](https://www.w3.org/WAI/WCAG22/Understanding/abbreviations) · [W3C Internationalization: Text size in translation][r2]. Avoid jargon; hide obscure codes and abbreviations or show them for diagnosis only.
- **Exceptions:** Standard abbreviations of the field that users expect (accounting, medicine, units) may stay. An error code kept for support can follow the plain message.
- **How to apply:** Map every status value to a display label per language in one place (the status component or a lookup table) and never render the raw value. Show codes as code plus description in pickers, lists and table cells. Translate the component library's own strings too: raw true / false, ON / OFF or English fallback text must not leak into a localized UI. Prefer full words in new captions; give an unavoidable abbreviation an expansion (a tooltip or an `abbr` element) and a note for translators.
- **How to check:** In the running UI, in every language, no raw enum value, boolean or error key is visible, and every code column, chip or badge shows its meaning. New abbreviations carry an expansion.

### WRD-05 · Wording a blocked state

- **Rule:** When and how an unavailable action is answered (hide, disable or explain) is owned by STA-06 and ACT-06. Once you answer with text, name both the state and what the user can still do: where to fix it, what to do instead, or when it becomes possible. Write a settings location as its full navigation path with one separator (Settings › Billing › Payment methods). When a flow refuses at the end, say whether what the user entered is kept.
- **Why:** A bare state is a dead end. Adding the remaining option points the user forward.
- **Research:** Supported - [NN/g: Error-Message Guidelines][r1] · [GOV.UK: Service unavailable pages][r3]. NN/g's own out-of-stock example says merely stating the problem is not enough: offer remedies such as a restock notice or a return date.
- **Exceptions:** A permission refusal can be one shared message that says who can grant access. An action with no working backend should not be offered at all (STA-03).
- **How to apply:** Write each refusal in two parts: the reason, then the path (the screen with its navigation path, the action that unlocks it, the alternative, or the date). Record the navigation-path format and its separator in the content style guide so every message writes it the same way.
- **How to check:** Every new refusal or unavailable message has a second clause that names a place, an action, an alternative or a time.

### WRD-06 · Fit the longest locale

- **Rule:** Check every new label against the longest of the supported languages, not the source language: compare its lengths and view the tightest container that shows it (button row, footer, menu, table header, tab, chip) in the longest one. Labels never truncate; pairs that can grow wrap or stack full width (ACT-12 owns that).
- **Why:** Translated strings get longer and overflow a layout that only fits the original. A cut label can remove exactly the word that tells two actions apart.
- **Research:** Supported - [W3C Internationalization: Text size in translation][r2] · [W3C: Understanding SC 1.4.12 Text Spacing][r4]. W3C, quoting IBM averages, gives 200-300% expansion for strings up to 10 characters, 180-200% for 11-20 and about 130% above 70, and says to let text reflow and avoid fixed-width containers.
- **Exceptions:** Short fixed labels that cannot grow (Yes, No, Close) can share a row safely - a layout point only.
- **How to apply:** Make buttons and other tight containers size to their content in the shared button, footer, tab and chip components (no fixed widths, no forced single line with an ellipsis on labels), so every screen inherits it. Review new screens with the longest real translation, or with a pseudo-localized build that pads every string, at the narrowest width.
- **How to check:** No fixed width, max-width, forced single line or text ellipsis on a button or action label. In the running UI, new screens viewed in the longest language at phone width show every label whole.

### WRD-07 · About two sentences, then stop

- **Rule:** Keep an inline explanation (a hint, a warning, a dialog body) to about two sentences, add one example only if it helps, and where a statement relies on a rule, a policy or a setting, name it. Treat the two-sentence figure as a house heuristic, not a measured limit. Do not repeat the title in the body.
- **Why:** People read text in the middle of a task only if it is short. A factual claim is easier to trust and to act on when it says where it comes from.
- **Research:** Partial - [NN/g: Concise, SCANNABLE, and Objective][r5] · [Apple HIG: Alerts][r6] · [NN/g: Error-Message Guidelines][r1]. Brevity holds: NN/g (1997) measured 58% higher usability for concise text; Apple says alert text should be as short as possible, in complete sentences, added only if it adds value, with titles under two lines.
- **Exceptions:** Legal or regulatory text that must be complete belongs behind a link or an expandable section, not in the dialog body. Technical details kept for support go below the message.
- **How to apply:** In a warning or refusal, use the first sentence for the cause and the second for the fix. When the user needs a list (missing fields, skipped items), show a list rather than one long paragraph; if the shared dialog cannot show a list or a hint area, add that to the component instead of padding the text.
- **How to check:** New dialog, hint and warning strings run to about two sentences at most and do not open with the word that is already the title.

### WRD-08 · Say the consequence where the user commits

- **Rule:** At an irreversible or risky-looking commit (pay, subscribe, place an order, submit an application, cancel a booking, delete an account), state the one fact that answers the last doubt, directly beside the commit button or in its confirmation: what will and will not happen, whether it can be changed or cancelled later and where, and when any charge happens. Where an optional alternative path is offered beside the main one (sign in, save as draft), say in one line what it gives. Do this once, briefly, and only where the doubt is real.
- **Why:** Knowing a choice is not final lowers the fear of choosing wrong. Naming what an optional path gives lets the user judge whether it is worth the extra effort.
- **Research:** Partial - [NN/g: Confirmation Dialogs Can Prevent User Errors](https://www.nngroup.com/articles/confirmation-dialog/) · [W3C: Understanding SC 3.3.4 Error Prevention (Legal, Financial, Data)](https://www.w3.org/WAI/WCAG22/Understanding/error-prevention-legal-financial-data). Stating the consequence at an irreversible commit, and only there, is well supported: a confirmation should explain what is about to happen and be kept for serious or irreversible actions, because people who are warned too often stop paying attention; undo is preferred where possible.
- **Exceptions:** Not on routine saves: a line under every button becomes noise. Not as a substitute for a disclosure that belongs earlier: a mandatory fee belongs in the price itself (COM-01).
- **How to apply:** Give the shared button bar, form footer or checkout summary an optional helper-text slot under the primary action, rather than placing text by hand on each screen. Keep the line to one factual sentence, and make sure it is true for every case (no no-charge-today line if some users are charged). If the action already confirms, put the consequence in the confirmation body (SAF-01). The committed total sits beside the action, not only in this line (TOT-04).
- **How to check:** Each irreversible or paid commit has one consequence line or one confirmation sentence; routine saves have none; the claim in the line matches what the system actually does.

### WRD-09 · Facts and figures, not adjectives

- **Rule:** Describe outcomes, products and states with specific, checkable facts (counts, amounts, record numbers, dates, durations, test results) rather than quality words (fast, best, premium, successfully).
- **Why:** Specific figures inform the reader and can be believed. Vague adjectives do neither.
- **Research:** Supported - [NN/g: Concise, SCANNABLE, and Objective][r5] · [GOV.UK: Service unavailable pages][r3]. NN/g's 1997 study measured 27% higher usability for objective writing than for promotional writing.
- **Exceptions:** A short generic confirmation is acceptable where a shared component owns it and the result is visible right after; naming the record in success messages is FBK-01 and FBK-05.
- **How to apply:** In batch and bulk results, report counts and totals as parameters (done, out of how many, how many failed). In product and landing copy, replace each superlative with the fact behind it, or delete it.
- **How to check:** A new message after a batch operation carries at least one count parameter. Product and landing copy contains no superlative without a fact beside it.

### WRD-10 · Isolate left-to-right identifiers in right-to-left text

- **Rule:** In right-to-left text, put identifiers that mix digits with Latin letters, `+`, `-`, `/` or other neutral characters (phone numbers, URLs, e-mail addresses, alphanumeric codes, order or account numbers with separators) in an isolating element: `<bdi>`, an inline element with `dir="ltr"` when the value is always left-to-right, or their own column. In plain-text strings where markup cannot be used (native alerts, notifications, toasts, SMS, plain-text e-mail, window titles), wrap the value in the Unicode isolates U+2068 FIRST STRONG ISOLATE … U+2069 POP DIRECTIONAL ISOLATE, or U+2066 LEFT-TO-RIGHT ISOLATE … U+2069 when it is always left-to-right. Values produced by the platform's currency and date formatters, and plain integers, need none.
- **Why:** Neutral characters near a number can be reordered by the bidirectional algorithm, so a phone number, code or address can display scrambled (inference, confirmed by W3C below).
- **Research:** Supported - [W3C Internationalization: Inline markup and bidirectional text in HTML](https://www.w3.org/International/articles/inline-bidi-markup/) · [W3C: Understanding SC 1.4.12 Text Spacing][r4]. Wrap each opposite-direction phrase in markup that sets its direction; for text inserted at runtime use `dir="auto"` or `<bdi>` (which behaves as `dir="auto"`).
- **Exceptions:** A value alone in its own table cell needs nothing more. An amount is never forced to `dir="ltr"` or `direction: ltr` (NUM-08); a `<bdi>` around formatted money or a date is allowed but not required.
- **How to apply:** Do the isolation once, in shared places: the component that renders identifiers inside running text, the message or notification helper that fills placeholders (it can wrap every interpolated value in FSI … PDI), and the code-plus-description formatter used by pickers. Never put `dir="ltr"` on a block element inside right-to-left content: it also aligns the block to the opposite edge. On native platforms use the platform's bidi helper for the same job (for example Android's `BidiFormatter`). Truncate identifiers in the middle, not at the end (NUM-10).
- **How to check:** In templates, an identifier interpolated into right-to-left running text sits in `<bdi>` or an inline `dir="ltr"` element; in plain-text message strings, interpolated identifiers are wrapped in U+2068 … U+2069; no block element inside right-to-left content carries `dir="ltr"`; formatted amounts and dates are not forced left-to-right. In the running UI, check a phone number with a leading `+`, a code with a dash and a URL inside a Hebrew or Arabic sentence.

### WRD-11 · Lead with the word that tells actions apart

- **Rule:** When several action labels share an object (print order, cancel order), put the distinguishing verb first where the language allows. When the context already names the object (a dialog about one order, the menu on its row), drop the noun that both labels repeat and keep the verbs.
- **Why:** Repeated nouns cause both the extra length and the ambiguity.
- **Research:** Partial - [NN/g: First 2 Words](https://www.nngroup.com/articles/first-2-words-a-signal-for-scanning/) · [W3C Internationalization: Text size in translation][r2]. Users see about the first two words of list items, so front-load the distinguishing terms - but NN/g tested links and headings, not buttons or menu items, so applying it to action labels is an extrapolation, and surviving truncation is inference.
- **Exceptions:** Keep the noun where a screen offers actions on more than one object, or where a lone verb would collide with a component word (a bare Cancel next to a dismiss button, SAF-02).
- **How to apply:** Write action labels verb-first in every language, and check the translations, not only the source. In row menus and single-record dialogs, use the verbs alone.
- **How to check:** Sibling action labels start with different words, and no label repeats an object its menu or dialog title already names, unless it is needed to disambiguate.

### WRD-12 · No all-capitals English; one case style

- **Rule:** Never write an English label or button entirely in capitals, whether in the string or through a style that uppercases it (acronyms such as PDF, CSV and VAT aside). Choose sentence case or title case for UI labels once, on platform convention and consistency rather than on legibility claims, record it in the content style guide, and apply it everywhere.
- **Why:** Capitals add visual noise and read as marketing. The rule rests on consistency and on the platform style guides.
- **Research:** Partial - [Microsoft Style Guide: Capitalization](https://learn.microsoft.com/en-us/style-guide/capitalization) · [Apple HIG: Alerts][r6] · [Arditi & Cho, Letter case and text legibility (Vision Research, 2007)](https://pubmed.ncbi.nlm.nih.gov/17675132/). Never all capitals is supported (Microsoft: do not use all uppercase).
- **Exceptions:** Scripts without letter case (Hebrew, Arabic and others). Acronyms stay in capitals.
- **How to apply:** Set the case style in the design system's typography, and check the component library's defaults: some uppercase button text by default. When adding a string, match the recorded style.
- **How to check:** No English string is written entirely in capitals (acronyms aside), no button or tab style applies an uppercase text transform, and new strings follow the recorded case style.

[r1]: https://www.nngroup.com/articles/error-message-guidelines/
[r2]: https://www.w3.org/International/articles/article-text-size
[r3]: https://design-system.service.gov.uk/patterns/service-unavailable-pages/
[r4]: https://www.w3.org/WAI/WCAG22/Understanding/text-spacing
[r5]: https://www.nngroup.com/articles/concise-scannable-and-objective-how-to-write-for-the-web/
[r6]: https://developer.apple.com/design/human-interface-guidelines/alerts
