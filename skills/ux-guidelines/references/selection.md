# Selection controls

Part of the ux-guidelines skill · rule prefix `SEL` · each rule's Research line says how well published research backs it.

This chapter covers how a user picks a value: whether the options are visible (radio group, option cards, chips, a segmented control) or hidden (dropdown, picker), checkbox or switch, single or multiple choice, what is preselected, and how a multi-row selection says what it covers. A choice that is overlooked, defaulted without being seen or made by accident produces a wrong order, a wrong payment or a wrong record, not just a slower form.

## Summary

| ID | Rule | Research |
| --- | --- | --- |
| SEL-01 | Preselect only the usual value; keep consequential defaults visible where users commit | contested |
| SEL-02 | A multi-row selection shows its count; select-all-matching is a separate step | partial |
| SEL-03 | Show a few fixed options openly; use a picker for long or growing lists | supported |
| SEL-04 | Radio buttons for one-of-many, checkboxes only for independent flags | supported |
| SEL-05 | Checkbox when a button commits later; a switch only for instant effect | supported |
| SEL-06 | Make the selected option unmistakable and the whole option clickable | partial |
| SEL-07 | Let each option explain itself with a short hint or its figure | partial |
| SEL-08 | Keep a narrowed field on screen and refresh its options in place | partial |
| SEL-09 | Show an unavailable option in place, marked, rather than removing it | supported |
| SEL-10 | Never pre-tick a consent or acknowledgement checkbox | supported |

## Rules

### SEL-01 · Defaults: the usual value, kept visible

