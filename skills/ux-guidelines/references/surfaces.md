# Surfaces, depth, radius & motion

Part of the ux-guidelines skill · rule prefix `SRF` · each rule's Research line says how well published research backs it.

This chapter covers how layers are told apart (shadow, surface lightness, dimming), how corners nest, how things move, and what must never change on a timer. Most of these decisions belong in the design tokens and shared components (elevation, radius and motion scales), so a screen inherits them instead of choosing its own.

## Rules

### SRF-01 · Nothing that must be read runs on a timer

- **Rule:** Never auto-advance or rotate content the user is expected to read or act on, and never auto-dismiss an error, a warning or a result that needs action. Whatever changes on its own waits for the user to dismiss it or drive it. A plain success confirmation may time out, provided the information is not lost (inference). On a landing page, prefer one still hero with one message to a rotating carousel.
- **Why:** Content that moves by itself gets filtered out like advertising, and its target moves away just as the user reaches for it. An error that vanishes before it is read leaves the user unsure whether their action happened (inference).
- **Research:** Supported - [NN/g: Auto-Forwarding Carousels and Accordions Annoy Users and Reduce Visibility](https://www.nngroup.com/articles/auto-forwarding/); [NN/g: Indicators, Validations, and Notifications](https://www.nngroup.com/articles/indicators-validations-notifications/); [W3C: Understanding SC 2.2.1 Timing Adjustable](https://www.w3.org/WAI/WCAG22/Understanding/timing-adjustable.html). Nielsen (2013): a study user missed a £100 offer in a box rotating every 5 s.
- **Exceptions:** Movement the user starts (a swipe, a step they open). A countdown that is itself the message and offers both choices, such as an idle-logout warning with stay-signed-in and sign-out buttons (inference; WCAG 2.2.1's warn-and-extend mechanism asks for at least 20 seconds and a single action to extend). An undo offer may expire only as SAF-10 allows: it shows its remaining time, meets WCAG 2.2.1, and the change can still be reversed another way; it never carries an error, a result or a warning.
- **How to apply:** Route errors, warnings and results that need action through a persistent channel (a dialog that waits for dismissal, or an inline message that stays until resolved), and show a failed request once, from one place. If the product has a toast or snackbar, limit it to confirmations whose content is also visible elsewhere, announce it, and let users pause or dismiss it. Do not add rotating tips, news or banners to a dashboard or working screen; on marketing pages, use one still hero, or a carousel only the user moves, with a visible position.
- **How to check:** Search the code for timed notifications (toast and snackbar calls, `timer` or `duration` options on dialogs) and intervals that change visible content; each needs a reason, and none may carry an error or a result. In the running UI, trigger a failure and wait: the message stays.

### SRF-02 · Honour reduced motion; motion never blocks the user

- **Rule:** Give every animation that moves a panel, sheet, form, list or page a reduced-motion variant (under `prefers-reduced-motion: reduce`: no movement, at most a short opacity fade), and never let an animation delay the moment the user can read or act on the content. Content that moves, pulses or blinks endlessly next to other content needs a way to pause, stop or hide it unless it is essential.
- **Why:** Motion is decoration and must not cost the user time or comfort.
- **Research:** Supported - [W3C: Understanding SC 2.3.3 Animation from Interactions](https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html); [W3C: Understanding SC 2.2.2 Pause, Stop, Hide](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html); [Apple HIG: Motion][r1]. SC 2.3.3 (AAA) lets interaction-triggered motion be disabled, with `prefers-reduced-motion` (technique C39) as a sufficient technique; an opacity-only fade is not motion under its definition, but blur may count (erratum), so a blurred backdrop is ambiguous.
- **Exceptions:** A loading spinner is not decoration; under reduced motion it may keep spinning (inference). Small hover and press feedback (a slight scale or lift) is not covered.
- **How to apply:** Put the reduced-motion variant in the same stylesheet or component as the animation. Animations configured in script (a component library's animation options, a JS animation call) cannot be reached by a CSS media query: read `matchMedia('(prefers-reduced-motion: reduce)')` once in a shared helper and pass the result to them. Make panels and sheets interactive as soon as they open, not when the animation ends. Do not add endless decorative animation; if a pulse is needed, stop it after a few cycles.
- **How to check:** Turn on the OS reduce-motion setting: panels, sheets and lists appear without sliding (a fade at most). In code, every keyframe animation or transform / height / position transition that moves a layer has a reduced-motion block or helper check; no decorative `animation: ... infinite` exists; spinners and hover feedback are exempt.

### SRF-03 · Dark themes show depth with lighter surfaces

- **Rule:** In a dark theme, show elevation with surface lightness on a fixed ladder: page background darkest, then cards, then elements on a card, then overlays (side panels, sheets, dialogs, menus) lightest. Example values as a starting point: cards #161618 and a sheet #232326 on a near-black page. Shadows may stay as a secondary cue but should not be the only thing separating two layers, and the levels should be named tokens rather than greys picked per component.
- **Why:** A black shadow on a near-black background disappears, so a card or sheet merges with what is under it. Higher surfaces catch more light, so lightness becomes the depth cue, and a fixed order makes stacking readable everywhere.
- **Research:** Supported - [Apple HIG: Dark Mode](https://developer.apple.com/design/human-interface-guidelines/dark-mode); [Material: Dark theme (Android docs)](https://github.com/material-components/material-components-android/blob/master/docs/theming/Dark.md); [Fluent 2: Elevation][r2] (counter-model). Fluent 2 does the opposite (it raises dark-mode shadow opacity, 28% against 14% in light), so the lighter-surface rule reflects Apple and Material, not a universal standard.
- **Exceptions:** Light themes are unaffected; shadows keep doing the separating there.
- **How to apply:** Define named surface tokens per elevation level (for example page, card, raised, overlay) with a distinct dark value for each, and use each token only for its stated role so a palette change reaches every screen. A common failure is a dark palette where the panel body, its section cards, popups and dialogs all share one value, with stronger shadow opacity standing in for depth. Components never invent a lighter grey to fake a level. After changing the ladder, recheck text contrast on each step.
- **How to check:** In dark mode, a card, a menu over a card, and a dialog over the page are each visibly lighter than what lies beneath. In code, surfaces read only from role tokens; no hex or `rgba()` surface colours sit in component styles (check multi-part values such as gradients and borders too).

### SRF-04 · One shadow per elevation level, grown by offset and blur

- **Rule:** Give each elevation level its own shadow, and do not reuse the card shadow for a menu, popover, panel or dialog that floats above cards. Make a higher layer's shadow fall further and blur wider; lift a layer by offset and blur, not by a darker halo. As a starting point: cards at Y 3 / blur 8 / 8%, a menu at Y 12 / blur 32 / 8%. A modest opacity step at the highest levels is accepted practice (Fluent 2); raising opacity in place of offset and blur is not.
- **Why:** Identical shadows say identical height, so an overflow menu merges with the cards it covers. Under a light source a higher object throws a further, softer shadow of roughly the same darkness. A darker shadow reads as dirt around the element and still does not lift it.
- **Research:** Partial - [Material Components Web: mdc-elevation][r3]; [Fluent 2: Elevation][r2]. Material keeps opacity fixed at every level (0.20 / 0.14 / 0.12) while offset and blur grow, exactly the rule.
- **Exceptions:** In dark themes shadows cannot carry the separation (see SRF-03).
- **How to apply:** Define a named elevation scale in the tokens (card, popover or menu, panel or sheet, dialog), each with its own offset and blur; Fluent's role-to-level mapping is a usable template. Point every floating component, including the component library's own overlays, at the matching level, and do not let screens set shadows on shared components. A hover lift on a clickable card can step up one level using the same colour token.
- **How to check:** Open a menu over a list of cards: the menu's shadow is visibly longer and softer than the cards'. In code, floating layers use the elevation tokens; no change raises a shadow's opacity to gain contrast; screens set no shadow on shared components or overlays.

### SRF-05 · Floating layers: tight plus soft shadow; a border is optional

- **Rule:** Build a floating menu's shadow from two layers: a tight one (about Y 2 / blur 4 / 10%) for the edge and a soft one (about Y 12 / blur 32 / 8%) for height. Using the same recipe on panels and dialogs is an inference. Optionally, where faint shadows can wash out, add a 1px border in a theme colour.
- **Why:** The tight layer keeps the outline crisp where a white layer overlaps white surfaces; the soft layer supplies the depth.
- **Research:** Supported - [Fluent 2: Elevation][r2]; [Material Components Web: mdc-elevation][r3]. Where a border is the only thing marking a floating control's edge, WCAG 1.4.11 (AA, 3:1) applies; a decorative hairline is exempt.
- **Exceptions:** Resting cards do not need the border; a card can rely on a shadow or whitespace alone.
- **How to apply:** Encode the two-layer shadow in the popover, panel and dialog levels of the elevation scale (SRF-04), with the border as an optional token for floating layers that sit over same-coloured surfaces. Apply it to every overlay type, including the component library's context menus and pickers, so they do not keep mismatched default shadows.
- **How to check:** Judgement: menus and dialogs over white content have a crisp edge and a clear lift; in code, overlay shadows and borders come from the shared tokens, not from screen styles.

### SRF-06 · Ease out on entry, about 200-300 ms; exits shorter

- **Rule:** Elements entering the screen use a decelerating (ease-out) curve, not linear, and UI transitions last about 200-300 ms rather than 500-600 ms. Exits accelerate away (ease-in) and run a little shorter than entrances, for example 300 ms in and 200-250 ms out. Set durations and curves once as motion tokens in the shared components, never per screen.
- **Why:** Linear motion feels mechanical; a fast start with a soft landing reads like an object settling. 600 ms feels like waiting, while 200-300 ms reads as instant yet still shows the change. A panel opened on every add, edit and view makes any extra delay add up (inference).
- **Research:** Partial - [NN/g: Executing UX Animations: Duration and Motion Characteristics](https://www.nngroup.com/articles/animation-duration/); [Material 3: Motion (Android docs)](https://github.com/material-components/material-components-android/blob/master/docs/theming/Motion.md). NN/g: most UI animation runs 100-400 ms, about 100 ms for small changes, 200-300 ms for a modal moving in, up to 400 ms for large moves, and around 500 ms it becomes a real drag, which backs 600 against 260 ms.
- **Exceptions:** Spinners and other continuous indicators are linear by nature (inference). Hover, focus and colour feedback runs shorter, about 100-180 ms. Larger movements (a tall form expanding) may take up to about 400 ms.
- **How to apply:** Define motion tokens (for example a short duration for feedback, a medium one for entrances, a shorter one for exits, an ease-out curve for entering and an ease-in curve for leaving) and use them in every shared panel, sheet, menu and dialog, including animation options set in script. Check that the close animation is not simply the open animation reversed at the same length.
- **How to check:** In shared styles and animation configs, a transition that moves a layer lasts 200-300 ms (up to about 400 ms for large moves), uses an ease-out or decelerating curve on entry and an ease-in on exit, and is not linear; screens add no transitions to shared components. Hover feedback and spinners are exempt.

### SRF-07 · Dim what is behind a modal layer

- **Rule:** Dim the content behind a modal panel, sheet or dialog with a scrim. Skip the dimming only when the background must stay readable (for example, a map), and even then, in a dark theme, keep the layer's surface lighter than the page (SRF-03). Use the same scrim token for every kind of modal layer.
- **Why:** Dimming focuses attention on the layer and adds a second depth cue on top of surface and shadow.
- **Research:** Supported - [Material: Bottom sheets (Android docs)](https://github.com/material-components/material-components-android/blob/master/docs/components/BottomSheet.md); [NN/g: Modal & Nonmodal Dialogs](https://www.nngroup.com/articles/modal-nonmodal-dialog/). Material: modal sheets sit above a scrim, standard (non-modal) sheets have none, which backs both the rule and its exception.
- **Exceptions:** Non-modal floating layers (context menus, picker popups, toolbar dropdowns) are not dimmed (inference: they close on an outside click and the page stays the subject).
- **How to apply:** Define a scrim token per theme and mode and point every modal surface at it: side panels, bottom sheets, dialogs, and the component library's popups and alert dialogs, which often ship their own default shading. Pair the scrim with real modality: focus moves into the layer, stays there, and the page behind is inert.
- **How to check:** Open each kind of modal layer: the background dims by the same amount, and Tab cannot reach the page behind. In code, no screen clears or recolours a modal backdrop.

### SRF-08 · One radius family per component

- **Rule:** Inside one component, use one radius family: one larger radius for the outer container and one smaller radius for what is nested in it, defined once in the theme instead of chosen by each element. For example, a 16 outer radius with 8 for everything inside. Treat the pair as the token default; where an element sits close to its container's corner, SRF-09's geometry decides the inner value.
- **Why:** Unrelated radii make a component look assembled from different kits; a nested system makes it read as one object.
- **Research:** Partial - [Apple: ConcentricRectangle][r4]. Deriving inner corners from the outer one rather than choosing them freely holds: Apple computes each nested radius from its container without hard-coded values, and lists Capsule and Circle as separate shapes.
- **Exceptions:** Circles and capsules (avatars, badges, round icon buttons) are a shape, not a radius step (inference, matching Apple's separate shapes).
- **How to apply:** Define a small named radius scale in the tokens (for example control, card, dialog or document, and full for circles and capsules) and make the component library's buttons, inputs, popups and cards agree with it. Screens take radii from the components they use; where a screen-owned element needs a corner, it uses a scale value, never a new one.
- **How to check:** Every `border-radius` in the code is a scale token or a circle / capsule value; no nested element has a larger radius than its container.

### SRF-09 · Nested corners: outer radius minus padding

- **Rule:** When a rounded element sits close inside a rounded container, with padding smaller than the container's radius, give it the container's radius minus that padding, and never a larger radius than the container. When the padding is at least the outer radius, use the component's inner radius from SRF-08. An element flush with its container (no padding) takes radius 0 at that edge (inference). The rule applies at each nesting level (inference).
- **Why:** Concentric curves stay parallel, so the gap is even all round. With equal radii the corner gap grows to about 1.4 times the padding and the inner element looks like a pill floating in its frame; an inner shape rounder than its container looks mismatched.
- **Research:** Supported - [Apple: ConcentricRectangle][r4]. The geometry checks: with equal radii and inset p the corner gap is p x √2, 22.6 for p = 16, matching the measured 23.
- **Exceptions:** Where the padding is at least the outer radius, follow the component's inner radius from SRF-08 rather than forcing square corners.
- **How to apply:** In shared components, derive the inner radius from the outer radius and padding (a calculated value or token pair) wherever an image, table or inner block sits near a rounded container's corner. Watch responsive breakpoints: padding often shrinks on small screens while radii stay, which turns a correct nesting into equal radii with too little padding. A table or image flush inside a rounded card gets radius 0 on its flush edges (or the card clips it).
- **How to check:** At every breakpoint, no nested radius is larger than its container's, and where padding is smaller than the outer radius the inner radius equals outer minus padding; per-corner radii use logical properties.

### SRF-10 · No entrance choreography in working lists

- **Rule:** Do not animate table or list rows on load, on reload or after a search. If a card list or tile page gets an entrance at all (say, a consumer app's first render), stagger only the first screenful by a few tens of milliseconds (about 45 ms per item), play it once, and never replay it on a data refresh.
- **Why:** A short stagger can make a list feel polished, but per-item delays reach seconds on a long list (50 items x 45 ms is over 2 s), and replaying an entrance slows repeated work.
- **Research:** Supported - [Apple HIG: Motion][r1]; [NN/g: Animation for Attention and Comprehension](https://www.nngroup.com/articles/animation-usability/). Apple: avoid motion on frequent interactions, and do not make people wait for an animation they see more than once.
- **Exceptions:** none stated.
- **How to apply:** Keep working lists, tables and search results static. Put any one-time entrance in the shared list or tile component, capped to the first screenful, with a reduced-motion variant (SRF-02), so screens cannot add their own.
- **How to check:** Run a search twice and reload a list: rows appear without animation. In code, no staggered `animation-delay` or row entrance animation sits on tables, list items or tiles at screen level.

### SRF-11 · Shadow colour comes from the theme

- **Rule:** Take a shadow's colour from a theme token, never a literal, and keep shadows dark in every theme. Whether that token is neutral black or a tinted dark neutral is a theme decision; tinting light-mode shadows navy has no support and is not part of the rule. Never derive a shadow colour from a text-colour token, whose value flips to light in dark mode.
- **Why:** A token lets each theme set its shadow once and reach every screen. A shadow mixed from a text colour turns into a faint light glow in dark mode (inference from how such tokens behave).
- **Research:** No source - no source recommends tinting shadows with a hue. [Material Components Web: mdc-elevation][r3] uses one dark shadow colour at fixed opacities, and [Fluent 2: Elevation][r2] keeps neutral shadows and adjusts opacity by surface luminosity through brand shadow tokens. Both support the tokenised form and keeping shadows dark in every theme.
- **Exceptions:** Dark themes, where shadows barely show and separation comes from surfaces (SRF-03).
- **How to apply:** Define a shadow-colour token per theme and mode and build every shadow from it (directly, or by mixing it to the needed opacity). Lint rules that catch a colour literal only at the start of a value miss literals inside `box-shadow`, `border` and gradient values; check those by hand or extend the rule.
- **How to check:** Every `box-shadow` reads its colour from a shadow token, with no hex or `rgb(a)()` anywhere in the value and no text-colour token; in dark mode no shadow renders as a light glow.

### SRF-12 · Optical centring of asymmetric glyphs

- **Rule:** Centre an asymmetric glyph (a play triangle, an arrow, a chevron) inside a round or square button by its visual weight, not its bounding box: start from the geometric centre, nudge toward the pointed or light side until it looks balanced, and confirm by eye. Where possible build the nudge into the asset's own padding (its SVG `viewBox`), so a mirrored asset carries it along. In right-to-left locales, any CSS nudge must flip whenever the glyph is mirrored.
- **Why:** The eye judges centre by where the mass sits; a triangle's mass is near its flat side, so a box-centred triangle looks as if it leans that way. No fixed offset fits every shape.
- **Research:** Supported - [Apple HIG: Icons](https://developer.apple.com/design/human-interface-guidelines/icons); [Apple HIG: Right to left](https://developer.apple.com/design/human-interface-guidelines/right-to-left); [W3C: CSS Logical Properties and Values Level 1](https://www.w3.org/TR/css-logical-1/). Apple says asymmetric icons can look unbalanced when centred geometrically, that the adjustments are very small, and suggests baking them into asset padding.
- **Exceptions:** Icons from established icon fonts and sets are usually balanced in their own box already.
- **How to apply:** Prefer an icon from the product's icon set. When a custom SVG goes into a round button, check it by eye and put any nudge into the SVG's padding; failing that, use a logical offset (`margin-inline-start`) or a direction-aware transform in the shared component, never a fixed left or right margin.
- **How to check:** Judgement for the visual balance; in code, no physical `margin-left` / `margin-right` nudges an icon, and a mirrored icon's nudge flips with it in an RTL locale.

[r1]: https://developer.apple.com/design/human-interface-guidelines/motion
[r2]: https://fluent2.microsoft.design/elevation
[r3]: https://github.com/material-components/material-components-web/blob/master/packages/mdc-elevation/_elevation-theme.scss
[r4]: https://developer.apple.com/documentation/swiftui/concentricrectangle
