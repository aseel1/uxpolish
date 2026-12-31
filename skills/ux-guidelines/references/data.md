# Lists, cards, tables & charts

Part of the ux-guidelines skill · rule prefix `DAT` · each rule's Research line says how well published research backs it.

This chapter covers what a list row, compact card, detail view or dashboard shows and in what order, how a list tells people where they are in it, and how summary figures and charts stay honest. It applies to any product where work starts from a list of records, products or items, on the web or on mobile.

## Rules

### DAT-01 · Card fields: what people recognise, the identifier, then the deciding value

- **Rule:** On a compact card or list row (a phone card, a picker row, a recent-activity list), put what people remember the item by (the counterpart, place, product or person name) together with the identifier experienced users search by (order or document number, reference, ID), then the value they decide by (amount, price). Where people pick the item by that value or by its image (a property's price, a listing's photo), that element may take most of the visual weight and the rest shrinks to a short strip of key facts. Drop decorative icons, generic category glyphs, secondary counts and metadata the context already makes obvious, such as the year on dates that are clearly recent. In a dense desktop table that experts search by identifier, keep the identifier column prominent.
- **Research:** Partial
- **Exceptions:** Keep the year, and any other field, wherever records span years or periods and a shortened date could be ambiguous; trim redundant fields, never shorten dates into ambiguity. Lists whose items have no counterpart (budget lines, configuration tables) are outside the rule. Desktop tables used for expert lookup keep the identifier column where users expect it.
- **How to check:** On a phone-width list whose records have a counterpart, each card shows the counterpart name and the identifier at the top and the deciding amount somewhere on the card; no decorative icon repeats on every card; dates keep the year wherever records span years.

### DAT-02 · Same structure on every card

