# Colour, contrast & status styling

Part of the ux-guidelines skill · rule prefix `CLR` · each rule's Research line says how well published research backs it.

This chapter covers what colour may mean in an interface: readable contrast, what the accent colour is kept for, how statuses, links, selection and money direction are coloured, text over images, and why colour never works alone.

## Summary

| ID | Rule | Research |
| --- | --- | --- |
| CLR-01 | All body-size text, muted and empty-state text included, reaches 4.5:1 | supported |
| CLR-02 | Pick a filled control's label colour by its measured contrast with the fill | supported |
| CLR-03 | Never let colour carry meaning alone; add an icon, word, shape or sign | supported |
| CLR-04 | Leave normal statuses quiet; colour only exceptions that need action | supported |
| CLR-05 | Check what red and green mean for your locale and domain | partial |
| CLR-06 | Give each colour one job; keep plain information neutral | supported |
| CLR-07 | Reserve the accent for primary action, current item and one key figure | supported |
| CLR-08 | Prefer pale-tint status badges with coloured text over solid fills | partial |
| CLR-09 | Style links one conventional, high-contrast way; nothing else looks like them | supported |
| CLR-10 | Measure contrast with a tool, in every theme and mode | supported |
| CLR-11 | Show selection with fill plus weight or a shape cue, never colour alone | contested |
| CLR-12 | Give text or icons over images a scrim or opaque backing | supported |

## Rules

### CLR-01 · Readable text contrast

