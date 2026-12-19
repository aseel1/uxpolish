# Layout, spacing & visual hierarchy

Part of the ux-guidelines skill · rule prefix `LAY` · each rule's Research line says how well published research backs it.

This chapter covers how spacing, alignment, type size, weight and containers tell a reader what belongs together and what matters most, and how to calm a dense screen without losing what users rely on.

## Summary

| ID | Rule | Research |
| --- | --- | --- |
| LAY-01 | Keep gaps inside a group clearly smaller than gaps between groups | supported |
| LAY-02 | Attach captions and badges to their owner; align amounts meant for comparison | partial |
| LAY-03 | No bordered box inside a card unless the inner frame means something | supported |
| LAY-04 | Keep the primary content and primary action in the first screenful | partial |
| LAY-05 | Use one gap value between sibling sections of a component | partial |
| LAY-06 | Fix muddled grouping with spacing first; keep the actions users rely on | partial |
| LAY-07 | Among like rows, mark the key figure by weight; mute secondary details | partial |
| LAY-08 | About three text sizes per component; one on compact cards | supported |
| LAY-09 | Start-align multi-line and card text; do not centre it | partial |
| LAY-10 | One edge cue per container; separate repeated cards by spacing | partial |
| LAY-11 | Dividers only between sibling rows, inset past leading icons | partial |
| LAY-12 | Remove an element's space with it; reserve space for content still loading | partial |
| LAY-13 | Give dialogs even, generous padding and a clear text-to-button gap | partial |
| LAY-14 | Give the strongest container to the single most important block | supported |
| LAY-15 | Drop decorative icons and duplicate indicators, never the non-colour cue | contested |
| LAY-16 | In a tile grid, design a distinct picture to do the recognising | not checked |
| LAY-17 | Make important notices look like part of the working screen | not checked |

## Rules

### LAY-01 · Proximity: tight inside a group, wider between groups