- **Rule:** Give repeated cards an identical internal structure, the same fields in the same positions, so a list of cards can be scanned by position. When a value's meaning is not obvious from the value itself (a date that could be an issue or a due date, two amounts on one card), show its caption on the card and tie caption and value together for assistive technology.
- **Research:** Supported
- **Exceptions:** None stated. A card whose values explain themselves (a person's name and a formatted amount) can skip captions.
- **How to check:** In the running UI, every card in a list shows the same fields in the same slots; values that need a caption have one; a screen reader announces each caption together with its value.

### DAT-03 · Status travels with the record, once

- **Rule:** When a list mixes items in different states that people act on (approved, shipped, cancelled, returned), show the state on every row and every card, not only on the detail page, and give a card one status, the single fact that earns attention, rather than several badges. Show the status as text; colour goes only on exceptions (see CLR-04).
- **Research:** Supported
- **Exceptions:** A list that holds only one state (a pick list that loads only open items) needs no status field. Whether the normal state is labelled at all, and how a status is coloured, belongs to the colour chapter (see CLR-04).
- **How to check:** On a mixed-state list at phone width, each card shows a readable status word (not a code), once; nothing conveys the status by colour alone.

### DAT-04 · Pages for lists people search and come back to

- **Rule:** For lists where people look for a specific item, compare items, return to one they saw, or select many for a bulk action, use numbered pages or a user-triggered load, not auto-appending infinite scroll. Keep continuous scrolling for content people consume and move on from (feeds, recommendations, activity streams). Keep each page stable so an item seen earlier can be found again, and restore the user's place when they come back from a detail view.
- **Research:** Supported
- **Exceptions:** Feeds, recommendations and activity streams nobody needs to re-find.
- **How to check:** A find-type list shows a pager or a load-more button, not loading at the bottom on its own; an un-paged list shows its count; opening a record and going back returns to the same page and position; select-all says what it covers.

### DAT-05 · Position and total, and more only on request

- **Rule:** Always show where the user is in a list and how big it is (a range and a total, such as 1-50 of 2,431, or page 1 of 20). When a list loads more items, let the user trigger it with a button that says how many are showing out of the total, and keep whatever sits below the list (a footer, totals) reachable. In a set browsed one item at a time, show the position and total with previous and next controls.
- **Research:** Supported
- **Exceptions:** None stated.
- **How to check:** Every list view, desktop and phone, shows a count or range, including short results; no list loads at the bottom on its own without showing shown-of-total; a screen reader hears the new count; in a right-to-left locale the range reads in the right order.

### DAT-06 · Key facts first, the full detail one labelled step away

- **Rule:** On a record's or product's view, lead with the three to five facts people actually check, ranked by their questions rather than by database or field order (equal value-over-label tiles work well for a small set), and keep the complete data reachable behind one clearly labelled entry that states how much it holds (for example a full-specifications row with its count of 40), grouped under headed sections with visible row separation, neither removed nor dumped open. Repeat the headline facts inside the full detail rather than moving them out of it.
- **Research:** Supported
- **Exceptions:** Expert repeat users who need the whole record at once, such as in an edit form, keep the full form; never hide fields irreversibly. Anything people must check should not live only in a non-default tab. The sources give no method for choosing the key facts.
- **How to check:** The view's first screen answers the most common questions without scrolling; the full detail is one labelled step away and states its size; the headline facts also appear in the full detail; nothing people must check lives only in a non-default tab.

### DAT-07 · Aggregate answers, with their basis and their exceptions

- **Rule:** When people would otherwise scan many records or work a figure out themselves, give them the aggregate or derived answer (a count, a sum, a balance still owed, a summary verdict such as most buyers find it true to size), keep the records as the drill-down, and place a derived answer next to the field or choice it informs (placement detail: see FRM-07). State the basis beside the figure, how many records and which period (see TOT-11, which owns this), and show the unflattering parts (cancelled, returned, skipped, negative reviews) beside the main figure instead of tidying them away.
- **Research:** Partial
- **Exceptions:** None stated. How a total is formatted, rounded and placed belongs to the totals and numbers chapters; how a bulk-operation result is reported belongs to the feedback chapter.
- **How to check:** Each summary figure, gauge or KPI states its basis in visible text; exceptions present in the data appear beside the total; a reviewer can reproduce the figure from the drill-down.

### DAT-08 · A summary figure can open what makes it up

- **Rule:** Where a summary number, tile or chart element stands for records people may need to check, make it a way into those records (a tile counting open orders opens the order list filtered to open orders). Drill-down is an addition: it never replaces a figure that reads on its own at a glance.
- **Research:** Partial
- **Exceptions:** An at-a-glance figure that nobody needs to verify.
- **How to check:** Each drillable figure can be reached and operated by keyboard, announces where it goes, and opens a list whose filter and count match the figure.

### DAT-09 · Dashboards lead with outcomes that need action

- **Rule:** On a dashboard or summary screen, headline the figures that show what was achieved or what needs doing, as a small set (the sources show about three numbers plus one trend: a heuristic, not a target). List the candidate metrics and cut every one that does not drive a decision or a next action. Where people pass results on to someone else (a manager, a client, an auditor), offer a compact recap they can share, export or print, carrying its period and basis.
- **Research:** Partial
- **Exceptions:** None stated. Analytical dashboards built for exploration follow different rules from operational ones.
- **How to check:** Someone can name the decision or action behind each dashboard figure; each figure shows its period; a status shown in colour also carries text.

### DAT-10 · Choose the chart by what the x-axis is

- **Rule:** Pick the chart type from the data, not taste. Separate categories (payment methods, regions, product lines) go in bars, never joined by a line, each bar labelled with its value. A continuous sequence with many time points (daily balances over a month) goes in a line. For a short series (about a week, or three to six periods: the guide's figure), bars are still fine.
- **Research:** Supported
- **Exceptions:** For a short series bars remain readable (see the rule). A small table of formatted values can replace a category chart.
- **How to check:** Category series are bars with value labels; long time series are lines; each chart has a text alternative; lines and bars meet 3:1 contrast.

### DAT-11 · Honest chart labelling

- **Rule:** Start bar charts at zero and let a line use a tighter value range; on a dense time series, label only a few axis ticks at consistent increments. Where a chart is paired with a headline figure, make them match (the sum for a category breakdown, the latest or hovered value for a trend). Consider drawing periods not reached yet as dashed placeholders rather than gaps (both last points are heuristics, no source). Format value labels, tooltips and headline figures with the product's shared number and currency formatter.
- **Research:** Partial
- **Exceptions:** None stated.
- **How to check:** No bar chart sets an axis minimum above zero; bar series show value labels; labels and tooltips use the shared formatter, with no hand-built currency strings; the headline and the chart agree.

### DAT-12 · Show the current value where it is edited

- **Rule:** Show the current value on the row or collapsed item that edits it (a settings row, a collapsed form section or wizard step), so people can check what is set without opening it. On a form that commits something, keep its subject (what is bought or recorded, for whom, when) visible at the top, even while the form is collapsed. When a required value is still missing, show its caption with a visible not-set state instead of leaving it out.
- **Research:** Supported
- **Exceptions:** None stated.
- **How to check:** Each settings row and collapsed section shows its current value; a missing required value is visible while collapsed; the control that opens a field has an accessible name naming the item.

### DAT-13 · Attributable records

- **Rule:** Prefer specific, attributable information over anonymous stamps: in reviews and testimonials, a named source with a date and specifics; on business records, who created or last changed the record, shown together with when (a full date and time where order matters).
- **Research:** Partial
- **Exceptions:** Who may see user names is a permission and privacy matter: let roles decide who sees the column, and follow privacy rules for reviewer names.
- **How to check:** Lists and detail views that show a change stamp show both the user and the date; reviews show a source and a date.
