# Microcopy, voice & localization

Part of the ux-guidelines skill · rule prefix `WRD` · each rule's Research line says how well published research backs it.

This chapter covers the wording rules that apply on every surface: how labels, messages and dialog text are phrased, plain language and one name per thing, and what happens to text in translation and in right-to-left layouts. Where another chapter owns the behaviour (outcome labels on buttons ACT-07, confirm-dialog labels SAF-02, error content VAL-06, blocked states STA-06 and ACT-06, label truncation ACT-12, success messages FBK-01 and FBK-05), this chapter keeps only the wording point and points there.

## Rules

### WRD-01 · Neutral choices that show their cost

- **Rule:** Name each choice neutrally, by what it does. Never word the decline or exit option as a loss, a guilt trip or a joke at the user's expense. When an option or action has a cost or a side effect (an extra fee, a deduction, it also prints, sends, posts or charges), say so in its label. For outcome labels on buttons in general see ACT-07; for confirm-dialog buttons see SAF-02.
- **Research:** Supported
- **Exceptions:** Short fixed answers can stand only where the question itself names both outcomes; no source supports generic answers. A native system dialog whose buttons the platform fixes follows the platform.
- **How to check:** In the strings, no decline or dismiss label is phrased as losing something or as an admission, and every fee or discount label says add or subtract. In the running UI, read each option without its title: it still says what happens and what it costs.

### WRD-02 · One grammatical form per message; gender-neutral Hebrew

- **Rule:** Within one message or dialog, keep one grammatical person, voice and form. Word an error or refusal as what to do, not only as what is wrong; the content of that instruction (what is wrong, what to do, where) is owned by VAL-06. In Hebrew products, write new text in the gender-neutral form: יש ל… plus an infinitive in messages and hints (יש להזין כתובת דוא״ל תקינה), a verbal noun on buttons and actions (שמירה, הדפסה, הוספת תלמיד, ביטול הזמנה). Never use a masculine imperative (הזן, בחר, שים לב) or a slashed form that spells out both genders (שים/שימי לב). Do not append a sentence in a different form to an existing message.
- **Research:** Supported
- **Exceptions:** A message that comes from a server or a third party is shown as received, or mapped to your own text. Existing text keeps its form until someone decides to reword it as a whole; a neutral sentence glued onto a masculine message is worse than either.
- **How to check:** Each new message keeps one person and form throughout. In Hebrew strings, no new key uses a masculine imperative, an אתה-form question or a slash between gender forms. Every field error says what to do.

### WRD-03 · No second reading; one name per thing

- **Rule:** Before shipping a label, ask someone outside the feature how they read it next to the fields around it, and pick a word with only the intended reading. Use one name per thing across titles, menus, buttons and messages, and do not use one word for two different things in the same product (for example the same word for dismissing a dialog and for cancelling an order).
- **Research:** Partial
- **Exceptions:** A domain term the audience already knows and uses stays, even if an outsider would read it differently.
- **How to check:** In a feature's strings, no entity appears under two names and no word carries two meanings. In the running UI, each label beside a payment, identity or address field has only one plausible reading.

### WRD-04 · Plain words for statuses and codes

- **Rule:** Write statuses in plain, user-facing words rather than system terms (FAILED, NULL, an enum key, an HTTP code). Where a technical value, abbreviation or code has to appear, show its meaning at least once nearby: a caption, the code with its description, help text or a tooltip.
- **Research:** Supported
- **Exceptions:** Standard abbreviations of the field that users expect (accounting, medicine, units) may stay. An error code kept for support can follow the plain message.
- **How to check:** In the running UI, in every language, no raw enum value, boolean or error key is visible, and every code column, chip or badge shows its meaning. New abbreviations carry an expansion.

### WRD-05 · Wording a blocked state

- **Rule:** When and how an unavailable action is answered (hide, disable or explain) is owned by STA-06 and ACT-06. Once you answer with text, name both the state and what the user can still do: where to fix it, what to do instead, or when it becomes possible. Write a settings location as its full navigation path with one separator (Settings › Billing › Payment methods). When a flow refuses at the end, say whether what the user entered is kept.
- **Research:** Supported
- **Exceptions:** A permission refusal can be one shared message that says who can grant access. An action with no working backend should not be offered at all (STA-03).
- **How to check:** Every new refusal or unavailable message has a second clause that names a place, an action, an alternative or a time.

### WRD-06 · Fit the longest locale

- **Rule:** Check every new label against the longest of the supported languages, not the source language: compare its lengths and view the tightest container that shows it (button row, footer, menu, table header, tab, chip) in the longest one. Labels never truncate; pairs that can grow wrap or stack full width (ACT-12 owns that).
- **Research:** Supported
- **Exceptions:** Short fixed labels that cannot grow (Yes, No, Close) can share a row safely - a layout point only.
- **How to check:** No fixed width, max-width, forced single line or text ellipsis on a button or action label. In the running UI, new screens viewed in the longest language at phone width show every label whole.

