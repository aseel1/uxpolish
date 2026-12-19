# Navigation, structure & search entry

Part of the ux-guidelines skill · rule prefix `NAV` · each rule's Research line says how well published research backs it.

This chapter covers how people find their way to a screen, a record or an action: what stays visible and what goes into an overflow menu, how many choices are shown at once, one entry point per job, where search and filters live, how long lists are grouped, and how users get back to where they were.

## Summary

| ID | Rule | Research |
| --- | --- | --- |
| NAV-01 | Keep one control per job; remove second triggers for the same result | supported |
| NAV-02 | Show applied filters as removable chips with values, even above empty results | supported |
| NAV-03 | Keep the search entry visible, labelled and prominent when layouts shrink | supported |
| NAV-04 | Put the main job and required inputs in the first, open position | partial |
| NAV-05 | Keep daily destinations visible; hide only rare items behind menus | supported |
| NAV-06 | About five visible destinations, rare ones in overflow (see ACT-11) | partial |
| NAV-07 | Show the result count and a reset beside the filter chips | partial |
| NAV-08 | After a side trip, return to the exact place and list state | supported |
| NAV-09 | Show results straight away; never gate them behind a filter step | partial |
| NAV-10 | Order by frequency; put rare options behind progressive disclosure | partial |
| NAV-11 | Group long lists under titled sections, one concern each | supported |
| NAV-12 | A trailing drill-in arrow means "opens another screen", nothing else | supported |
| NAV-13 | Open context-bound features where they are used, already scoped | partial |
| NAV-14 | Give a visible one-step route to problem records | partial |
| NAV-15 | Paged content shows its position - see DAT-05, FLW-01, SRF-01 | supported |
| NAV-16 | Offer the likely next choices before a blank input | not checked |
| NAV-17 | Give navigation tiles distinct, stable images or icons | not checked |

## Rules

### NAV-01 · One entry point per job

