# Mobile, touch & resilience

Part of the ux-guidelines skill · rule prefix `MOB` · each rule's Research line says how well published research backs it.

This chapter covers how screens hold up on phones and tablets, with large text and with long translations: how big a tap target is, where frequent actions sit, which part of a row may be cut, which containers must grow with their content, and which keypad an input brings up. Placement is described by start and end edges so it mirrors in right-to-left layouts, and most fixes here belong in shared components (buttons, list rows and cards, toolbars, inputs) rather than on single screens.

## Summary

| ID | Rule | Research |
| --- | --- | --- |
| MOB-01 | Keep the amount whole; the name beside it truncates (see NUM-01) | partial |
| MOB-02 | Touch targets of 44 px, made with padding rather than larger icons | supported |
| MOB-03 | Buttons and text containers grow with their text; no clipping fixed heights | supported |
| MOB-04 | Space adjacent icon actions so their hit areas never overlap | supported |
| MOB-05 | On phones, keep frequent actions out of small top-corner targets | contested |
| MOB-06 | Wrap a name to two lines only when nothing else identifies the row | partial |
| MOB-07 | Numeric, amount and date fields open the matching keypad on touch devices | supported |
| MOB-08 | Test at 320 px, at 200% text and beyond, in the longest language | supported |
| MOB-09 | Never block zoom or override the user's text size | supported |
| MOB-10 | A horizontally scrolling strip shows a partly cut item at its end | supported |
| MOB-11 | A coloured header reaches the top edge; no stray band above it | partial |

## Rules

### MOB-01 · The amount stays whole; the name takes the ellipsis