### WRD-07 · About two sentences, then stop

- **Rule:** Keep an inline explanation (a hint, a warning, a dialog body) to about two sentences, add one example only if it helps, and where a statement relies on a rule, a policy or a setting, name it. Treat the two-sentence figure as a house heuristic, not a measured limit. Do not repeat the title in the body.
- **Research:** Partial
- **Exceptions:** Legal or regulatory text that must be complete belongs behind a link or an expandable section, not in the dialog body. Technical details kept for support go below the message.
- **How to check:** New dialog, hint and warning strings run to about two sentences at most and do not open with the word that is already the title.

### WRD-08 · Say the consequence where the user commits

- **Rule:** At an irreversible or risky-looking commit (pay, subscribe, place an order, submit an application, cancel a booking, delete an account), state the one fact that answers the last doubt, directly beside the commit button or in its confirmation: what will and will not happen, whether it can be changed or cancelled later and where, and when any charge happens. Where an optional alternative path is offered beside the main one (sign in, save as draft), say in one line what it gives. Do this once, briefly, and only where the doubt is real.
- **Research:** Partial
- **Exceptions:** Not on routine saves: a line under every button becomes noise. Not as a substitute for a disclosure that belongs earlier: a mandatory fee belongs in the price itself (COM-01).
- **How to check:** Each irreversible or paid commit has one consequence line or one confirmation sentence; routine saves have none; the claim in the line matches what the system actually does.

### WRD-09 · Facts and figures, not adjectives

- **Rule:** Describe outcomes, products and states with specific, checkable facts (counts, amounts, record numbers, dates, durations, test results) rather than quality words (fast, best, premium, successfully).
- **Research:** Supported
- **Exceptions:** A short generic confirmation is acceptable where a shared component owns it and the result is visible right after; naming the record in success messages is FBK-01 and FBK-05.
- **How to check:** A new message after a batch operation carries at least one count parameter. Product and landing copy contains no superlative without a fact beside it.

### WRD-10 · Isolate left-to-right identifiers in right-to-left text

- **Rule:** In right-to-left text, put identifiers that mix digits with Latin letters, `+`, `-`, `/` or other neutral characters (phone numbers, URLs, e-mail addresses, alphanumeric codes, order or account numbers with separators) in an isolating element: `<bdi>`, an inline element with `dir="ltr"` when the value is always left-to-right, or their own column. In plain-text strings where markup cannot be used (native alerts, notifications, toasts, SMS, plain-text e-mail, window titles), wrap the value in the Unicode isolates U+2068 FIRST STRONG ISOLATE … U+2069 POP DIRECTIONAL ISOLATE, or U+2066 LEFT-TO-RIGHT ISOLATE … U+2069 when it is always left-to-right. Values produced by the platform's currency and date formatters, and plain integers, need none.
- **Research:** Supported
- **Exceptions:** A value alone in its own table cell needs nothing more. An amount is never forced to `dir="ltr"` or `direction: ltr` (NUM-08); a `<bdi>` around formatted money or a date is allowed but not required.
- **How to check:** In templates, an identifier interpolated into right-to-left running text sits in `<bdi>` or an inline `dir="ltr"` element; in plain-text message strings, interpolated identifiers are wrapped in U+2068 … U+2069; no block element inside right-to-left content carries `dir="ltr"`; formatted amounts and dates are not forced left-to-right. In the running UI, check a phone number with a leading `+`, a code with a dash and a URL inside a Hebrew or Arabic sentence.

### WRD-11 · Lead with the word that tells actions apart

- **Rule:** When several action labels share an object (print order, cancel order), put the distinguishing verb first where the language allows. When the context already names the object (a dialog about one order, the menu on its row), drop the noun that both labels repeat and keep the verbs.
- **Research:** Partial
- **Exceptions:** Keep the noun where a screen offers actions on more than one object, or where a lone verb would collide with a component word (a bare Cancel next to a dismiss button, SAF-02).
- **How to check:** Sibling action labels start with different words, and no label repeats an object its menu or dialog title already names, unless it is needed to disambiguate.

### WRD-12 · No all-capitals English; one case style

- **Rule:** Never write an English label or button entirely in capitals, whether in the string or through a style that uppercases it (acronyms such as PDF, CSV and VAT aside). Choose sentence case or title case for UI labels once, on platform convention and consistency rather than on legibility claims, record it in the content style guide, and apply it everywhere.
- **Research:** Partial
- **Exceptions:** Scripts without letter case (Hebrew, Arabic and others). Acronyms stay in capitals.
- **How to check:** No English string is written entirely in capitals (acronyms aside), no button or tab style applies an uppercase text transform, and new strings follow the recorded case style.