- **Rule:** Give every body-size text at least 4.5:1 contrast against the background it actually sits on, including hover, selected and alternate-row backgrounds. Do not exempt "secondary" text: muted labels, helper lines, placeholders, captions, text shown on hover and empty-state messages are held to the same bar. Large text (at least 24px regular or about 18.5px bold) and meaningful non-text UI need 3:1.
- **Why:** Low-contrast grey disappears in glare and fails the accessibility requirement. Empty-state text is often the only content on the screen, and pale grey there reads as disabled or broken.
- **Research:** Supported - [W3C WAI: Understanding SC 1.4.3 Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html); [W3C WAI: Understanding SC 1.4.11 Non-text Contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html); [W3C WAI: Form Instructions](https://www.w3.org/WAI/tutorials/forms/instructions). SC 1.4.3 (AA) sets 4.5:1 for text and 3:1 for large text, explicitly covers placeholder text and text shown on hover or focus, and exempts text in inactive (disabled) controls; ratios are not rounded (4.499:1 fails). Browser-default placeholder colours usually fail, and placeholders should not carry instructions. #BDBDBD on white computes to 1.88:1.
- **Exceptions:** Text in disabled controls is exempt (SC 1.4.3), as is purely decorative text. Large text needs 3:1.
- **How to apply:** Fix this in the design tokens, not per screen: define the muted, secondary, placeholder and label text colours so that each passes 4.5:1 on every surface it is used on, in every theme and mode. A common trap is using a mid-tone brand colour (many blues and teals) as label or muted text; on white these often land around 2.8-3.3:1. Put information the user must read in the main text colour and keep the muted colour for captions. When a token changes, state its measured ratio with two decimals, unrounded. Check hover text against the hover background, not the resting one.
- **How to check:** Run a contrast checker on each text token against each background it appears on (page, card, panel, hover row, selected row, alternate row) in every theme and mode, and run an automated audit (axe, Lighthouse) on key screens. Look specifically at placeholders, captions and empty-state messages.

### CLR-02 · Label colour follows the fill

- **Rule:** Choose the text colour on a filled button, chip or badge by its measured contrast with that fill: on a light or pastel fill use dark text, not white. A label on any fill is text and needs 4.5:1 unless it is genuinely large. Pair every fill colour with its own "on" colour in the tokens.
- **Why:** White on a light colour is hard to read; the fill decides the label colour, not habit.
- **Research:** Supported - [W3C WAI: Understanding SC 1.4.3 Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html); [Android Developers: Color roles and tokens (Material 3)](https://developer.android.com/design/ui/wear/guides/styles/color/roles-tokens); [Bounteous: Orange You Accessible? (2019)](https://www.bounteous.com/insights/2019/03/22/orange-you-accessible-mini-case-study-color-ratio/). Text on a filled control is still text (4.5:1); a 16px bold label is not large text (bold counts as large only from about 18.5px). Material pairs every fill with an "on" role, but its default pairs guarantee only 3:1, so the rendered pair must be measured. Caveat: on saturated mid-tone fills the WCAG 2 formula often favours black while readers prefer white (Bounteous: black 6.44:1 vs white 3.26:1 on orange, yet 61% preferred white; APCA and WebKit's contrast-color() write-up show the same split). Darkening the fill until white reaches 4.5:1 is safer than switching a brand button to black labels.
- **Exceptions:** Large text needs 3:1. Disabled controls are exempt.
- **How to apply:** In the token set, give each fill (primary, secondary, each status background) a paired label colour and record the measured ratio. If the brand primary fails with white labels, darken the button fill (or define an accessible button variant of the brand colour) rather than switching to black text. Screens never hand-colour a button or chip label to compensate.
- **How to check:** For each filled variant (primary, secondary, danger, chips, badges) in every theme and mode, label against fill is at least 4.5:1 (3:1 only if truly large). In code, no screen sets a text colour directly on a button, chip or badge.

### CLR-03 · Colour never works alone

- **Rule:** When colour tells the user something (state, direction of money, error, success, selection), give the same message a second carrier: an icon, a word, a change of shape, or the number's own sign. A summary verdict reads fastest when icon, short text and position agree.
- **Why:** A number alone must be read and interpreted, while an icon plus a word is taken in at once (a reasoned opinion, not a research finding).
- **Research:** Supported - [W3C WAI: Understanding SC 1.4.1 Use of Color](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html); [Apple HIG: Color (Inclusive color)](https://developer.apple.com/design/human-interface-guidelines/color); [Adobe Spectrum: Bi-directionality](https://spectrum.adobe.com/page/bi-directionality). SC 1.4.1 (Level A): colour must not be the only visual means; text, icons, shape, pattern or a 3:1 lightness difference are accepted second carriers. Apple's HIG and GOV.UK say the same. No research was found for "icon plus word is taken in at once"; keep it as opinion. RTL: direction-bearing icons and the end labels of a scale mirror; design systems disagree on check marks (Spectrum: do not mirror; Wikimedia Codex: mirror).
- **Exceptions:** none stated. In right-to-left locales the end labels and fill direction of a scale mirror; a plain check mark need not.
- **How to apply:** Status chips carry colour plus the status word (and optionally an icon); errors carry colour plus an icon plus a message. For money, let the number formatter render the sign (a minus, or accounting parentheses where the locale uses them) by passing a negative value, instead of prepending a literal minus, which also risks a double minus. Two states with the same sign (owed vs settled, cancelled vs active) need an icon or a word. Status words come from the data's own localised label. In RTL text, isolate signed or mixed-direction values the formatter does not already isolate (see WRD-10, NUM-08).
- **How to check:** View the screen in greyscale or through a colour-blindness simulator: every state is still distinguishable. In code, each binding that switches a status or money colour sits beside an icon or text, or colours a value whose sign alone already separates the states.

### CLR-04 · Status styling only for exceptions

- **Rule:** In a list, leave the normal, expected status quiet (plain text, or nothing) and style only the exceptions. A low-stakes exception can be short plain words in the normal text colour; an exception that needs the user's action (a failed payment, an overdue or returned item) earns a small colour cue such as a tinted badge or a dot, together with its word.
- **Why:** A badge on every row, the default included, adds colour noise and hides the rows that matter.
- **Research:** Supported - [GOV.UK Design System: Task list](https://design-system.service.gov.uk/components/task-list/); [GOV.UK Design System: Tag](https://design-system.service.gov.uk/components/tag/); [NN/g: Indicators, Validations, and Notifications](https://www.nngroup.com/articles/indicators-validations-notifications/). GOV.UK shows Completed as plain text and tags only incomplete tasks, to draw attention to what needs action; it advises few tags and consistent tag colours, and notes that tags are not interactive (it restyled them after users tried to click them). NN/g: add an indicator only if users would otherwise miss the information. The Uber case could not be verified: no record shows Uber made this change, and Uber's help pages confirm only that a cancelled trip with no fee shows a fare of 0.
- **Exceptions:** Removing colour from every exception, FAILED included, goes too far: exceptions can disappear in a long list, so the action-needed condition keeps a cue where the user must act. A single-record view (a detail header) is not a list; its state is the content there. Where users' existing tools coloured the normal value and they rely on it, weigh that before removing it.
- **How to apply:** For each status field, decide which values are normal, which are low-stakes exceptions and which need action. Define status tones in the tokens (danger, warning, success, info, neutral), each with light and dark values, so no screen invents a warning colour. Keep tags visually distinct from buttons. Check translated badge text for overflow where badges do not wrap.
- **How to check:** In a screenshot of a typical list, only action-needed rows carry colour, every coloured status also has its word, and normal rows carry no badge.

### CLR-05 · One meaning for red and green

- **Rule:** Before using red and green for up and down or good and bad, check what those colours mean for your users' locale and domain. Document one meaning for the product (per market, if it serves several), apply it wherever colour already marks money or trends, and always keep the sign or a caption beside the colour.
- **Why:** The same hue can carry the opposite meaning in another market: in mainland China and Taiwan, for example, a price rise is shown in red.
- **Research:** Partial - [Apple HIG: Color (Inclusive color)](https://developer.apple.com/design/human-interface-guidelines/color); [Jiang, Lu, Yue & Au: Up or Down? How Culture and Color Affect Judgments (J. Behavioral Decision Making 27(3), 2014)](https://www.econbiz.de/Record/up-or-down-how-culture-and-color-affect-judgments/10010386487); [W3C i18n list: stock colours by country (2005)](https://lists.w3.org/Archives/Public/www-international/2005JulSep/0189.html). The general claim holds: Apple's Stocks app draws a rise green in English and red in Chinese, and Jiang et al. found colour shifts market predictions differently in mainland China and Hong Kong. The Tokyo example is shaky: red-up is documented for mainland China and Taiwan, but Japan varies by platform (Yahoo Japan showed black-up / red-down in 2005), and red also means a deficit there. Western bookkeeping uses red for a loss (from red ledger ink).
- **Exceptions:** none stated.
- **How to apply:** Write down what red and green mean for money and trends in each market served (for example, Western accounting: red for owed, deficit or subtraction, green for credit or gain; some East Asian markets reverse this for price movement), and make the colours locale-aware tokens if needed. Colour only amounts that need attention (a balance status, a deduction, a trend), never every amount in a row (NUM-08). Choose the colour by meaning, not by the bare sign: a negative number is not always bad. Keep the sign or caption for print and for colour-blind users.
- **How to check:** Every red or green amount also shows its sign or a caption; the same meaning holds on every screen; a greyscale or printed view still reads correctly.

### CLR-06 · Each colour has one job

- **Rule:** Give each colour a single job (accent for the primary action, link colour for navigation, status colours for real status) and take colour off plain information: names, amounts, secondary icons and repeated card details stay in neutral text colours. Do not give each icon in a menu or card its own decorative hue, and never let one action take different colours on different screens.
- **Why:** When several hues compete, none of them signals importance; decorative colour on repeated cards competes with the action and with the content itself.
- **Research:** Supported - [Apple HIG: Color (Best practices)](https://developer.apple.com/design/human-interface-guidelines/color); [NN/g: Guidelines for Visualizing Links](https://www.nngroup.com/articles/guidelines-for-visualizing-links/); [GOV.UK Design System: Tag](https://design-system.service.gov.uk/components/tag/). Apple: avoid using the same colour to mean different things, use colour consistently for status and interactivity, and use it sparingly. NN/g: never show non-link text in the link colour. GOV.UK: keep a tag's colour consistent. So an edit action in blue on one screen and green on another is a real defect. Both Apple and GOV.UK treat status as a legitimate job for colour. Limit: a fixed per-category hue used consistently can aid recognition; the ban targets decorative colour.
- **Exceptions:** Keep semantic colour for errors, action-needed statuses and owed amounts, because urgency and conversion depend on it - see CLR-04, CLR-05. In commerce, a stock or urgency signal can be a genuine status rather than decoration; test before removing it. A consistent category colour is not decoration.
- **How to apply:** Define colour roles in the tokens (accent, link, danger, warning, success, info, neutral) and expose only roles to screens, never raw hex values. Menu and card icons inherit the text colour by default; the destructive item uses the danger role everywhere (SAF-04).
- **How to check:** Search screen code and menu configurations for raw colour literals; the same action has the same colour on every screen; plain values render in neutral text.

### CLR-07 · Keep the accent for what matters

- **Rule:** Use the accent colour for the primary action, the current or selected item and, at most, one key figure on a surface; keep everything else neutral. Spend the brand colour sparingly rather than tinting every icon, link, separator, label and tile with it.
- **Why:** Colour that is everywhere stops signalling anything.
- **Research:** Supported - [Apple HIG: Color (Liquid Glass color and Best practices)](https://developer.apple.com/design/human-interface-guidelines/color); [NN/g: Guidelines for Visualizing Links](https://www.nngroup.com/articles/guidelines-for-visualizing-links/). Apple: reserve colour for elements that truly benefit from emphasis (status indicators, primary actions), do not colour several controls, and do not style non-interactive text in the interactive colour. No NN/g article stating "reserve the accent for the primary action" could be confirmed; support rests on Apple's HIG and NN/g's link-colour guideline.
- **Exceptions:** Spending the brand colour once as a backdrop (a hero field or header band behind white content, as on many banking home screens) is a valid alternative on consumer and marketing screens; the shared lesson is restraint.
- **How to apply:** Audit the global styles for decorative accent use (row separators, header rules, floating labels, section titles, hover text, card values) and fix those at theme level. Let shared components colour buttons and selected states; screens do not. A key figure in the accent colour belongs to a shared header or stat component that renders it at large-text size, because many accents fail 4.5:1 at body size (NUM-05, TOT-05).
- **How to check:** In a screenshot, the accent appears only on the primary action, the current or selected item and at most one figure. In code, screen-level styles use the accent token only for links and primary actions.

### CLR-08 · Tinted badges over solid fills

- **Rule:** When a status earns a badge (CLR-04), prefer a pale tinted background with coloured text to a saturated solid fill, and make sure the coloured text still reaches 4.5:1 on its tint in light and dark mode. A solid fill remains legitimate for a rare urgent or count badge (such as a notification count).
- **Why:** A soft badge still signals status without competing with the primary action, and solid tags get mistaken for buttons (GOV.UK).
- **Research:** Partial - [GOV.UK Design System: Tag](https://design-system.service.gov.uk/components/tag/); [Microsoft: Badge (Fluent-based CoreAI design system)](https://microsoft.github.io/coreai-design-system/components/Badge/); [Apple HIG: Color](https://developer.apple.com/design/human-interface-guidelines/color). GOV.UK moved from white-on-dark tags to a light background with darker text because users mistook solid tags for buttons - direct support for the tint. But Fluent's default badge is filled and Material 3 notification badges are solid, so a ban on solid fills is too absolute. The text on a tint is text (SC 1.4.3, 4.5:1), and pale pastel pairs often fail on the text side. Apple requires custom colours to have light, dark and increased-contrast variants, so a pastel badge that stays light on a dark card is a real defect.
- **Exceptions:** A rare urgent or count badge may use a solid fill.
- **How to apply:** Define a background-plus-text token pair for each status tone, with separate dark-mode values (a deeper tint with lighter text), and build one badge component on them. Do not run a framework's own badge colours alongside the tokens, which leaves the product with two different reds.
- **How to check:** For each badge pair in every theme and mode, text against tint is at least 4.5:1; dark-mode badges are not light pastel blocks; only one badge system is in use.

### CLR-09 · One recognisable link style

- **Rule:** Style clickable text the conventional way: blue (or the product's single link colour), underlined in running text, in a shade dark enough for 4.5:1 against every background it appears on, including alternate, hover and selected rows. Keep the link look (link colour, underline) off text that does not navigate.
- **Why:** Decades of browser defaults have trained people to read blue, underlined text as a link; a deeper link colour is both easier to spot and easier to read.
- **Research:** Supported - [NN/g: Guidelines for Visualizing Links](https://www.nngroup.com/articles/guidelines-for-visualizing-links/); [W3C WAI: Understanding SC 1.4.1 Use of Color](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html); [The Guardian via Manchester Digital: Why Google has 200m reasons to put engineers over designers (2014)](https://www.manchesterdigital.com/post/manchester-digital/why-google-has-200m-reasons-to-put-engineers-over-designers). NN/g: blue is the strongest link signal; use colour plus underline; reserve the link colour and underline for links (a 2026 editor's note softens underlining to a starting point). WCAG: link text needs 4.5:1 (SC 1.4.3), and a link in running text must be distinguishable without colour (SC 1.4.1: an underline, or 3:1 against the surrounding text plus a non-colour cue on hover and focus, technique G183). The story checks out in outline: Doug Bowman described the 41-shade test in March 2009, and Dan Cobley (Google UK) said in February 2014 that a slightly purpler blue on ad links earned an extra $200m a year. No source names #1A0DAB as the winner; it is documented as Google's control link colour in a 2019 test leak ([GoodUI](https://goodui.org/leaks/google-has-been-a-b-testing-link-colors-again-and-this-light-blue-didnt-pass/)). The ratios are right: #1A0DAB 12.43:1, #0000EE 9.40:1.
- **Exceptions:** The A/B-testing revenue part does not transfer to products without that traffic. Right-to-left scripts do not change the convention.
- **How to apply:** Define one shared link style in the design system (colour token, underline rule, hover, focus and visited states). Navigating cells in a data table use it; values that do nothing on click or tap are never underlined or link-coloured.
- **How to check:** Measure the link colour on every background it appears on; links in running text are underlined (or meet 3:1 plus a non-colour hover and focus cue); no non-link text is underlined; only one link style exists.

### CLR-10 · Measure contrast, in every theme

- **Rule:** Verify text, link and status colours with a measured contrast ratio rather than by eye, for every theme in light and dark mode (and increased-contrast mode where the platform has one), and also look at them under poor conditions: bright light, a dim or washed-out screen.
- **Why:** A contrast meter turns "good enough" into a pass or fail; grey that looks fine on a desk monitor vanishes in glare.
- **Research:** Supported - [Apple HIG: Color (Best practices)](https://developer.apple.com/design/human-interface-guidelines/color); [W3C WAI: Understanding SC 1.4.3 Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html); [Chen, Tan & Wu (CREOL, UCF): Ambient contrast ratio of LCDs and OLED displays](https://api.creol.ucf.edu/Publications/12305.pdf). Apple: check colours in light, dark and increased-contrast contexts and under varied lighting, noting that colours look darker and more muted in bright surroundings. Display research confirms that reflected ambient light lowers effective contrast. WCAG measures colour values only, so the washed-out look is good practice, not a conformance criterion; computed ratios are not rounded, and conformance applies to whatever is rendered, dark mode included.
- **Exceptions:** none stated.
- **How to apply:** Make a contrast matrix part of every token change: each text and status token against each surface, in every theme and mode, with the ratio stated to two decimals and unrounded (4.49:1 fails). Automate the matrix in CI where possible, and add a quick washed-out look (screen brightness down, or a glare simulation) to design review.
- **How to check:** Token changes come with measured ratios; a contrast test runs automatically; dark mode has been reviewed, not assumed.

### CLR-11 · Selection shown by fill and weight, or by shape

- **Rule:** Mark the selected item in a list, segmented control or category selector with a fill or background change combined with bolder weight, or with a clear shape cue such as a tab underline. Whatever the cue, it is not colour alone and reaches 3:1 against adjacent colours, and unselected items stay fully readable (4.5:1).
- **Why:** (The claim that a weight change alone is easy to miss is contradicted by research and is not used.)
- **Research:** Contested - [Smashing Magazine (Kuric, UXtweak): What Makes A Great Toggle Button? Part 2 (2022)](https://www.smashingmagazine.com/2022/08/toggle-button-case-study-part-2/); [NN/g: Tabs, Used Right](https://www.nngroup.com/articles/tabs-used-right/); [W3C WAI: Understanding SC 1.4.11 Non-text Contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html). In a test with about 100 participants per cue on two-option toggles, bold active text had a 1.7% error rate against 6.1% for a saturated fill; the best cue was an inactive option that blends into the background (0.9%), and inverted fills or red against green were among the worst (up to 32.5%). The study tested toggles, not long lists or tab strips. NN/g asks only that the selected tab be highlighted prominently while unselected tabs stay readable; SC 1.4.11 requires a state indicator to reach 3:1, and SC 1.4.1 forbids colour as the only difference.
- **Exceptions:** none stated.
- **How to apply:** Define selected states once in the shared components (tabs, segmented controls, list selection, pickers). Avoid red-versus-green or inverted fills for on and off. Keep unselected labels at full text contrast; a pale unselected tab label is a contrast failure, not a hierarchy device.
- **How to check:** Selected and unselected items are distinguishable in greyscale; the indicator reaches 3:1; unselected labels reach 4.5:1; no screen restyles a selected state locally.

### CLR-12 · Backing for text and icons over images

- **Rule:** When text or an icon sits on an image you do not control, give it its own backing: an opaque circle behind a small icon, or a gradient scrim behind text (about 40% black at the text edge, fading to transparent by the middle, as a starting point), then verify the contrast on the brightest likely image.
- **Why:** Image content is unpredictable; a thin glyph or a white title can vanish on a dark or bright picture, and a scrim darkens only the text area instead of the whole image.
- **Research:** Supported - [Material Design 1: Style - Imagery (scrims and text protection)](https://m1.material.io/style/imagery.html); [W3C WAI: Understanding SC 1.4.3 Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html); [W3C WAI: Understanding SC 1.4.11 Non-text Contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html). Text over an image must reach 4.5:1 against the area it actually sits on (failure F83); an icon over a photo needs 3:1 (SC 1.4.11). Material's guidance: protect only the text area; dark scrims about 20-40% opacity, light 40-60%, ending at 0. The scrim numbers come from Material 1 / 2; no current Material 3 page gives them.
- **Exceptions:** Applies only where content overlays an image.
- **How to apply:** Build the scrim or icon backing into the shared hero, tile or media-card component, with its colour from a token (light and dark values), rather than per screen. Test with worst-case images (white, busy, user-uploaded). Thin strokes need the check most: small text, and scripts such as Hebrew or Arabic at small sizes.
- **How to check:** Place the brightest and busiest likely image under the overlay and measure text against the lightest area behind it (4.5:1) and icons against their surroundings (3:1).

## Tensions between approaches

- **Neutralise status colour, or keep it.** One approach takes colour off status text and amounts, even rendering FAILED as grey text; the counter-argument is urgency and conversion in commerce, and exceptions vanishing in long lists. What decides it: whether the status needs the user's action (CLR-04). Action-needed exceptions and owed amounts keep a semantic cue; plain information goes neutral. In commerce, test urgency signals before removing them.
- **Plain words versus a badge.** Grey words and a tinted badge are both used. Plain words are the default for low-stakes exceptions; a warranted badge is tinted (CLR-08).
- **Accent on the key number versus neutral amounts.** The accent can go to one key metric, or prices can stay neutral. One key figure per surface may carry it, at large-text size; repeated amounts do not (CLR-07, NUM-05).
- **Coloured money versus neutral amounts.** Making every amount neutral lets the sign carry direction (NUM-08); CLR-05 keeps red for amounts that need attention. Colour only where the amount needs action, never on every row, and the sign always.
- **Brand colour as one backdrop versus accent on the action.** The brand colour can be spent on one field behind the content, or on the primary action. Both teach restraint; the backdrop suits consumer and marketing screens, the action accent suits task screens.
- **Unlabelled normal state versus a labelled single record.** The quiet-normal rule is about long lists; a detail view showing one record's state is not a list.
- **WCAG 2 ratios versus perceived readability.** On saturated mid-tone fills the WCAG 2 formula favours black labels while readers often prefer white (Bounteous, APCA). Darkening the fill satisfies both (CLR-02).

## Open questions a team should decide

- Who owns the brand palette, and may the brand primary be darkened (or given an accessible button variant) so white labels pass 4.5:1?
- What do red and green mean for money and trends in each market the product serves, and should green be used for credit at all, given it is the hue hardest to tell from red?
- Which statuses count as needing action, and is a warning and an info tone defined, with dark-mode values?
- Do menu and card icons carry semantic colours, or inherit the text colour?
- In data tables, are links underlined always or only on hover (with a 3:1 colour difference and a focus cue)?
- Is the contrast target WCAG 2 AA only, or will the team also consult APCA for perceived readability?
- Does the product keep one badge system, retiring any framework badge colours that duplicate the tokens?