- **Rule:** NUM-01 owns the rule: never cut an amount; the label beside it gives way. This entry adds the narrow-screen recipe for a label-plus-amount row. Exactly one side may shrink, and it is the name; the amount keeps its full width on one line. If even the full amount does not fit at the narrowest width, move it to its own line rather than cut or shrink it.
- **Why:** See NUM-01. When both sides shrink, neither the name nor the number is readable.
- **Research:** Partial - [W3C: Understanding SC 1.4.10 Reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html) · [W3C: Understanding SC 1.4.4 Resize Text](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html) · [W3C Internationalization: Inline markup and bidirectional text in HTML](https://www.w3.org/International/articles/inline-bidi-markup/). WCAG bans loss of information on reflow and lists clipped or truncated text as a failure; a truncated string needs a way to reveal the full text. W3C Internationalization backs isolating mixed-direction values. Where even the full amount does not fit at 320 px, Reflow allows a different layout (the amount on its own line), not a cut value.
- **Exceptions:** Approximate counts may be abbreviated instead (NUM-12). Never money.
- **How to apply:** Build it once in the shared list-row and card components: the amount slot neither shrinks nor wraps, and the name slot may shrink (in a flex layout it needs a zero minimum width) and ends in an ellipsis, with the full name reachable by opening the record or through a tooltip. Render the amount as the single string the formatter returns; wrapping it in `<bdi>` is allowed, forcing it left-to-right is not (NUM-08, WRD-10). In native lists use the platform's equivalent of shrink priority (for example content-compression resistance on iOS, or constraints and weights on Android).
- **How to check:** In code, the amount element in a row carries no ellipsis or truncation and cannot shrink, while its name sibling can. In the running UI at 320-360 px, with the longest realistic name and the largest realistic amount, every amount is whole.

### MOB-02 · Touch targets of 44 px, made with padding rather than bigger icons

- **Rule:** In touch layouts, give every tappable element (icon buttons, a card's overflow menu, chip remove buttons, a close X, carets, checkboxes, chips) a hit area of 44 × 44 px (44 pt on iOS, 48 dp in Material), however small the visible glyph. Reach that size with padding or an invisible hit box, not by enlarging the icon. Give targets in corners and destructive actions the full size or more. With a mouse only, 24 × 24 px is the floor.
- **Why:** A fingertip is wider than a 20-28 px glyph, so a small target is missed or the tap lands on a neighbour. Padding counts toward the tap area, so the control can grow without looking bigger. Scaling the glyphs up also fixes the tap, but makes the bar look heavy.
- **Research:** Supported - [Apple HIG: Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility) · [W3C: Understanding SC 2.5.8 Target Size (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) · [W3C: Understanding SC 2.5.5 Target Size (Enhanced)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-enhanced.html). WCAG 2.2 SC 2.5.8 (AA) sets 24 × 24 CSS px for all pointer input, touch included; SC 2.5.5 (AAA) sets 44 × 44. WCAG defines the target as the region that accepts the pointer action, so padding or an invisible hit box counts. NN/g recommends at least 1 × 1 cm, and Hoober (UXmatters, 2017) found corner targets need about 12 mm against about 7 mm at the centre. Material's 48 dp was not re-verified (the page did not render).
- **Exceptions:** With a mouse, a smaller visual is acceptable if the padding stays generous; per the research, 24 px is the floor for every pointer and 44 px the touch target.
- **How to apply:** Put hit-area sizing in the design system: one shared icon-button component with a minimum target and the glyph centred, and chips, close buttons and carets built on it. Build anything tappable as a real button or link so it inherits that sizing (ACT-16).
- **How to check:** In code, tappable elements are buttons or links, not plain containers with click handlers, and icon buttons have a minimum target of 44 px in touch layouts (24 px for pointer-only ones). In the running UI on a phone, measure targets in the inspector and tap each corner control and each icon beside another one.

### MOB-03 · Let buttons and text containers grow with their text

- **Rule:** Size buttons, list rows, cards and other text containers from a minimum height plus padding, never from a fixed height that clips. When a line grows (a larger text setting, browser zoom, a longer translation), the container gets taller. A button label wraps to a second line rather than being clipped, especially when it carries critical content such as an amount, and the button beside it in the same row stretches to the same height.
- **Why:** A fixed-height container clips its own content as text grows. The first thing lost is often the critical line: the price inside the Pay button, or the subtitle of a row. A taller button is less harmful than losing what the user needs at the moment of committing.
- **Research:** Supported - [W3C: Understanding SC 1.4.4 Resize Text](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html) · [W3C: Understanding SC 1.4.12 Text Spacing](https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html) · [Android Developers: Android 14 non-linear font scaling](https://developer.android.com/about/versions/14/features). WCAG 1.4.4 (AA) requires 200% text with no loss, lists clipping as a failure, and names em-sized containers and liquid layout as sufficient techniques. SC 1.4.12 (AA) fails fixed-height containers that clip when spacing grows (from general WCAG knowledge, not fetched). Android 14 says not to define view heights assuming implicit padding, and to test at 200%.
- **Exceptions:** None stated. Fixed sizes stay fine for elements that hold no text (icons, avatars, thumbnails).
- **How to apply:** In the design system, buttons use a minimum height and vertical padding and allow their label to wrap; button rows stretch their items to a common height; list rows and cards use a minimum height. On native platforms, support the OS text size with self-sizing cells. Pair a fixed height with hidden overflow only on elements that contain no text.
- **How to check:** In code, no element that contains text combines a fixed height with hidden overflow, and no button label or amount carries an ellipsis. In the running UI at 200% text (the OS setting on native; browser zoom and a larger default font size on the web), every label, subtitle and amount is still visible.

### MOB-04 · Keep adjacent icon actions apart

- **Rule:** Space adjacent icon actions so that their touch areas do not overlap; one tap should be able to hit only one target. Keep a destructive action away from a harmless one, or move it into a menu where it is confirmed or can be undone.
- **Why:** When hit areas overlap, a finger aimed at one action lands on the next, and a mis-tap can turn archive into delete. Take extra care where a destructive action sits next to a harmless one.
- **Research:** Supported - [W3C: Understanding SC 2.5.8 Target Size (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) · [Apple HIG: Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility) · [NN/g: Touch Targets on Touchscreens](https://www.nngroup.com/articles/touch-target-size/). SC 2.5.8 (AA) counts spacing: an undersized target passes only if a 24 px circle centred on it does not intersect a neighbour or its circle. Apple asks for about 12 pt of padding around bezeled controls and about 24 pt around borderless (icon-only) ones. NN/g gives about 2 mm as the usual minimum gap and warns that spacing cannot make up for targets that are too small. Hoober (UXmatters, 2017) backs the extrapolation: keep dangerous controls far from other targets.
- **Exceptions:** None stated.
- **How to apply:** Use one gap token between icon buttons in the shared toolbar, row-action and chip components. Keep only the frequent row actions visible and put the rest, including delete, in an overflow menu (ACT-11), unless delete is the row's main action.
- **How to check:** In code, adjacent icon buttons have a gap and their padding or hit boxes do not overlap. On a phone, a tap at the edge of each icon never triggers its neighbour.

### MOB-05 · On a phone, keep frequent actions out of small top-corner targets

- **Rule:** On a phone, do not put the screen's most frequently tapped action in a small top-corner target. The bottom edge is a good home for frequent and commit actions (add, send, pay); rarely used actions (settings, export) can stay at the top or in a menu. Do not move everything down. A floating action placed in a corner gets a larger target and sits at the inline-end corner; a bottom-centre placement works for either hand and does not change with reading direction.
- **Why:** The research keeps the conclusion but not the reach argument: corners are where taps are least accurate, the centre is where people prefer to look and touch, and edges suit secondary actions. The bottom zone is scarce, so only frequent actions belong there.
- **Research:** Contested - [UXmatters (Hoober, 2013): How Do Users Really Hold Mobile Devices?](https://www.uxmatters.com/mt/archives/2013/02/how-do-users-really-hold-mobile-devices.php) · [UXmatters (Hoober, 2017): Design for Fingers, Touch, and People, Part 1](https://www.uxmatters.com/mt/archives/2017/03/design-for-fingers-touch-and-people-part-1.php). The 49% traces to Hoober 2013: 49% of 780 people seen touching their phones (of 1,333 observations, in public places), with 36% cradled and 15% two-handed, and a warning that grip changes every few seconds. In 2017 Hoober asked readers to stop citing that data, called the popular thumb-sweep chart incorrect, and found that people prefer the centre of the screen, corners are least accurate, and Back (often a top corner) is the most-used button. His advice: primary content in the centre, secondary actions along the top and bottom edges, tertiary functions in a corner menu. What holds: avoid small top-corner targets for frequent actions; bottom-edge placement is fine; rare actions go in menus. What does not: thumb reach as the reason, and about half holding one-handed as a stable fact.
- **Exceptions:** Desktop is not a reach problem. Platform navigation conventions (a top back button, a bottom tab bar) follow the platform. People do not always use their thumb.
- **How to apply:** Decide placement in the shared mobile layout (a bottom action bar or one floating-action component), not screen by screen. Keep commit actions in a bottom bar on phones. Keep a floating button from covering the last list item's controls or a totals footer (pad the end of the list).
- **How to check:** On a phone, the most frequent action on each main screen is not a small top-corner icon, and any floating button leaves the last row's controls tappable.

### MOB-06 · Two lines for a name only when nothing else identifies the row

- **Rule:** NUM-01 owns the rule: a label truncates when something else identifies the row, and wraps to at most two lines when it is the only identifier. On phone cards, make sure something else identifies the row (a logo, a code, an order number, a secondary line), so the name can stay on one line. At large text sizes prefer wrapping to cutting a name down to a few characters.
- **Why:** A wrapped label makes its row taller than its siblings, which is not worth it when the row's identity is carried elsewhere.
- **Research:** Partial - [Apple HIG: Typography](https://developer.apple.com/design/human-interface-guidelines/typography) · [W3C: Understanding SC 1.4.10 Reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html). Truncation is acceptable when the full text is reachable: Reflow accepts truncated strings with a way to reveal them, and Apple accepts truncation in scrollable lists only when a separate view shows the rest. No source supports truncating to keep rows uniform as an aim in itself; Apple leans toward letting labels wrap.
- **Exceptions:** Keep visible the part of a name that tells sibling rows apart (live, acoustic and remix versions of one song); see NUM-06 and NUM-10. Where names share a long common prefix, a second line or the code beside the name is the fix.
- **How to apply:** In the shared card component, declare which field identifies the row and render it on every card. Let the title wrap to two lines automatically when no identifier is configured, or when the text size is large.
- **How to check:** On a 360 px phone, every card shows an identifier besides a possibly truncated name, and opening the card reveals the full name.

### MOB-07 · The right keypad for numbers, amounts and dates

- **Rule:** On touch devices, typed numeric fields bring up a digit keypad instead of the full keyboard: `inputmode="decimal"` for money and other values with decimals, `inputmode="numeric"` for ids, codes, card numbers and typed date parts. Keep `type="text"` with an input mode rather than `type="number"`. Where negative values are allowed, give a way to enter the minus sign, because numeric keypads may lack one.
- **Why:** Amounts and dates are digits, so a digit keypad saves switching keyboards and keeps letters out.
- **Research:** Supported - [GDS Technology blog: Why the GOV.UK Design System team changed the input type for numbers](https://technology.blog.gov.uk/2020/02/24/why-the-gov-uk-design-system-team-changed-the-input-type-for-numbers/) · [MDN: inputmode](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/inputmode) · [GOV.UK Design System: Date input](https://design-system.service.gov.uk/components/date-input/). GOV.UK uses `type="text"` with `inputmode="numeric"` for date parts and moved away from `type="number"` (mouse-wheel changes, rounding and exponent notation, screen-reader problems). MDN: `numeric` gives digits only, `decimal` adds the locale's decimal separator, and neither guarantees a minus key.
- **Exceptions:** Desktop users type on a physical keyboard and are unaffected. Values that can contain letters (some postcodes, alphanumeric codes) keep the text keyboard.
- **How to apply:** Set the input mode in the shared number, amount, code and date input components, so each kind of field gets it without work on each screen. On native platforms use the matching keyboard type (for example a decimal pad on iOS, or a decimal number input type on Android). Whether dates are typed or picked is FRM-08's decision; this rule covers the typed case.
- **How to check:** In code, numeric inputs carry an input mode (decimal for money, numeric for codes and date parts) and none uses `type="number"`. On an iOS and an Android device, each field opens the expected keypad, and negatives can be entered where they are allowed.

### MOB-08 · Test with the worst case: narrowest width, high zoom, longest text

- **Rule:** Before calling a list, card, footer or dialog done, check it at the narrowest supported width (320 CSS px on the web, the same as a 1280 px window at 400% zoom), with the longest realistic name, the largest realistic amount and the longest supported language. Check it also at 200% text and beyond, since some platforms allow more. The general habit of testing with worst-case content is PRC-05; this rule sets the mobile thresholds.
- **Why:** Truncation conflicts and clipping only appear at the narrow width with worst-case content. A layout that survives a moderate enlargement can still break for users who go further: Android stops at 200% text size and iOS goes past 300%.
- **Research:** Supported - [W3C: Understanding SC 1.4.10 Reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html) · [W3C: Understanding SC 1.4.4 Resize Text](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html) · [Apple HIG: Typography](https://developer.apple.com/design/human-interface-guidelines/typography). The research sets a stricter width: Reflow (AA) requires no two-dimensional scrolling at 320 CSS px, which equals a 1280 px window at 400% zoom. Data tables may scroll sideways inside their own container under the table exception; the page around them may not. Resize Text (AA) requires 200% with no loss at every step.
- **Exceptions:** None stated.
- **How to apply:** Put a test matrix in the definition of done: 320 and 360 px, each band where the layout switches (for example where a table becomes cards or a side panel becomes a bottom sheet), 200% and the platform's largest text size, the longest language, and right-to-left if supported. Keep worst-case fixtures (longest names, largest amounts, empty optional fields) for screenshots and visual tests.
- **How to check:** Judgement in the running UI: screenshots at each point of the matrix show no clipped text, no page-level sideways scrolling and no cut amount.

### MOB-09 · Never lock text size or zoom to protect a layout

- **Rule:** Do not block, cap or ignore the user's text-size or zoom preference to keep a layout tidy. Fix the layout instead.
- **Why:** People enlarge text because they need it. A locked size keeps the screen neat but unreadable for exactly those users.
- **Research:** Supported - [W3C ACT rule b4f0c3: Meta viewport allows for zoom](https://www.w3.org/WAI/standards-guidelines/act/rules/b4f0c3/) · [W3C: Understanding SC 1.4.4 Resize Text](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html). The ACT rule fails `user-scalable=no` and `maximum-scale` below 2 (mapped to SC 1.4.4 and 1.4.10); most modern browsers ignore or override it, so the harm falls mainly on older mobile browsers. A root font size fixed in pixels is not by itself a 1.4.4 failure while browser zoom works; sizing in rem or percentages would also honour the browser's font-size setting.
- **Exceptions:** None stated.
- **How to apply:** On the web: a viewport meta without `user-scalable=no` and without a `maximum-scale` below 2, no handlers that cancel pinch or Ctrl+wheel zoom, and type sizes in rem so the browser's default size applies. On native platforms: support the OS text size (Dynamic Type on iOS, scalable sp units on Android) and do not cap it to save a layout.
- **How to check:** The viewport meta has no `user-scalable=no` and no `maximum-scale` below 2; no code cancels Ctrl+wheel or pinch gestures; on native, text responds to the OS text-size setting. A root font size fixed in pixels is a preference to raise, not a failure.

### MOB-10 · A sideways-scrolling strip shows a cut item at its end edge

- **Rule:** When a row of chips, tiles, cards or tabs scrolls horizontally, let it run past the end margin so that the last visible item is partly cut off. The cut sits at the inline-end edge, which is the left in right-to-left layouts. On desktop, add an always-visible control (arrows or a scrollbar) as well.
- **Why:** A partly visible item shows there is more to swipe. A row that fits neatly inside equal margins says that this is all there is.
- **Research:** Supported - [NN/g: Mobile Carousels](https://www.nngroup.com/articles/mobile-carousels/) · [NN/g: Beware Horizontal Scrolling and Mimicking Swipe on Desktop](https://www.nngroup.com/articles/horizontal-scrolling/). On desktop (Sherwin, 2014) sideways content is often overlooked and even arrows go unnoticed, so desktop needs a visible, always-on control or scrollbar.
- **Exceptions:** A row that does not scroll keeps its symmetric padding. When the items are few and space allows, wrapping is simpler than scrolling.
- **How to apply:** Build it into the shared strip component: size items so that part of one falls at the edge at common widths, rather than fitting an exact count; start the strip at the inline-start edge so it mirrors in right-to-left layouts; keep keyboard focus able to scroll items into view.
- **How to check:** At 360 px, at about 390 px and at tablet width, a scrolling strip shows a partly cut item at its end edge; on desktop a scroll control is visible.

### MOB-11 · No stray colour band above the header

- **Rule:** A coloured header reaches the top edge of the screen, behind the status bar or safe area, with no band of a different colour above it. On the web, set the browser's theme colour to the header colour for each theme and for light and dark mode.
- **Why:** A strip of another colour above a coloured header looks like a gap or a bug (a common design judgement; no research found for it).
- **Research:** Partial - [MDN: `<meta name="theme-color">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/meta/name/theme-color) · [Can I use: Meta theme-color](https://caniuse.com/meta-theme-color). The web mechanism (`theme-color`, with `media` variants for light and dark) exists but has limited support: Chrome for Android and Samsung Internet honour it; Firefox does not; iOS Safari supported it in versions 15 to 18 and is listed as not supporting it from Safari 26. On current iPhones the browser tints from the page itself, so a header that reaches the top edge is the more durable fix.
- **Exceptions:** This is about native phone screens; a web page has no status bar of its own, so on the web it matters little.
- **How to apply:** Native: draw the header background edge to edge, under the status bar and into the safe area, keep the content inside the safe area, and set the status-bar text style to contrast with the header. Web: make the header the first thing at the top of the page, and have the theme switcher set `theme-color` (with light and dark `media` variants) from the active theme's header colour token rather than a hard-coded value.
- **How to check:** On a phone, no band of a different colour sits above the header in any theme or mode; on the web, `theme-color` equals the active theme's header colour.

## Tensions between approaches

- **Grow and wrap (MOB-03) against one line and uniform height (MOB-06, NUM-01).** Letting buttons and rows grow and wrap loses nothing; keeping a name on one truncated line keeps rows even. Reconciliation: what decides is whether the text is critical and unique. An amount, a commit label or the row's only identifier wraps or grows; a name that a code or logo already identifies truncates, provided the full name is reachable. At large text sizes the research leans toward wrapping (Apple HIG, WCAG 1.4.10).
- **Thumb reach as the reason for bottom placement (MOB-05).** The popular 49% one-handed figure and thumb-zone charts are disputed by their own source: Hoober (2017) superseded his 2013 grip data and called thumb-sweep charts incorrect. The softened rule rests on what survives: corners are least accurate, the centre is preferred, edges suit secondary actions.
- **Bottom centre against a bottom corner (MOB-05).** The bottom centre suits either hand and needs no mirroring; many design systems place a floating action button in a bottom corner. A corner sits at the inline-end edge and needs a larger hit area (Hoober). A team decision.
- **Which minimum target size (MOB-02).** Apple recommends 44 pt (minimum 28 pt) and Material 48 dp; WCAG 2.2 sets 24 px at AA for every pointer and 44 px at AAA. The condition is the input: touch layouts take 44 (or the platform's figure), and 24 is the floor everywhere.
- **Cut-off scroll strip (MOB-10) against even margins.** Breaking the end margin applies only to a strip that really scrolls; everywhere else even margins hold.

## Open questions a team should decide

- Which minimum touch target does the design system adopt: 44 px everywhere on touch, or the platform figure (44 pt on iOS, 48 dp on Android)?
- What is the official test matrix: narrowest width (320 px as WCAG sets it, or 360 px), text sizes (200%, 400% zoom, the platform maximum), languages and right-to-left?
- Where do frequent actions live on phones: a bottom action bar, a centred pill or a corner floating button, and which actions count as frequent?
- On the web, is the root type size set in pixels or in rem (MOB-09)?
- What do phones show for wide data tables: sideways scrolling inside the table, a card view, or a reduced column set?
- Are dates typed with a numeric keypad or chosen in the native picker on phones (MOB-07 with FRM-08)?