- **Rule:** A required single choice may start on its usual value - the most common answer, or one the system genuinely knows (a saved preference, a configured setting, the user's last choice) - but never on an arbitrary one such as the first or alphabetical option. When the choice is consequential (a size, a delivery address, a payment method, a destination account), either leave it empty and required, or keep the default visible on the screen where the user commits and repeat it on the review step; never leave it visible only inside a collapsed section. When the usual value is personal and cannot be known (a clothing size), do not preselect at all.
- **Why:** A preselected value removes the missing-value error and lets an undecided user move on.
- **Research:** Contested - [NN/g: The Power of Defaults](https://www.nngroup.com/articles/the-power-of-defaults/); [NN/g: Radio Buttons: Select One by Default or Leave All Unselected?](https://www.nngroup.com/articles/radio-buttons-default-selection/); [GOV.UK Design System: Radios](https://design-system.service.gov.uk/components/radios/). NN/g recommends pre-populating the most common value, never an arbitrary one, and preselecting a radio in most cases. GOV.UK says never to preselect radios or checkboxes, because users then miss the question or submit the wrong answer. Every source supports keeping a default visible where the user commits; Pernice (NN/g) suggests a confirmation step or putting the choice in the button label. Baymard ([Always Use Buttons for Size Selection](https://baymard.com/blog/use-buttons-for-size-selection), 2021) reports that several testers never looked at the size dropdown and kept the default size, and treats a wrong-size purchase as a risk; the record does not show a completed purchase. A figure that 60% of users read a default as a recommendation circulates in blogs but could not be traced to NN/g and is not cited.
- **Exceptions:** A field with no safe usual value, or a setting that has not been configured, stays empty and required. Search and filter forms default to all or none, which is a different case. Badging one plan as recommended is a visual recommendation, not a preselection; keep it honest (see the commerce chapter).
- **How to apply:** For each preselected field, write down where the default comes from; if the answer is "it was first in the list", remove it. Show consequential defaults on the review or summary step, and echo them in the header of any collapsed section that holds them (FLW-09). Reading a missing setting as empty, never as the first option or zero, belongs in the shared settings helper.
- **How to check:** Every preselected value is the usual value (check against data), not the first item. Consequential defaults appear on the review step and are visible without opening anything. Whether a field is consequential is judgement.

### SEL-02 · A multi-row selection states what it covers

- **Rule:** Wherever rows are selected for a bulk or transfer action, show how many are selected next to the action, ideally against the total (for example 12 of 80 selected), and count the selected rows only, not every row in the list. Make the header select-all act on a set whose size the user can see (the current page, or the rows loaded). Extending the selection to every matching row must be a separate, explicit step offered after select-all, never a side effect of the header checkbox.
- **Why:** Right before a bulk action the user has to know exactly which records it will hit. On a lazily loaded list the header checkbox leaves the meaning of all unclear (80 loaded against 2,431 in the inbox). A stated count, plus a deliberate second step for the whole result, removes the doubt.
- **Research:** Partial - [PatternFly: Bulk selection](https://www.patternfly.org/patterns/bulk-selection); [NN/g: Data Tables: Four Major User Tasks](https://www.nngroup.com/articles/data-tables/); [IBM Carbon: Data table usage](https://carbondesignsystem.com/components/data-table/usage/). PatternFly shows a selected-count label and separates selecting the page from selecting everything across pages, which matches the rule. NN/g and Carbon support select-all and batch-action bars but do not mention a count. No source covers infinite scroll or lazy loading; that part rests on sound but unsourced reasoning. A changing count should be announced to assistive technology, for example in a polite live region (WCAG 2.2 SC 4.1.3 Status Messages, AA). In RTL text the number should be bidi-isolated inside the sentence.
- **Exceptions:** When the whole result is loaded and visible in one list, the count alone is enough and no second step is needed.
- **How to apply:** Put the selected count and the select-all-matching banner in the shared table or list component, so every bulk action gets them. Use one translatable string with count and total placeholders and proper plural rules for each language. Repeat the count in the bulk action's confirmation (see the safety chapter). On mobile card lists, do not show selection checkboxes that nothing acts on.
- **How to check:** Tick some rows: the count updates next to the action and is announced. On a paginated or lazy list, the header checkbox selects only the visible or loaded set and then offers to select all matching rows. A pane footer that totals all rows is not mistaken for the selection count.

### SEL-03 · Few fixed options: show them; long or growing lists: a picker

- **Rule:** For a small, fixed set of mutually exclusive options in a form, show every option at once - a radio group, option cards, chips or a segmented control - instead of a closed dropdown. Four or fewer is the safe range; five or six is a judgement call on label length and layout. Once the list reaches about five to seven or more, is driven by data, or can grow, use a dropdown or a searchable picker. Two or three modes of one setting suit a segmented control; a handful of date or time slots suit tappable chips.
- **Why:** Users overlook a closed dropdown even right beside the main button, and each open-and-scroll step is a chance to give up. Visible options take one click and can be compared at a glance, while an open menu also covers the fields around it. The other side holds too: a long list rendered as radios takes over the screen and pushes the next fields and the submit button out of reach.
- **Research:** Supported - [NN/g: Listboxes vs. Dropdown Lists](https://www.nngroup.com/articles/listbox-dropdown/); [Baymard: Always Use Buttons for Size Selection](https://baymard.com/blog/use-buttons-for-size-selection); [GOV.UK Design System: Radios](https://design-system.service.gov.uk/components/radios/). NN/g also keeps a dropdown for few options when an optimal default exists and seeing the selected value matters more than comparing alternatives. Baymard's 71% / 28% figures are correct for 2021, cover desktop benchmark sites selling products in many sizes, and the 71% is up from 63% in 2017. GOV.UK allows inline (horizontal) radios only for two short options.
- **Exceptions:** A list users can extend stays a picker even when it is short today. Cells in a dense data grid keep a dropdown whatever the count. Long translated labels that break the layout get a vertical layout or more width, not a fallback to a dropdown. The rule is about form fields; row menus are a different case.
- **How to apply:** Offer a radio group with vertical and horizontal layouts, a segmented control and selectable chips in the design system, and let search and filter builders use a radio-style option for small fixed sets. Use the horizontal layout only for two to four short labels, checked against the longest locale (Arabic and German labels often run long). Changing an established dropdown into visible options in an existing product is a visible change worth flagging to its owners.
- **How to check:** A dropdown whose options are a fixed list of four or fewer is a candidate for visible options; a radio group with dozens of options should be a picker. Check horizontal layouts in the longest locale. Whether a list is extensible is judgement.

### SEL-04 · Radio for one-of-many, checkbox for independent flags

- **Rule:** Use radio buttons when exactly one option can hold, and checkboxes only when each option can be on or off independently. Never present an either/or choice as checkboxes. Use a single checkbox for one on/off option only when its label makes both states clear; otherwise offer two labelled radios.
- **Why:** Users read the control's shape as the selection rule: a square box says pick several, a round one says pick one.
- **Research:** Supported - [NN/g: Checkboxes vs. Radio Buttons](https://www.nngroup.com/articles/checkboxes-vs-radio-buttons/); [GOV.UK Design System: Checkboxes](https://design-system.service.gov.uk/components/checkboxes/). NN/g adds that a single checkbox suits one on/off option, and that two labelled radios are better where the label cannot say clearly what checked and unchecked mean. The shape convention does not change in RTL; only the control's position relative to its label mirrors.
- **Exceptions:** An exclusive none-of-these item in a checkbox group may untick its siblings (GOV.UK's sanctioned exclusive behaviour).
- **How to apply:** Model the data first: a field that holds one value is edited through one radio group (few options) or one picker (many); a boolean or a set of independent flags uses checkboxes. Do not build mutually exclusive checkboxes with code that unticks the others.
- **How to check:** No single-valued field is written by more than one checkbox, and no checkbox handler clears its siblings except for a none-of-these item.

### SEL-05 · Checkbox when a button commits; a switch only for an instant effect

- **Rule:** A yes/no that takes effect only when Save, Submit, Apply or Next is pressed is a checkbox. A switch is for a setting that applies the moment it is flipped (dark mode, notifications on, a live filter), with no commit step afterwards. Do not mix switches into a form that ends in a submit button. Label a switch by what its on state does.
- **Why:** A checkbox signals a yes that waits for the button.
- **Research:** Supported - [NN/g: Toggle-Switch Guidelines](https://www.nngroup.com/articles/toggle-switch-guidelines/); [Microsoft: Guidelines for toggle switch controls](https://learn.microsoft.com/en-us/windows/apps/develop/ui/controls/toggles). Both say a toggle should take effect immediately and that a checkbox fits when the user must still press Submit or Next. NN/g also advises against toggles in long forms that end in a submit button. A switch's label should describe the on state. Switch direction in RTL was not checked against a source.
- **Exceptions:** A settings page that saves each change immediately may use switches throughout; a settings page with a Save button uses checkboxes.
- **How to apply:** Offer both controls in the design system and document the instant-effect rule in the switch component's guidance. Before building a switch for RTL locales, confirm which side means on for your platform.
- **How to check:** Any switch inside a form that ends in a submit button is a defect. Flip each switch: its effect is visible immediately.

### SEL-06 · An unmistakable selected state on a fully clickable option

- **Rule:** Mark the chosen option with a cue that is not colour alone (a filled marker, a check mark) and that contrasts at least 3:1 with its surroundings; a double cue, such as a filled marker plus a heavier border or fill, is stronger. Make the whole option row or card, label included, the click target. Build an option card as one real control that exposes its selected state to assistive technology, with no other interactive element nested inside it.
- **Why:** A weak selected state leaves doubt about what was chosen, a larger target is easier to hit, and a non-colour cue keeps the selection readable without relying on hue (WCAG backs this, see Research).
- **Research:** Partial - [W3C: Understanding SC 1.4.11 Non-text Contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html); [W3C: Understanding SC 1.4.1 Use of Color](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html); [NN/g: Checkboxes vs. Radio Buttons](https://www.nngroup.com/articles/checkboxes-vs-radio-buttons/). What holds: a clickable label (NN/g; it also helps meet SC 2.5.8 Target Size, 24×24 CSS px, AA), a selected state that does not rely on colour alone (1.4.1, A), and 3:1 contrast for the dot, check or selected border (1.4.11, AA). WCAG needs only one non-colour cue, so the double cue is a stronger house choice, not a research finding.
- **Exceptions:** none stated.
- **How to apply:** Define the selected style once in the design system and measure it in every theme, including dark mode; a primary-coloured ring and dot alone may only just clear 3:1. Build option cards on native radio inputs wrapped in their label (or role radio with an aria-checked state inside a radiogroup). Do not hide the radio marker and leave colour as the only cue, do not nest a second button inside the card, and do not reuse the selected border to mean something else (such as an option that already has data).
- **How to check:** Take a greyscale screenshot: the selection is still obvious. Measure the selected cue's contrast. Click the label text: the option is selected. A screen reader announces the selected state. No interactive element is nested inside an option card.

### SEL-07 · Options that explain themselves

- **Rule:** When the option labels alone do not make the difference clear, give each option a short plain-language line, or the figure that sets it apart (a price, an amount, a duration, a count), so the user can compare before choosing.
- **Why:** A concrete hint or number makes options comparable without guessing what each label means. Hiding the difference forces the user to open the control, try an option or ask someone.
- **Research:** Partial - [GOV.UK Design System: Radios](https://design-system.service.gov.uk/components/radios/); [GOV.UK Design System: Checkboxes](https://design-system.service.gov.uk/components/checkboxes/); [NN/g: Listboxes vs. Dropdown Lists](https://www.nngroup.com/articles/listbox-dropdown/). GOV.UK supports a hint on each item, limited to one short sentence with no full stops and no links, because screen readers read the whole hint with the item. NN/g favours showing options together when an overview helps the task. A per-option hint must be linked to its option programmatically (aria-describedby).
- **Exceptions:** Short, self-evident labels (yes / no, income / expense) need no hint. A figure does not require a card: flat rows can replace bordered option boxes for three short labels while keeping the price difference on each row.
- **How to apply:** Give the radio and option-card components an optional per-option description line linked with aria-describedby, so screens do not build their own cards. Format money and numbers through the locale's formatter, never by concatenating a currency symbol, and bidi-isolate figures inside RTL option text (WRD-10).
- **How to check:** A user can compare the options without opening anything; each hint is announced with its option. Mostly judgement.

### SEL-08 · A narrowed field stays visible and refreshes in place

- **Rule:** When one choice narrows another field's options (country then region, bank then branch, colour then size), keep the dependent field on screen in its place, after its parent, and refresh its options there. Make the dependency obvious, for example by keeping the dependent field read-only with a hint until the parent is set. If a value the user chose is no longer valid, reset it and say so; never swap it silently. Do not move focus when the list refreshes, and announce the change.
- **Why:** Reopening and re-scrolling a list after every related change multiplies the effort; updating in place keeps the work already done.
- **Research:** Partial - [NN/g: Dropdowns: Design Guidelines](https://www.nngroup.com/articles/drop-down-menus/); [Baymard: Always Use Buttons for Size Selection](https://baymard.com/blog/use-buttons-for-size-selection); [GOV.UK Design System: Radios](https://design-system.service.gov.uk/components/radios/). These support keeping items in place (spatial consistency, NN/g). Counter-evidence: NN/g advises avoiding menus whose options change with a selection elsewhere on the page. Many products cannot avoid dependent fields, so the research becomes the conditions in the rule (an obvious dependency, reset with notice, an announced refresh, no focus move). A refreshed list should be announced (SC 4.1.3 Status Messages, AA; GOV.UK reports that revealed content is not always announced), and selecting must not move focus or navigate (SC 3.2.2 On Input, A).
- **Exceptions:** A choice that swaps in an entirely different set of fields (card details versus bank-transfer details) may show and hide those fields rather than refresh one list.
- **How to apply:** Support dependent fields in the shared form layer: a declared parent, a read-only state until the parent has a value, a reset with a visible notice when the old value becomes invalid, and a polite live-region announcement when the options change.
- **How to check:** Change the parent: the dependent field stays where it was, its options refresh, an invalid earlier choice is cleared with a message, and focus does not move.

### SEL-09 · Unavailable options shown in place

- **Rule:** Where users expect to find an option that cannot be chosen right now (a sold-out size, an inactive account, a fully booked slot), show it in the list, marked as unavailable with more than colour (a strike-through, a tag such as Sold out or Back-order), rather than dropping it. Say why when it helps, never on hover only, keep the marked option readable, and where possible offer a way forward (notify me, back-order).
- **Why:** The user learns at a glance that the option exists but cannot be chosen, instead of searching for it, and the available options stand out.
- **Research:** Supported - [NN/g: Dropdowns: Design Guidelines](https://www.nngroup.com/articles/drop-down-menus/); [Baymard: Always Use Buttons for Size Selection](https://baymard.com/blog/use-buttons-for-size-selection). NN/g says to keep unavailable items visible but disabled rather than removing them, optionally with a short message explaining why and how to enable them. Baymard found that sizes hidden in a dropdown meant users discovered an out-of-stock size only after investing time. Disabled options should be announced as unavailable (aria-disabled). WCAG 1.4.3 and 1.4.11 exempt inactive components from contrast, but an unavailable option nobody can read defeats the purpose of showing it.
- **Exceptions:** Records that are irrelevant rather than temporarily unavailable (another customer's accounts, deleted items) stay out of the list.
- **How to apply:** Make sure the dropdown, picker and option components support disabled items with an accessible state and an optional reason, so screens do not build filtered copies of a list. Decide per list whether inactive records are hidden or shown disabled, and apply it consistently.
- **How to check:** Unavailable options appear in place, are announced as unavailable, cannot be selected, and their reason is reachable by keyboard and touch.

### SEL-10 · Consent and acknowledgements are never pre-ticked

- **Rule:** A checkbox that records consent or agreement (terms, a marketing opt-in, permission to process data) or an acknowledgement (confirming an irreversible step) starts unticked, so submitting reflects a decision the user actually made. Keep separate consents in separate checkboxes.
- **Why:** A pre-enabled agreement records a choice the user never made.
- **Research:** Supported - [NN/g: Checkboxes vs. Radio Buttons](https://www.nngroup.com/articles/checkboxes-vs-radio-buttons/); [GOV.UK Design System: Checkboxes](https://design-system.service.gov.uk/components/checkboxes/); [GDPR Recital 32](https://gdpr-info.eu/recitals/no-32/). NN/g leaves opt-in boxes unchecked, and GOV.UK says not to preselect checkboxes. GDPR Recital 32 states that "pre-ticked boxes" do not constitute consent, which needs a clear affirmative act; for consent to process personal data in the EU this is a legal requirement, while for an internal acknowledgement it is an analogy. NN/g (Pernice, 2014) names a confirmation checkbox as a safety net for an important choice. The CJEU Planet49 ruling (C-673/17) is reported from general knowledge only; verify it before citing.
- **Exceptions:** Ordinary option flags with a usual default (email me a receipt) are defaults under SEL-01, not consent.
- **How to apply:** For an irreversible step, a confirmation dialog with outcome-labelled buttons is often a better fit than a form checkbox (see ACT-04). If a required acknowledgement checkbox is used, make sure the form can show an error on that checkbox; some form components cannot mark a checkbox invalid, which makes submit fail with no visible reason.
- **How to check:** Consent and acknowledgement boxes are unticked on load. Submitting without ticking a required one shows an error on that box.

## Tensions between approaches

- **Preselect or not (SEL-01).** Some designs preselect the usual option; some only make one option stand out visually, which is not a preselection; others remove the preselection because testers went with it without looking. Research splits the same way: NN/g recommends pre-populating the most common value and preselecting a radio in most cases, GOV.UK says never preselect radios or checkboxes. What every source agrees on, and what SEL-01 keeps as its firm part, is that a default must be the usual value, never an arbitrary one, and must be visible where the user commits.
- **Where the threshold sits (SEL-03).** Common practice shows up to four options and moves five or more into a dropdown; four date chips and four time chips work well; others suggest about five to seven short options. NN/g's published line is five or fewer. So: four or fewer is safe, five or six depends on label length and layout, and long, data-driven or extensible lists are pickers.
- **Boxed option cards or flat rows (SEL-06, SEL-07).** Options appear both as bordered cards and as flat rows. Cards appear to earn their chrome when each option carries a one-line explanation (an inference); for a short label with a price, either works.
- **Default versus acknowledgement (SEL-01, SEL-10).** A usual-value default is allowed under the visibility condition, but consent or an acknowledgement must never start ticked. The line is whether the value is a choice among options or a statement the user makes.
- **Dependent menus at all (SEL-08).** Dependent options are often updated in place; NN/g (Li, 2017) advises avoiding menus whose options change with a choice elsewhere on the page. Where dependent fields cannot be avoided, the research becomes conditions (obvious dependency, reset with notice, announced refresh, no focus move) rather than a ban.

## Open questions a team should decide

- Which consequential fields may carry a default at all, and which must start empty? Are defaults always repeated on the review step? (SEL-01)
- What option count marks the line between visible options and a picker: four (common practice) or five for short labels (NN/g)? (SEL-03)
- Does the design system offer a segmented control and selectable chips, and can filter forms use radio-style options? (SEL-03)
- Do bulk-selection lists show a count against the total, and do lists that load lazily offer a select-all-matching step? Is the count repeated in the bulk confirmation? (SEL-02)
- Do radio groups and option cards support a per-option description or figure line? (SEL-07)
- What is the selected-state treatment, and has it been measured at 3:1 in every theme and in dark mode? (SEL-06)
- Do pickers support disabled (inactive, sold-out) items, and which lists show them rather than hide them? (SEL-09)
- Is a switch component wanted at all, and for which instant-effect settings? (SEL-05)