- **Rule:** When two or more controls on one screen produce the same result (a search button, a search field, a filter button and a floating search pill that all lead to the same results; a refresh button next to a list that already reloads itself), keep one. Put the submit action inside or directly beside the field it submits. Do not give two different functions the same icon.
- **Why:** Users cannot tell that equivalent controls are equivalent, so they stop to choose between them or try each in turn.
- **Research:** Supported - [NN/g: The Same Link Twice on the Same Page](https://www.nngroup.com/articles/duplicate-links/); [Scheibehenne, Greifeneder & Todd 2010: choice-overload meta-analysis](https://abcwest.cogs.indiana.edu/pmwiki/pdf/scheibehenne.options.2010.pdf). NN/g finds that duplicate entry points to the same destination generally hurt: users try both, and the extra choice adds strain. WCAG 2.2 SC 3.2.4 Consistent Identification (AA) is related: two different functions sharing one icon blur identification.
- **Exceptions:** Duplicates are justified when there is strong evidence that different user groups look in different places (NN/g). Distinct power features used by experts are not duplicates; the rule targets controls that do exactly the same thing. A multi-field filter form keeps its own run button. A handler that reloads a list after its own action (a status toggle, say) is not a second trigger.
- **How to apply:** List every control on the screen and what it produces; where two produce the same result, keep the one in the most expected place. When a product has both a server-side filter and an in-page quick search, they do different jobs: give them distinct names and distinct icons, and add no third way to reach either. Put this in the shared list toolbar or page header so every screen inherits one entry, rather than deciding it screen by screen.
- **How to check:** In the running UI, no two controls lead to the same result, and no two different functions share an icon. In code, no extra refresh or show-all control sits beside a list that reloads itself after changes, and no second search box sits above a list that already has one.

### NAV-02 · Applied filters stay visible, with their values

- **Rule:** Show each applied filter as a chip that carries the chosen value (not just the filter's name) and can be removed on its own. Keep the chips visible whenever the filter form is closed, including above a zero-results state.
- **Why:** Users can see why a list is short or empty without reopening the form, and can relax one constraint instead of clearing all of them. A chip that shows the value reports what was applied.
- **Research:** Supported - [Baymard: How to Design Applied Filters](https://baymard.com/blog/how-to-design-applied-filters); [MoJ Design System: Filter component](https://design-patterns.service.justice.gov.uk/components/filter); [W3C: Understanding SC 1.3.1 Info and Relationships](https://w3c.github.io/wcag/understanding/info-and-relationships.html). Baymard: always show applied filters in an overview, with the selected values (not a count), the filter type where the value alone is ambiguous, and a large, direct remove target for each; 28% of benchmark sites show no overview. Accessibility: the remove control needs keyboard access and a button role with an accessible name such as "Remove filter: Status" (2.1.1 Keyboard, A; 4.1.2 Name, Role, Value, A) and a 24x24 px target (2.5.8, AA). Baymard's reasoning (users need confirmation that filtering is in effect) argues for showing a limit even when it equals the default, such as a default date range.
- **Exceptions:** none stated.
- **How to apply:** Format chips as `label: value`, where the value is the human-readable text (a description, never a raw code or id), so lookup values must be resolved before display. Show a date range as a formatted range, optionally with its length in days or nights. Make the remove control a real button, reachable by keyboard, at least 24x24 px, with an accessible name that names the filter. In right-to-left locales, isolate a value that mixes scripts with numbers, dates or Latin codes (`<bdi>` or `dir="auto"`) so a range or code does not reorder. Build the chips once in the shared filter or list component; screens should never hand-roll or hide them. An empty result should also name the filters that caused it (see STA-02).
- **How to check:** Apply several filters and close the form: each appears as a chip with a readable value; one can be removed by keyboard; a screen reader announces its name; at zero results the chips are still in view; no chip shows a raw id.

### NAV-03 · The search entry stays visible, named and prominent

- **Rule:** Keep the search or filter entry visible, recognisable and the clearest entry point on a screen where finding things is the main job, including when toolbars collapse for small screens or navigation is reorganised. On desktop and tablet, show a search field or a labelled button rather than a bare magnifier icon.
- **Why:** A reorganisation can silently drop a search entry. One obvious entry removes the decision of how to search.
- **Research:** Supported - [NN/g: The Magnifying-Glass Icon in Search Design](https://www.nngroup.com/articles/magnifying-glass-icon/); [NN/g: Icon Usability](https://www.nngroup.com/articles/icon-usability/); [Dan McKinley: Design for Continuous Experimentation](https://mcfunley.com/design-for-continuous-experimentation). NN/g advises against icon-only search on desktop and tablet; only on phones may the field collapse behind the icon, and at a cost. Icons need visible text labels, and hover tooltips are a poor substitute, especially on touch. An icon-only button needs an accessible name (4.1.2, A) that contains any visible label (2.5.3, A). The Etsy figures are accurately reported, but Etsy tested infinite scroll on results pages, not the prominence of a search box, and McKinley said he did not know why it failed; NN/g's 2016 hidden-navigation study is the better support for not tucking the trigger away.
- **Exceptions:** A screen with no meaningful search criteria may omit search (say why in the design notes). On phones the field may collapse behind an icon, accepting the cost.
- **How to apply:** When defining responsive breakpoints, write down what each control becomes; search stays a field or a labelled button and is never moved into an overflow menu, a hamburger or a dropdown. If button text has to go at the narrowest width, keep an accessible name and a tooltip, and prefer a short visible label wherever the longest supported locale fits. Decide this once in the shared toolbar or app header, not per screen.
- **How to check:** Resize through every breakpoint: the search entry stays visible; every icon-only button has an accessible name; a navigation redesign diff does not drop the search entry.

### NAV-04 · What matters goes first, and open

- **Rule:** In a rotating, paged or collapsed set, later positions get far less attention than the first. Put the screen's main job and any required input in the first, open position, or make everything visible at once; never leave something the user must fill in to finish inside a section that starts collapsed.
- **Why:** Almost all banner clicks went to the first slide, and later ones were close to invisible. Carrying the banner data over to tabs and collapsed sections is an inference that research only partly supports.
- **Research:** Partial - [Erik Runyon: Carousel Interaction Stats (July 2013)](https://erikrunyon.com/2013/07/carousel-interaction-stats/); [NN/g: Auto-Forwarding Carousels and Accordions](https://www.nngroup.com/articles/auto-forwarding/); [NN/g: Tabs, Used Right](https://www.nngroup.com/articles/tabs-used-right/). Runyon's July 2013 update, over 3,755,297 visits, found 1.07% click-through and 89.1% on slide 1. It does not carry over to clearly labelled tabs with separate content: put the most-used tab first, but a long tab set is a labelling and grouping matter, not invisibility.
- **Exceptions:** A user-driven set with a visible position indicator lessens the effect (see NAV-15). Clearly labelled tabs follow frequency order; later tabs are not invisible. Reordering an established screen has a relearning cost for trained users (NAV-10).
- **How to apply:** Put the most-used tab first and open. On a detail page, put the task block before reference blocks. A form whose header or options can collapse opens them when a required value has no default (see VAL-05). Do not put important content in later carousel slides; on a landing page, one still hero beats a rotation (see SRF-01).
- **How to check:** Open the screen cold: the first visible, open position holds the main task; no required field starts collapsed; no critical message sits in a later slide or tab.

### NAV-05 · Daily destinations stay visible

- **Rule:** Keep the destinations people use every day permanently visible: in a mobile app a bottom tab bar, on desktop a persistent sidebar or top navigation. Keep hidden menus (hamburger, drawer, overflow) for rarely needed items such as settings, help and legal. By extension, row actions used on most rows stay visible at rest rather than appearing only on hover.
- **Why:** What people do not see, they forget and stop using.
- **Research:** Supported - [NN/g: Hamburger Menus and Hidden Navigation Hurt UX Metrics (2016)](https://www.nngroup.com/articles/hamburger-menus/); [Apple HIG: Tab bars](https://developer.apple.com/design/human-interface-guidelines/tab-bars); [MacRumors: Spotify replaces hamburger menu (2016)](https://www.macrumors.com/2016/05/04/spotify-replaces-hamburger-menu/). Hidden navigation roughly halves discoverability. Spotify reported 9% more clicks overall and 30% more on menu items. Redbooth's figures are the company's own, released alongside a new chat feature (confounded), and the 2015 date was not confirmed. For row actions: hover-only reveal fails on touch and adds interaction cost; an icon that is transparent at rest arguably fails 1.4.11 Non-text Contrast (AA), and keyboard focus must reveal it (2.4.7, AA).
- **Exceptions:** Settings, help and legal items can stay hidden. Do not overcorrect by cramming everything into view (NAV-06, ACT-11).
- **How to apply:** On mobile, give the 3-5 top destinations a labelled tab bar and put the long tail in a drawer or "More" tab. On desktop, keep the main navigation persistent; where it collapses to a drawer below a breakpoint, consider a persistent bar or a favourites shortcut for daily destinations. Show row actions at rest (muted is fine if they reach 3:1) and reveal any hidden ones on keyboard focus. These are app-shell and shared list-style decisions, not per-screen ones.
- **How to check:** At each breakpoint, each daily destination is one tap away. With touch emulation and with keyboard only, every row action can be found. A resting row-action icon measures at least 3:1 against its row.

### NAV-06 · Keep the visible set small - see ACT-11

- **Rule:** The general rule for actions is ACT-11 (few visible actions, the rest in overflow, each offered once). For navigation: keep about five always-visible destinations, with text labels, and put rare items in an overflow menu instead of squeezing them into the visible bar.
- **Why:** An overloaded bar of tiny icons is as unusable as a hidden menu.
- **Research:** Partial - [NN/g: Hamburger Menus and Hidden Navigation (2016)](https://www.nngroup.com/articles/hamburger-menus/); [Apple HIG: Tab bars](https://developer.apple.com/design/human-interface-guidelines/tab-bars). A small visible set is supported for mobile navigation bars (NN/g: four or fewer visible top-level links; Apple: about five or fewer tabs, avoid overflow tabs; Material 3: 3-5 destinations, from prior knowledge). No source sets a "four or five plus one" cap for a desktop header or toolbar; treat it as a heuristic.
- **Exceptions:** A desktop sidebar with titled groups can hold more items; the cap applies to a flat bar.
- **How to apply:** Rank destinations by frequency, show the top five or so with labels, put the rest behind "More" or a drawer, and give a marketing header at most one visually distinct primary action.
- **How to check:** Count the items in each flat navigation bar; more than five needs a reason.

### NAV-07 · Record count and reset beside the chips

- **Rule:** Next to the applied-filter chips, show how many records matched and a control that resets the filters, even when the list has results. Label the reset by what it does (clear everything, or restore defaults), and offer one reset per screen.
- **Why:** The count shows what the filters did, and the reset gives a constant way back.
- **Research:** Partial - [NSW Design System: Filters](https://designsystem.nsw.gov.au/components/filters); [Baymard: How to Design Applied Filters](https://baymard.com/blog/how-to-design-applied-filters); [GOV.UK: Improving accessibility on GOV.UK search (2014)](https://technology.blog.gov.uk/2014/08/14/improving-accessibility-on-gov-uk-search/). Showing the result count and updating it on every filter change is broadly recommended, and a changing count should be announced (4.1.3 Status Messages, AA; GOV.UK put only the count in a live region). "Clear all" beside the chips is common in Baymard's examples, but no guideline or study says the reset must be persistent.
- **Exceptions:** none stated.
- **How to apply:** Put the count at the start of the chip row, update it on every change, and announce only the count through a polite live region. Use proper plural rules per locale (for example ICU plurals: English and Hebrew distinguish one and many, Arabic also has a dual and a few-form). If the reset restores default criteria rather than clearing everything, say so in its label. Do not offer a reset inside the filter panel and another beside the chips with different meanings (NAV-01, STA-02). A card list on phones needs the count too (DAT-05). Build both into the shared list toolbar, not per screen.
- **How to check:** Change a filter: the count updates and a screen reader announces it; plural forms read correctly in every locale; the reset does what its label says; only one reset exists.

### NAV-08 · Return to the exact place after a side trip

- **Rule:** When a side trip ends (a detail page, a wizard, a drill-down, a help panel), return the user to the exact place they left and name it ("Back to step 3 of 4"), with a secondary option to keep going where they are. Keep a list's position (filters, sort, page and ideally scroll) in the URL or history state, so Back restores it and the view can be shared.
- **Why:** Going back to the start or to a generic home loses the user's place. An addressable list position can be restored and linked to.
- **Research:** Supported - [Baymard: 4 Design Patterns That Violate "Back" Button Expectations](https://baymard.com/blog/back-button-expectations); [Baymard: Return Users to the Same Place in the Product List](https://baymard.com/blog/return-same-place); [NN/g: Designing Scroll Behavior - When to Save a User's Place](https://www.nngroup.com/articles/saving-scroll-position/). 59% of sites break at least one Back expectation, 27% for filtering and sorting: users treat each filter state as a view and expect Back to restore it, and losing their list position causes re-finding and abandonment. NN/g recommends restoring scroll position by default. Baymard's implementation note is to use History API state.
- **Exceptions:** After a long gap (hours or days), resetting to the top can help users regain context (NN/g). After a save, a changed list needs fresh data: restore the criteria and position, then reload.
- **How to apply:** Keep list state in the URL query or router history state, handled once by the shared list or search component, not by ad-hoc per-screen storage. Prefer an overlay panel for quick edits so the list stays underneath. Return actions name their destination. Restore scroll after the data has loaded, not before.
- **How to check:** Filter, sort, page and scroll a list; open a record; press Back: the same view returns. Paste the URL into a new tab: the same filters and page load. Return buttons name where they go.

### NAV-09 · Results first, no configuration gate

- **Rule:** Show results right after the user's first query, or as soon as a list opens, using sensible defaults; never put a filter or configuration step before the first results. Advanced criteria come afterwards, beside the results.
- **Why:** A filter screen before any result is a detour from the user's goal.
- **Research:** Partial - [NN/g: Progressive Disclosure](https://www.nngroup.com/articles/progressive-disclosure/); [GOV.UK Publishing Design Guide: Search filter pattern](https://design-guide.publishing.service.gov.uk/patterns/search-filter/); [NN/g: User Intent Affects Filter Design](https://www.nngroup.com/articles/applying-filters/). Deferring advanced criteria is supported, and GOV.UK dropped a separate filter interstitial (around 2021, for accessibility) in favour of filters beside live results - indirect evidence. No study directly compares a filter form first with results first. NN/g notes that an empty results area can be read either as still loading or as zero results, which argues for a visible loading state.
- **Exceptions:** When the data volume does not allow an unfiltered first load (then use default criteria that limit it, such as a recent date range), or when the domain genuinely requires criteria first (state why).
- **How to apply:** Give every required criterion a default so the first load can run without input. Show a loading state until the first response, so an empty area never reads as "no results". Place filters beside the results instead of in front of them, and make sure the first load fires once, not once from the screen and again from the search component.
- **How to check:** Open the list: results appear with no interaction; required criteria have defaults; a loading indicator shows before data arrives; the network log shows one initial request.

### NAV-10 · Order by frequency, disclose the rare progressively

- **Rule:** Before polishing options, reduce how many are shown at once. Put the most-used filters and actions first, show only the one or two most-used filters inline with the rest behind a low-emphasis "More filters" control, group the rare items, and place destructive items last and apart. In an established product with trained users, reorder and group rather than delete, and let users pin their own shortcuts instead of reordering menus automatically.
- **Why:** Frequency-first placement speeds selection, and decision time depends on how likely each option is, not only on how many there are. Progressive disclosure keeps the visible count low.
- **Research:** Partial - [Sears & Shneiderman 1994: Split menus](https://www.cs.umd.edu/~ben/papers/Sears1994Split.pdf); [Findlater & McGrenere, CHI 2004: Static, Adaptive and Adaptable Menus](https://www.cs.ubc.ca/labs/edapt/papers/findlater2004.pdf); [Scheibehenne et al. 2010: choice-overload meta-analysis](https://ideas.repec.org/a/oup/jconrs/v37y2010i3p409-425.html). Frequency ordering is supported. Findlater & McGrenere found static menus faster than adaptive ones, with users preferring menus they arrange themselves - support for stable order plus user-pinned favourites over automatic reordering. Contested: the jam figures are correctly reported, but the 2010 meta-analysis found a near-zero mean choice-overload effect. Keeping destructive items away from frequent ones is standard menu guidance.
- **Exceptions:** Trained users find commands by position, so reordering a familiar menu has a cost; keep positions stable and announce changes. Personalise order and defaults only, never how a record is presented (see COM-02). A criterion applied out of sight must still show as a chip (NAV-02).
- **How to apply:** Rank filters and actions with usage data or research. Order fields and menu items by frequency; collapse the long tail behind a clearly labelled "More filters" control that shows how many hidden filters are active. Remembering last-used filter values as defaults is an option, provided the remembered values show as chips and one reset restores the defaults. Offer favourites or pinning for personal shortcuts. Build the collapse and any memory into the shared filter component, not into individual screens.
- **How to check:** Judgement: the order matches usage data; destructive items are last and separated; an active hidden filter is visible as a chip or count.

### NAV-11 · Group long lists under titles, one concern per group

- **Rule:** Split a long list of fields, settings or options into groups under short titles, each covering one concern. Give a very long settings list a search field at the top.
- **Why:** A flat list of equal rows has to be read line by line, while titled chunks let the eye jump to the right area. A section that pursues two goals weakens both.
- **Research:** Supported - [NN/g: The Layer-Cake Pattern of Scanning Content](https://www.nngroup.com/articles/layer-cake-pattern-scanning/); [W3C: Understanding SC 1.3.1 Info and Relationships](https://w3c.github.io/wcag/understanding/info-and-relationships.html); [W3C: Technique H71 (fieldset and legend)](https://www.w3.org/WAI/WCAG22/Techniques/html/H71). Users scan headings, so grouped, labelled chunks make long content scannable. A visual group must also be exposed programmatically (1.3.1, A: `fieldset` / `legend`, or `role="group"` with `aria-labelledby` pointing at the title), and its heading must describe the topic (2.4.6, AA), so a blank group title is an accessibility defect, not just a style gap. Not confirmed: a source for a search field at the top of a long settings list (common platform practice) or for splitting groups past about six rows (no research basis).
- **Exceptions:** none stated.
- **How to apply:** Give each group a title that names its single concern (identity, amounts, bank details), and split a group that mixes concerns; about six rows per group is only a heuristic. In long settings, add a search that filters or jumps to the matching setting. Provide a grouped-section component in the design system that carries the title and the group semantics, so screens cannot produce an untitled group.
- **How to check:** Every group has a non-empty, descriptive title and is exposed as a group in the accessibility tree; a long settings screen has a working search.

### NAV-12 · A trailing drill-in arrow means "opens another screen"

- **Rule:** Put a trailing drill-in arrow (chevron) on a list row, card or tile only when activating it opens another screen. A row that runs an action in place (delete, log out, toggle) gets no trailing chevron. In right-to-left locales the drill-in chevron is mirrored: it sits at the end (left) edge and points left.
- **Why:** An indicator has to mean one thing every time before users trust it.
- **Research:** Supported - [Apple HIG: Lists and tables](https://developer.apple.com/design/human-interface-guidelines/lists-and-tables); [Material Design: Bidirectionality](https://m2.material.io/go/design-bidirectionality). Material says forward and back arrows and chevrons are mirrored in RTL, while expand / collapse (up / down) chevrons are not.
- **Exceptions:** An arrow showing the direction of a move (transfer arrows between two lists, a "move to" item) is not a drill-in arrow. Up / down chevrons that expand content in place are not drill-in arrows either. Some designers argue that a row opening a confirmation may carry an arrow; this rule follows Apple's guidance and reserves it for rows that open a screen.
- **How to apply:** In the design system, let the list-row or tile component render the chevron from a "navigates" property, positioned with logical (end) placement and a glyph that mirrors in RTL; a tile whose destination is not available yet hides it.
- **How to check:** Activate every row or tile that shows a trailing chevron: each one navigates; none of the action rows shows one. Switch to an RTL locale: the chevron sits at the left edge and points left.

### NAV-13 · Features that need context open in context

- **Rule:** Do not give a feature that only makes sense inside a task its own menu entry or tab. Launch it from the place where it is used, already scoped to that screen or step, and show which context it refers to (for example a chip naming the step and the field).
- **Why:** A separate destination starts from zero and detaches the feature from the task, so the user must first explain where they are and what they need.
- **Research:** Partial - [NN/g: Help and Documentation (Heuristic #10)](https://www.nngroup.com/articles/help-and-documentation/); [NN/g: Onboarding Tutorials vs. Contextual Help](https://www.nngroup.com/articles/onboarding-tutorials/); [NN/g: 10 Usability Heuristics Applied to Complex Applications](https://www.nngroup.com/articles/usability-heuristics-complex-applications/). Help delivered in the context of the task beats out-of-context tutorials, and in complex applications in-line help is more likely to be used. The broader claim, that a context-dependent feature should never get its own menu entry, is consistent with this but untested. Contextual helpers must be keyboard-reachable, and popups must manage focus and return it on close (2.4.3, A; APG dialog pattern).
- **Exceptions:** A feature that also stands on its own (a full help centre, an assistant used across tasks) can have its own entry in addition to the in-context launch.
- **How to apply:** A helper that serves one step or one record (a locator, a picker, a calculator, a help or AI panel) opens from there as a popup or side panel, with the context passed in and shown. A menu entry is for a screen that works on its own.
- **How to check:** No menu item leads to a screen that only works with context passed from another screen. Contextual popups take focus on open, keep it inside, and return it to the launching control on close.

### NAV-14 · One step to the problem records

- **Rule:** Where users go looking for problem cases (negative reviews, failed or overdue items, returns), give them a direct, visible, one-step way to bring those cases to the top: a sort option, a quick-filter chip, or a clickable rating distribution.
- **Why:** Seeing that the worst case is tolerable builds trust.
- **Research:** Partial - [Baymard: User ratings distribution summary](https://baymard.com/blog/user-ratings-distribution-summary); [Baymard: 5 essential filters](https://baymard.com/blog/5-essential-filters). In Baymard's testing 53% of users sought out negative reviews; 90% of those wanting specific ratings tried to filter by clicking the distribution, but only 7% filtered when the rating filter was hidden by default - support for a visible one-step route. A column filter behind a small funnel icon resembles Baymard's hidden-by-default case. Status must not be shown by colour alone (1.4.1, A).
- **Exceptions:** none stated.
- **How to apply:** In commerce, make the rating distribution bars clickable filters and offer a lowest-rated sort. In data lists, keep a visible status column that sorts and filters, and add a visible quick filter for the problem states; do not rely on a hidden column-header funnel alone.
- **How to check:** From the list, a user can surface problem records in one step without opening a menu; the problem state is shown with text or an icon, not colour alone.

### NAV-15 · Paged content shows its position - see DAT-05, FLW-01, SRF-01

Cross-reference only: list position and total belong to DAT-05, step position in a flow to FLW-01, and "nothing moves on its own" to SRF-01 (a swipeable gallery with a 1 / 4 counter works because the user starts the movement).

### NAV-16 · Offer the likely choices before a blank input

- **Rule:** Instead of a blank input (a chat composer, a search box, an empty workspace), offer the two or three most likely next choices as one-click options, and keep free text as a fallback.
- **Why:** It avoids blank-page paralysis; typing becomes the exception (a design judgement, not a measured effect).
- **Research:** Not checked.
- **Exceptions:** none stated. (Inference) A search screen whose defaults already run a useful first query (NAV-09) needs no extra presets.
- **How to apply:** Derive the suggestions from context (the current step, recent or common queries), keep them to two or three, and render them as real buttons. For an empty list, the next steps follow STA-02 and STA-05.
- **How to check:** Judgement: every free-text entry point opens with relevant suggestions, and they are reachable by keyboard.

### NAV-17 · Navigation tiles carry distinct, stable images

- **Rule:** Where navigation is shown as tiles or cards (a launcher, a section overview, menu results in a search), give each one a distinct, stable image or icon, so recognition does not depend on reading the title; siblings that differ only by title get distinguishable images. Keep the image the same for every user and over time.
- **Why:** A stable picture also supports the learned positions that NAV-10 protects.
- **Research:** Not checked.
- **Exceptions:** The image supports the title and never replaces it. Navigation imagery is not personalised per user (compare COM-02). For browsable content tiles (products, media), see LAY-16.
- **How to apply:** Assign tile images or icons in the central navigation configuration, not per screen, and avoid one shared fallback icon for a whole group of siblings.
- **How to check:** In every tile group, no two siblings share an image or icon, and every tile has one.

## Tensions between approaches

- **Fewer visible options versus keeping daily items visible.** Showing fewer choices reduces effort, but hiding daily items behind an icon cuts their use. Frequency decides: daily items visible, rare ones hidden, with a cap of about five that research backs only for mobile navigation bars (NAV-05, NAV-06, ACT-11).
- **Progressive disclosure versus "only the first item is seen".** Putting all but two filters behind "More filters" simplifies the screen, but hidden content is forgotten. Only rarely used criteria may be tucked away, and any criterion applied out of sight must still show as a chip (NAV-02, NAV-10).
- **Carousel data versus tabs.** Banner click data is sometimes extended to tabs; NN/g finds clearly labelled tabs do not suffer that way. NAV-04 keeps "first and open" for collapsed and rotating content and treats tab order as a labelling and frequency matter.
- **Cutting options versus trained users' muscle memory.** Popular Hick's-law advice recommends removing choices, and the jam study usually cited for it is contested. Expert users find commands by position, and Findlater & McGrenere found static menus faster than adaptive ones. In an established product, reorder and group rather than delete, and let users pin shortcuts (NAV-10).
- **Visible label versus narrow screens.** NN/g says an icon needs a visible text label and that tooltips are a weak substitute; at phone width, labels in long locales may not fit. Keep a visible short label wherever it fits and fall back to an accessible name plus tooltip only where it does not (NAV-03).
- **What a drill-in arrow marks.** One view reserves the arrow for rows that open a screen; another says it also fits a row that opens a confirmation. NAV-12 follows the first view and Apple's guidance.
- **Two readings of the same carousel data.** Runyon's first report found 84% of clicks on slide 1; his later, larger sample shows 89.1%. Both support first-position dominance; neither carousel auto-rotated, so neither figure measures the harm of rotation itself (see SRF-01).

## Open questions a team should decide

- Should a criterion left at its default value (such as a default date range) still appear as a chip, so a limited list never looks complete? Baymard's reasoning favours showing it.
- Does the reset clear everything or restore defaults, and where does the single reset live (panel, chip row, empty state)?
- Where does list state live (URL query or history state), and after how long a gap should a returning user start fresh instead?
- On phones: a persistent tab bar for daily destinations, or a drawer plus a favourites shortcut?
- Which filters stay inline and which go behind "More filters", and what usage data decides it?
- Should the product remember last-used filter values as defaults?
- If the product has both a server-side filter and an in-page quick search, how are they named and iconised so they read as different jobs?
- At narrow widths, do icon-only buttons get a short visible label, or an accessible name plus tooltip?
- Are row actions visible at rest, or revealed on hover and focus?
- If contextual help or an assistant is added, does it open scoped to the current screen and step, with likely questions offered first (NAV-13, NAV-16)?