- **Rule:** Make the space between a label and its own value (or between the lines of one group) clearly smaller than the space to the next pair or group, for example about 4px inside against 16-24px between. When each group already has its own container edge (fill, border or shadow), keep the gap between the containers modest, around 12-16px.
- **Why:** People read closeness as belonging. A label that sits nearer the previous value than its own is read as part of the previous value, and uneven or near-zero gaps make unrelated lines merge into one block. A container edge already separates, so a large gap between bordered cards only stretches the list.
- **Research:** Supported - [NN/g: Proximity Principle in Visual Design](https://www.nngroup.com/articles/gestalt-proximity/); [NN/g: Cards: UI-Component Definition](https://www.nngroup.com/articles/cards-component/). NN/g says closeness reads as belonging and can outweigh colour and shape, and that a top label should sit closer to its field than to the next pair. A card edge reduces the whitespace needed between groups. NN/g also warns that responsive reflow can break groupings, so check proximity at every breakpoint.
- **Exceptions:** Between items that each have their own surface, the "between" gap shrinks (about 12) rather than grows. A label that floats inside an outlined input is already attached to its control.
- **How to apply:** Define a spacing scale in the design tokens (for example 4 / 8 / 12 / 16 / 24 / 32) and use a small step inside a group and a step or two larger between groups. Put form-field spacing in the shared form layout rather than in each screen. Recheck the grouping at every breakpoint after reflow. If the root font size is not 16px, rem-based spacing utilities produce different pixel values from the ones their documentation lists; check the computed values.
- **How to check:** Inspect the computed gaps: inside each caption/value pair the gap is smaller than the gap to the next pair, never equal or inverted, at every breakpoint.

### LAY-02 · Attach secondary lines, captions and badges to their owner

- **Rule:** Put a subtitle, date, status line, caption or badge directly against the element it describes, not halfway to the next block or in a far corner. When a value is secondary to its item (a menu, a persuasive list), keep it right after its text, because a far-edge column invites comparison. When amounts are meant to be compared or verified (totals, fees, breakdowns, statements), do the opposite: line them up in one column, labels at the start edge and values at the end edge (NUM-03, NUM-04). Do not draw leader dots between a label and its value unless the goal is to pull the eye to the value.
- **Why:** A line that floats away from its owner is read as the start of whatever it sits closest to. A value placed across the row becomes a column of values, which helps comparison and hurts a list meant to keep attention on the item.
- **Research:** Partial - [NN/g: Proximity Principle in Visual Design](https://www.nngroup.com/articles/gestalt-proximity/); [UXmatters: Label Placement in Forms](https://www.uxmatters.com/mt/archives/2006/07/label-placement-in-forms.php); [GOV.UK Design System: Summary list](https://design-system.service.gov.uk/components/summary-list/). The leader-dot claim has no authoritative source either way. GOV.UK's summary list shows that a two-column key/value layout with row borders is an established, accessible pattern, and the borders help people who zoom or use magnifiers; a deliberate end column is not an error.
- **Exceptions:** A badge that describes the whole record, not one field, can sit at the end of the record's title row (inference).
- **How to apply:** Keep each caption tight to its value and each status chip beside the field it qualifies (an amount, a due date); keep document number and date lines close to the title they belong to. Mark up hand-built key/value lists as `<dl>` / `<dt>` / `<dd>` (WCAG 1.3.1). Captions vary in length across languages: let a pair wrap, or ellipsize the value rather than the caption, and never size a column to one language. In right-to-left locales, wrap values whose direction may differ from the page (codes, Latin names, composite numbers) in `<bdi>` or `dir="auto"` (WRD-10); numeric table columns follow NUM-03.
- **How to check:** In the markup, a secondary line or badge shares its owner's group container; no leader-dot or dashed-connector styling sits between a label and a value; any `text-overflow: ellipsis` is on the value, not the caption.

### LAY-03 · No box inside a box

- **Rule:** Inside a card, panel section or step, do not wrap a field group, an info row or an inner block in another bordered or shadowed frame unless that inner frame carries its own meaning. Use spacing or a sub-heading instead, and avoid stacking three edges (an outer frame, a card border and an inner box) around one piece of content.
- **Why:** A box inside a box adds another edge and no information. Each extra line and frame competes with the content, and gaps already separate sections.
- **Research:** Supported - [NN/g: The Principle of Common Region](https://www.nngroup.com/articles/common-region/); [NN/g: Visual Hierarchy in UX: Definition](https://www.nngroup.com/articles/visual-hierarchy-ux-definition/). NN/g says to use borders and backgrounds selectively, because whitespace often suffices and unnecessary boxes add clutter. Before adding a frame it asks: is the grouping needed, could whitespace alone do it, and did testing show confusion without it? Nesting is not wrong in itself; nesting without meaning is. A meaningful inner frame that is the only cue for a component must meet WCAG 1.4.11 (3:1 non-text contrast).
- **Exceptions:** An inner frame that means something stays: two amounts shown side by side for comparison, an embedded table's own box, a highlighted hint. Dense data tables keep their row lines.
- **How to apply:** Decide in the design system which containers exist (page, card, section) and do not let screens add ad-hoc frames. When the shared containers themselves nest into three edges on a screen, fix them at the shared level.
- **How to check:** Inside a card, section or step, no descendant has its own `border` or `box-shadow` unless it is a sanctioned meaningful frame.

### LAY-04 · The first screenful shows what the user came for

- **Rule:** Keep the first screenful calm and ordered, and do not let reference data, explanations or long read-only field lists push the primary content and the primary action out of view. Lead with the few key facts, keep the full detail one clearly labelled, counted step away (such as a "Full specifications (40)" row), and keep the main action visible, pinned if the page scrolls.
- **Why:** Detail placed first displaces what the user came to do.
- **Research:** Partial - [NN/g: Scrolling and Attention](https://www.nngroup.com/articles/scrolling-and-attention/); [Lindgaard et al. 2006, Behaviour & Information Technology 25(2)](https://doi.org/10.1080/01449290500330448); [NN/g: Progressive Disclosure](https://www.nngroup.com/articles/progressive-disclosure/). NN/g's 2018 eye-tracking found 57% of viewing time above the fold and 74% within two screenfuls, which supports putting the primary content and action first. The 50ms figure comes from Lindgaard et al. (2006), who measured ratings of visual appeal, not comprehension or task success; it is not Airbnb data. 43% of attention still goes below the fold, and people scroll when the page signals more, so the first screenful does not mean cramming everything above the fold. Progressive disclosure supports keeping the full table one clearly labelled step away.
- **Exceptions:** Expert, repeat users want the full detail: keep it one click away and visibly counted, and on desktop it may default to open. A collapsed section must not hide something the user has to fill in to finish (VAL-05).
- **How to apply:** On a list screen, put nothing between the toolbar and the list except what the task needs, and size the list so its end or pager is reachable without nested scrolling. On a detail screen, lead with the record's header and main actions and move reference data into tabs or collapsible sections without required fields. On a product page, lead with the hero image, the key specs and a pinned buy button.
- **How to check:** Open the screen at common viewport sizes (a small laptop and a phone): the primary content and the primary action are visible without scrolling, and the full detail is reachable in one labelled step.

### LAY-05 · One gap value between sibling sections

- **Rule:** Inside one component, separate sibling sections by one spacing value rather than a mix of gaps. Treat this, like uniform margins, as a default: break it only on purpose, when the uniform value would hide something users need, such as a horizontally scrolling row that bleeds past the trailing margin to show there is more.
- **Why:** Uneven gaps create groupings nobody intended and a jittery rhythm; equal gaps read calm. Consistency that conceals a function is worse than a deliberate exception.
- **Research:** Partial - [GOV.UK Design System: Spacing](https://design-system.service.gov.uk/styles/spacing/); [NN/g: Proximity Principle in Visual Design](https://www.nngroup.com/articles/gestalt-proximity/). Spacing signals relationship, so unintended unequal gaps imply unintended groupings. GOV.UK runs one numbered, responsive spacing scale and keeps overrides for occasional adjustments. No primary source states "one gap between siblings" as a rule; it follows from proximity (siblings of equal rank get equal space) and is bounded by LAY-01. A named scale is what makes it checkable.
- **Exceptions:** A gap that deliberately differs to signal structure (LAY-01: tighter inside a group) or to reveal a function (a clipped scrolling row). In right-to-left locales a horizontal row starts at the right, so the clipped, peeking item sits at the left edge.
- **How to apply:** Set the gap once on the parent (a flex or grid `gap` from the spacing scale) rather than margins on each child. Shared containers should expose their spacing as named parameters or custom properties, so a screen that needs a deliberate exception sets the parameter instead of overriding the container's internals.
- **How to check:** Sibling sections of one component use one gap value; any exception is deliberate, set through the container's parameter, and explained.

### LAY-06 · Calm a crowded screen by spacing and hierarchy, not by lines or deletions

- **Rule:** When a section reads muddled, fix the grouping with spacing first; do not try to fix a wrong gap with a bigger font or a divider line. Simplify a crowded screen through colour, spacing, type and wording while keeping the actions people rely on; move secondary actions to a clearly labelled second level (an overflow menu) instead of deleting them.
- **Why:** A bigger font or a rule does not change which block a misplaced line belongs to; moving it does.
- **Research:** Partial - [NN/g: Proximity Principle in Visual Design](https://www.nngroup.com/articles/gestalt-proximity/); [NN/g: Progressive Disclosure](https://www.nngroup.com/articles/progressive-disclosure/); [NN/g: The Principle of Common Region](https://www.nngroup.com/articles/common-region/). Proximity outweighs colour and shape cues, so moving an element fixes a grouping where restyling it does not, and NN/g says to try whitespace before a border. Progressive disclosure supports deferring secondary features to a clearly labelled second level rather than deleting them, with at most two levels. Research does not say removal is always wrong; it says the split between primary and secondary must be made carefully and the path to secondary options must be obvious. The "every link survives" claim cannot be verified.
- **Exceptions:** Actions that usage data or the team has deliberately retired. Status colour can be functional (CLR-04).
- **How to apply:** Work in this order: gaps (LAY-01, LAY-02), then weights (LAY-07), and only then dividers or frames. Before a visual cleanup, list every action on the screen; after it, confirm each is still reachable. An overflow menu keeps a recognisable icon and is one level deep. Validate a redesign of a conversion-critical screen with a test before shipping it.
- **How to check:** The action inventory before and after the redesign matches, apart from deliberate removals; the visual result is judgement.

### LAY-07 · Emphasis by weight among like rows; secondary details muted

- **Rule:** In a list of rows of the same kind (fee rows, a breakdown), mark the total or key figure with weight alone; do not also make it larger and coloured. Keep secondary details (captions, current values, chevrons, meta lines) quieter than the label or value people scan for, with a muted tone or lighter weight that still passes contrast.
- **Why:** When secondary text is quieter, the eye lands on what it is looking for.
- **Research:** Partial - [NN/g: Visual Hierarchy in UX: Definition](https://www.nngroup.com/articles/visual-hierarchy-ux-definition/); [W3C: Understanding SC 1.4.3 Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html). NN/g lists weight as a hierarchy tool, says emphasis loses value when overused, and suggests at most three contrast variations. It does not forbid combining cues: it treats size, colour and weight as combinable and makes the most important element the biggest. "Weight only" is a reasonable style choice for a figure among uniform rows, not a research finding. Muted text still needs 4.5:1 contrast (3:1 for large text), and where colour signals a status it cannot be the only cue (WCAG 1.4.1).
- **Exceptions:** A standalone hero figure or KPI may be the largest element on the screen (NUM-05, TOT-05). Colour that carries a status (owed against credit, a deduction) is decided by the colour rules, not by emphasis. Muted text must still pass contrast (CLR-01).
- **How to apply:** Set the key figure at 600-700 weight on regular-weight rows, with no colour unless the colour carries a status. Check that the weight you request is actually loaded by the font: a missing weight silently falls back to the nearest one. Put captions and meta lines in a muted token that passes 4.5:1, use it for captions only, never for values or data, and fix the token itself if it fails (CLR-01).
- **How to check:** In styles, a key figure among like rows adds no colour (unless status-driven) and no size step over its rows; every requested font weight exists in the loaded font files; the muted token is not used on values.

### LAY-08 · A small type scale

- **Rule:** Limit a component to about three text sizes: one for the key figure or block title, one for primary lines, one for secondary details. A block title (such as an empty state's) is clearly larger and bolder than its body text. On a compact card or list row, use one size and build the hierarchy from two weights and a grey tone. Do not shrink body text below a comfortable reading size (around 14-16px on desktop) to fit more in.
- **Why:** Many slightly different sizes blur the hierarchy; fewer sizes read as clear levels and look calmer.
- **Research:** Supported - [NN/g: Visual Hierarchy in UX: Definition](https://www.nngroup.com/articles/visual-hierarchy-ux-definition/); [W3C: Understanding SC 1.4.4 Resize Text](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html). NN/g recommends no more than three sizes and suggests 14-16px body text, 18-22px subheads and up to 32px headers. One size on a compact card is a tighter style choice with no direct research basis, but no conflict. Dense cards must also survive 200% text resize (1.4.4) and changed text spacing (1.4.12).
- **Exceptions:** The pixel values are for phone screens; on desktop the point is the number of sizes and a body-text floor. Responsive size steps restate the same scale per breakpoint and do not count as extra sizes.
- **How to apply:** Define a type scale in the design tokens with clearly different steps; sizes a fraction of a pixel or a tenth of a rem apart are noise, not levels. Components pick from the scale. On a compact card, use one size with bold for the key value and muted regular for the rest. Test dense components at 200% zoom and with increased letter, word and line spacing.
- **How to check:** Within each breakpoint, a component uses three or fewer distinct font sizes, none near-duplicates; desktop body text is at least 14px; at 200% zoom nothing clips or overlaps.

### LAY-09 · Start-align text; do not centre it

- **Rule:** Align multi-line text and card text to one shared start edge, the same edge as the rest of the screen, instead of centring it. In right-to-left locales (Hebrew, Arabic) the start edge is the right; use logical alignment (`start` / `end`), never `left` / `right`.
- **Why:** Centred lines each begin at a different place, which slows reading; one shared edge is faster to scan.
- **Research:** Partial - [W3C: G169 Aligning text on only one side](https://www.w3.org/WAI/WCAG22/Techniques/general/G169); [NN/g: Horizontal Attention Leans Left](https://www.nngroup.com/articles/horizontal-attention-leans-left/); [W3C Internationalization: Structural markup and right-to-left text in HTML](https://www.w3.org/International/questions/qa-html-dir). WCAG treats one-sided alignment as the readable default, but its criterion (SC 1.4.8, Level AAA) addresses justified text, not centred text. The claim about centring rests on typographic consensus and on NN/g's finding that 80% of fixations fall on the start (left) half of left-to-right pages; NN/g did not measure RTL, so "the start edge is the right" is an inference. W3C i18n backs the method: set direction with `dir` in the markup, use `start` / `end` logical values, and use `dir="auto"` or `<bdi>` for mixed-direction values.
- **Exceptions:** Numbers are not running text: values in a label/value or totals list sit at the end edge (NUM-04), and numeric table columns follow NUM-03. A single short title under a centred illustration, as on a tile, can stay centred (inference).
- **How to apply:** Use `text-align: start` and logical properties throughout. Dialog and toast libraries often centre body text by default; start-align multi-line message bodies once, in the theme. Isolate mixed-direction values (WRD-10).
- **How to check:** No multi-line text block is centred; alignment never uses physical `left` / `right`; switching the document to `dir="rtl"` moves every text edge correctly; multi-line dialog bodies are start-aligned.

### LAY-10 · One edge cue per container; spacing between repeated cards

- **Rule:** Group content with whitespace before adding borders or shadows. When a container is needed, give it one edge cue - a surface contrast (such as a white card on a tinted canvas), a shadow or an outline - not several, and separate repeated cards with consistent spacing rather than a border plus a drop shadow. On static, non-clickable cards prefer a border or surface contrast to a shadow, because a shadow suggests the card can be clicked.
- **Why:** Every border and shadow competes with content. Both drop outlines and dividers.
- **Research:** Partial - [NN/g: The Principle of Common Region](https://www.nngroup.com/articles/common-region/); [NN/g: Cards: UI-Component Definition](https://www.nngroup.com/articles/cards-component/); [Material Design 3: Cards](https://m3.material.io/components/cards/overview). NN/g says to use whitespace first, because decorative borders and fills add clutter. Material 3's card variants (elevated, filled, outlined) each rely mainly on one cue (from knowledge; the page was not fetched). But NN/g's canonical card is a border plus a background, so "one cue" is a style preference, not a usability finding. NN/g also says a drop shadow signals that a card is clickable, a stronger reason to drop shadows from static cards than visual noise, and that cards are worse than lists for scanning and comparing. A border that is a component's only visible edge needs 3:1 contrast (WCAG 1.4.11).
- **Exceptions:** Dense data tables keep their row lines (inference). A design system may deliberately put every form section in a card; the rule then governs what goes inside and around those cards.
- **How to apply:** Choose the canvas once in the theme (a tinted canvas with flat white cards, or a white canvas where whitespace separates). Define card variants that each use one edge cue; a clickable card may use a shadow plus a hover lift. When users need to compare many items, prefer a list or table to cards. On a long scrolling marketing page, alternating background bands can mark major sections; keep text contrast passing in each band and avoid a full-width band that reads as the end of the page (the false-floor effect, LAY-14).
- **How to check:** No container sets both a border and a box shadow; static cards do not use a shadow as their edge; gaps between repeated cards are consistent.

### LAY-11 · Dividers only between sibling rows

- **Rule:** Use dividers only between sibling rows of a list, not directly under a section title (and preferably not after the last row). When rows have leading icons, inset the divider so it starts at the text, leaving the icon column unbroken. For a short list of options, prefer flat rows (divided or spaced) to a bordered box around each option. Keep related rows together, in one container or one headed group.
- **Why:** A heading already marks where a group starts; a divider's job is to separate rows from each other. A frame per option adds weight without information, and an unbroken icon column reads as one clean column.
- **Research:** Partial - [Material Components: Divider](https://github.com/material-components/material-components-android/blob/master/docs/components/Divider.md); [GOV.UK Design System: Summary list](https://design-system.service.gov.uk/components/summary-list/); [W3C Internationalization: Structural markup and right-to-left text in HTML](https://www.w3.org/International/questions/qa-html-dir). Inset dividers are an established platform convention. Material can suppress the last divider but draws it by default, so omitting the last divider is a supported choice, not a mandate. No source addresses dividers directly under a heading; avoiding them follows from preferring whitespace. Counter-condition: GOV.UK keeps row borders on key/value and action rows and warns against removing them, because they help people who zoom or use magnifiers track a row. Logical inline-start insets mirror automatically in RTL.
- **Exceptions:** Data-table row lines stay; they help track across a dense row. Table header and footer rules are table structure, not section dividers. Key/value and action rows may keep their row separators for magnifier users.
- **How to apply:** Inset row dividers with a logical property (`margin-inline-start` or `padding-inline-start`), so in right-to-left locales the inset sits on the right automatically. Put a see-all link inside the group it belongs to. Put rows in a container only when that block is the one that deserves a container (LAY-14); otherwise let the heading and spacing group them. Build the divider behaviour into the shared list-row component.
- **How to check:** No border sits directly under a heading; row-divider insets use logical properties and render on the correct side in an RTL locale.

### LAY-12 · Remove the space with the element

- **Rule:** When you remove an element, or it does not apply (a banner, a toolbar, an action slot, an indicator), remove the space it took up too. For content that will arrive after a request, reserve its space instead, so the layout does not jump.
- **Why:** A leftover gap is noise of its own and keeps the layout from tightening; a late insertion moves the page under the user.
- **Research:** Partial - [MDN: visibility](https://developer.mozilla.org/en-US/docs/Web/CSS/visibility); [web.dev: Cumulative Layout Shift](https://web.dev/articles/cls). `visibility: hidden` keeps the element's layout space and `display: none` removes it. `opacity: 0` content is still read by screen readers and can still take focus, so hiding a block that way is an accessibility bug as well as a spacing one. From web.dev: content that appears or disappears asynchronously, not as the direct result of a click or keypress, moves the page under the user; reserve space for it and show a loading indicator. Shifts within 500ms of a discrete input are exempt.
- **Exceptions:** An absolutely positioned element that takes no flow space can be hidden with `visibility`. Space for content still loading is reserved, not collapsed.
- **How to apply:** Remove conditional blocks from the DOM through conditional rendering rather than hiding them with `visibility` or `opacity`. Guard the margin or gap of a slot that may be empty; note that some frameworks leave comment or whitespace nodes in an empty slot, so `:empty` may not match, while `:not(:has(*))` or rendering the wrapper conditionally does. Let an empty toolbar collapse to zero height. Where a block's content depends on a request (a banner that appears after an API answer), reserve a fixed-height placeholder.
- **How to check:** Toggle each optional element off: no gap remains. No in-flow block is hidden with `opacity: 0` or `visibility: hidden`. Measured layout shift on load is low.

### LAY-13 · Dialog padding

- **Rule:** Give dialog content even, generous inner padding on every side (about 24px is a good starting value) and a clear gap, about 24px, between the text and the button row.
- **Why:** Text that hugs the edge looks cramped and unfinished; uniform padding gives consistent breathing room (an aesthetic reason; no usability data).
- **Research:** Partial - [Material Design 3: Dialogs specs](https://m3.material.io/components/dialogs/specs). No source measures a usability effect of dialog padding. Practical conditions: a dialog must reflow at 320 CSS px (WCAG 1.4.10), survive changed text spacing (1.4.12) and manage focus (2.4.3, WAI-ARIA dialog pattern). A shared dialog shell is the place to get all of these right once.
- **Exceptions:** none stated.
- **How to apply:** Build one shared dialog shell (padding, title, body, footer, button order and alignment, focus management, reflow) and use it for every dialog instead of laying out each one per screen.
- **How to check:** Every dialog uses the shared shell; padding is even on all sides with a clear gap above the buttons; at 320px width there is no horizontal scroll; focus moves into the dialog on open, stays there, and returns to the trigger on close.

### LAY-14 · The strongest container goes to one block

- **Rule:** Reserve a filled or elevated container for the single most important block on a screen (a balance, an order total), and let secondary blocks sit lighter, directly on the page.
- **Why:** Emphasis only works when it is rare; if every block has a card, none stands out.
- **Research:** Supported - [NN/g: Visual Hierarchy in UX: Definition](https://www.nngroup.com/articles/visual-hierarchy-ux-definition/); [NN/g: The Principle of Common Region](https://www.nngroup.com/articles/common-region/). Emphasis must be rare (if everything is contrasted, nothing stands out), with at most two large elements.
- **Exceptions:** A design system that deliberately cards every form section is a consistent pattern, not emphasis; there, emphasise the key block by other means (weight, size, position) rather than another frame.
- **How to apply:** Identify the one block users come for and give it the strong container. Do not wrap the key total inside several frames where it competes with them (LAY-03). Provide a shared summary or total block so screens do not each invent one.
- **How to check:** A screen has at most one or two strongly contained blocks, and the key figure is not nested inside competing frames.

### LAY-15 · Drop decorative icons and duplicated indicators

- **Rule:** Remove an icon that only decorates a label it repeats, and an indicator that duplicates a signal another element already gives, such as label icons on a stats card, pagination dots under a visibly peeking carousel, or a count badge beside text that repeats the count. Do not remove a second cue when it is the non-colour channel for a status, or the visible text label beside an icon.
- **Why:** Two cues for the same message can add noise without adding information. Research narrows this considerably.
- **Research:** Contested - [NN/g: Icon Usability](https://www.nngroup.com/articles/icon-usability/); [W3C: Understanding SC 1.4.1 Use of Color](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html); [NN/g: Visual Hierarchy in UX: Definition](https://www.nngroup.com/articles/visual-hierarchy-ux-definition/). The narrow case holds: NN/g calls icons that are not understood eye candy. But the general principle contradicts strong evidence: NN/g recommends an icon plus a visible text label as complementary cues, and WCAG 1.4.1 (Level A) requires that colour not be the only means of conveying information, so redundant coding of status is a requirement. The rule is therefore limited to decorative icons and exact duplicates.
- **Exceptions:** Icons a design system applies systematically (field icons throughout a form layout, icons on summary chips) are a deliberate convention, not decoration. Status chips, colour-coded values and validation states keep their text or icon alongside colour (WCAG 1.4.1). Where the user's position in a set matters (a photo gallery), keep a position counter even if the dots go (NAV-15).
- **How to apply:** In stat, summary and caption labels, do not add an icon that only restates the caption, and render each count or state once. Give any icon kept purely as decoration `aria-hidden="true"`, so screen readers do not read the meaning twice.
- **How to check:** A count is rendered once; a status shown by colour also has text or an icon; decorative icons are hidden from assistive technology. Whether a given caption icon is decorative is judgement.

### LAY-16 · In a tile grid, a distinct picture does the recognising

- **Rule:** In a grid of browsable tiles (products, media, categories), treat each tile's image as the main recognition and decision cue and design it first. Give every tile a distinct picture, and do not let the title under it be the only thing that tells two tiles apart.
- **Why:** Scanning users look at pictures more than at labels. That labels must not carry the difference alone is an inference.
- **Research:** Not checked.
- **Exceptions:** The picture supports the title, it does not replace it: the text title stays for screen readers, search and translation. Personalising artwork per viewer is a separate question (see COM-02). For navigation tiles, see NAV-17.
- **How to apply:** Art-direct thumbnails for distinctness and consistency (subject, crop, background), avoid one generic fallback image across many siblings, and give informative images alternative text.
- **How to check:** Siblings in a grid do not share an image; every tile keeps a text title; informative images have alt text.

### LAY-17 · Important notices look like part of the working screen

- **Rule:** Present important information (why a step is blocked, a warning about the data, an action the user must take) as part of the working interface, next to the content it concerns, styled as a status message. Do not style it like a decorative promotional banner: no gradients, illustrations, full-bleed colour strips or ad-like placement.
- **Why:** Banner blindness: people learn to route their eyes around anything that looks like an ad.
- **Research:** Not checked.
- **Exceptions:** Which channel carries a message (dialog, toast, inline) is decided elsewhere; this rule covers only how an inline notice looks. See FBK-15.
- **How to apply:** Provide one shared inline-notice component with tones (info, warning, error, success) drawn from the status tokens, an icon plus text, placed beside the content it concerns. Screens do not hand-build coloured strips or illustrated banners.
- **How to check:** No screen defines its own banner background or gradient; notices sit next to the content they concern and use the shared component.

## Tensions between approaches

- **Value inline or at the opposite edge.** Keeping a value right after its text discourages comparison; putting values at the opposite edge in one aligned column supports it. The condition is the purpose of the list: persuade (keep the item first) or compare and verify amounts (align them) (LAY-02; NUM-03, NUM-04).
- **Grey canvas or white canvas.** A white canvas lets whitespace alone separate blocks; a light grey canvas lets borderless white cards stand out by surface contrast. Both drop outlines and dividers; they disagree on the canvas, which is a theme-level choice (LAY-10).
- **Rows in a container or on the page.** List rows can be gathered into one rounded card, or a secondary list can sit without a card. Put rows in a container only when that block deserves the strongest container (LAY-14); otherwise the heading and spacing group them (LAY-11).
- **Weight alone or the largest figure.** A total among fee rows can be marked with weight alone; a standalone figure or a block title can be the largest element. A figure among like rows takes weight; a standalone hero figure or block title takes the top size (LAY-07, LAY-08, TOT-05).
- **How many sizes.** About three sizes per component is a common ceiling; a compact card may use one. Compact cards and rows get one size; a summary block with a key figure or title may use up to three (LAY-08).
- **Bigger or smaller gaps between groups.** Widening the gap between groups (16-24) clarifies grouping, but items that have their own edge can sit closer (about 12). Whether the groups already have a container edge decides (LAY-01).
- **Dividers or spacing.** Spacing can replace lines, and flat rows with thin dividers can replace per-option boxes. Both remove boxes. Short single-line options can use dividers between sibling rows; grouped card rows use spacing (LAY-11).
- **Uniform gaps as law or default.** Setting every gap to one value is tidy, but uniformity should break when it hides a function. Uniform is the default; exceptions are deliberate (LAY-05).
- **One cue per message against redundant coding.** A second cue is often treated as noise; NN/g's icon research recommends icon plus label, and WCAG 1.4.1 requires a non-colour cue for status. LAY-15 is limited to decorative icons and exact duplicates.
- **First screenful against required fields and expert users.** Collapsing reference data keeps the main content in view, but experts want the full detail, and collapsing can hide required fields. Collapse only what the user does not have to fill in, and keep the full data one visible, counted click away (LAY-04, VAL-05).
- **Simplification against design-system conventions.** Fewer cards and one strong container can conflict with a system that cards every section; removing label icons can conflict with a system that puts an icon on every field. A deliberate, consistent convention wins on its own surfaces; the lessons apply elsewhere (LAY-10, LAY-14, LAY-15).

## Open questions a team should decide

- Does the product have a named spacing scale and type scale in its tokens, so guidance and reviews can cite values instead of literals?
- Is the canvas tinted (cards stand out by surface) or white (whitespace separates)?
- Which shared cards keep which single edge cue, and do static cards drop their shadows?
- What is the body-text floor on desktop: 14px or 16px?
- Should multi-line dialog and toast bodies be start-aligned globally, overriding a library's centred default?
- Will the product have one shared dialog shell, one inline-notice component and one summary or total block, so screens stop building their own?
- Should the main list on a list screen fit one viewport, so its end or pager is visible without scrolling?
- On mobile card lists: do values carry captions, and does the card use one font size with weight and tone for hierarchy?
