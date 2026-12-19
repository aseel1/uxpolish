# Commerce & persuasion

Part of the ux-guidelines skill · rule prefix `COM` · each rule's Research line says how well published research backs it.

This chapter covers stores, booking and subscription products: product imagery, honest prices and reference prices, ratings and scarcity, trust signals, landing-page heroes, sign-up timing and guest checkout, plans, paywalls, trials and cancel flows, and gamified retention. Mechanics owned by other chapters are pointed to from the rules: all-in totals and breakdowns (TOT-01, TOT-02, TOT-08, TOT-09), add-to-cart feedback (FBK-06, FBK-07), product facts and fit verdicts (DAT-06, DAT-07), sold-out items (STA-07, WRD-05), checkout fields (FRM-06) and persuasive price formatting (NUM-13).

## Rules

### COM-01 · The all-in price first; no gain from late disclosure

- **Rule:** Show the price people will actually pay, including every mandatory fee, tax or charge already known, from the first place a price appears (list card, map pin, product page), and keep that figure through checkout. A charge that depends on later input (shipping to an address) appears from the step that supplies that input, with its rule visible before it (free over a threshold, from a minimum). Treat any pattern whose gain comes from showing a mandatory amount late as a defect, and possibly a consumer-protection breach, not a win.
- **Why:** Revealing fees late works because people are already too invested to back out. That is manipulation, not informed choice. Unexpected extra costs top the reasons people abandon a checkout, and regulators now require total-price display in some sectors.
- **Research:** Supported - [Baymard: Cart & Checkout Abandonment Rate Statistics][r1] · [Mathur et al.: Dark Patterns at Scale (CSCW 2019)][r2] · [W3C: Understanding SC 3.3.4 Error Prevention (Legal, Financial, Data)](https://www.w3.org/WAI/WCAG22/Understanding/error-prevention-legal-financial-data.html). Baymard's 2025 list puts unexpected extra costs (shipping, tax, fees) first among abandonment reasons, at 40%.
- **Exceptions:** None stated. A value the server assigns only on submit (an order number) is not an amount. An optional extra the user adds is not a mandatory fee, but its price shows before it is added (inference).
- **How to apply:** Compute the displayed and the charged price from one source (TOT-02); include mandatory fees in the first price shown (TOT-01); lead with the total and show nightly or monthly rates as secondary text (TOT-08); make any breakdown add up to the total already shown, with mandatory parts merged or marked as included (TOT-09). Review proposed experiments for gains that come from moving a fee later.
- **How to check:** In the running product, the first price shown for a selection equals the amount on the final pay button for the same selection, and no mandatory fee line appears for the first time at the last step.

### COM-02 · Vary the promotion, never the facts

- **Rule:** You may vary how an item is promoted per audience or per person: which image leads, which benefit is highlighted, what is shown first. Keep the facts identical for everyone who sees the item: price, terms, availability, the label for a given function, status wording. Prefer giving people control over arrangement (favourites, order, saved filters) to guessing for them.
- **Why:** Different people stop on different aspects of the same thing, and per-viewer artwork is one way to reach them. But two people comparing the same item, or a customer and a support agent looking at one order, must see the same facts or they cannot reconcile them (inference). Personalisation the system chooses also depends on the system guessing correctly.
- **Research:** Partial - [NN/g: Maintain Consistency and Adhere to Standards](https://www.nngroup.com/articles/consistency-and-standards/) · [NN/g: Customization vs. Personalization in the User Experience](https://www.nngroup.com/articles/customization-personalization/) · [Netflix: Artwork Personalization at Netflix](https://netflixtechblog.com/artwork-personalization-c589f074ad76). Consistency within a product is a core heuristic, and WCAG 2.2 SC 3.2.4 (AA) asks that components with the same function are identified consistently, while letting labels vary with context if the function stays recognisable.
- **Exceptions:** Language, region, currency and reading direction are localisation, not personalisation. Differences driven by permissions are access, not presentation.
- **How to apply:** Keep the facts in one source that every variant reads; limit experiments and personalisation to imagery, ordering and emphasis; record which variant a person saw so support sees the same screen.
- **How to check:** Branches on user, segment or experiment change only imagery, order or emphasis, never a price, a term, the caption of a field or a status text.

### COM-03 · A still, real hero

- **Rule:** Give a landing, home or overview screen one focal block that stays still and shows real content: a real product with its price, options and main action, a real listing, real figures, rather than only a slogan. Never auto-rotate content the user is expected to read or tap; keep secondary items visible as a row the user scrolls.
- **Why:** Moving content reads as an advert, and it shifts away just as the user reaches for it. A real item on the first screen shows value at once, where a slogan does not.
- **Research:** Supported - [Erik Runyon: Carousel Interaction Stats](https://erikrunyon.com/2013/01/carousel-stats/) · [NN/g: Auto-Forwarding Carousels and Accordions Annoy Users and Reduce Visibility](https://www.nngroup.com/articles/auto-forwarding/) · [W3C: Understanding SC 2.2.2 Pause, Stop, Hide](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html). NN/g found that moving panels read as advertising, take control from users, and hurt users with motor impairments and slow or non-native readers; panels should change only on user request.
- **Exceptions:** A carousel or gallery the user drives, with a position indicator, is fine. In right-to-left layouts its swipe and arrow direction are reversed (not checked against a source).
- **How to apply:** Build the hero component without autoplay (or with autoplay off by default and a pause control), feed it real catalogue data, and put further items in a swipeable row that shows a cut item at its end (MOB-10). The general no-auto-motion rule is SRF-01.
- **How to check:** No timer drives a visible content swap; any auto-advancing or auto-refreshing region has a pause or rate control; the first screen shows a real item with its price and main action.

### COM-04 · Only true persuasion signals; honest ratings

- **Rule:** Show scarcity or urgency only when it is real: an actual stock count, a real deadline, never a fake countdown or an invented low-stock label. A few genuinely sold-out variants can stay visible as a demand signal, paired with reassurance about returns or back-ordering. In ratings, keep mildly critical reviews visible by default and do not chase or display a perfect score built on generic praise.
- **Why:** Honest signals keep trust. Sold-out options act as a popularity cue. A perfect score with generic praise reads as fake, while a specific small flaw makes the praise believable.
- **Research:** Supported - [Spiegel Research Center: How Online Reviews Influence Sales](https://spiegel.medill.northwestern.edu/how-online-reviews-influence-sales/) · [Mathur et al.: Dark Patterns at Scale (CSCW 2019)][r2]. Mathur et al. found fake low-stock messages on 581 of 11K shopping sites and countdown timers on 361, some still valid after expiry, and class both as deceptive, which is why the only-when-true condition matters.
- **Exceptions:** None stated.
- **How to apply:** Drive stock labels and timers from inventory and real end dates on the server, and remove the label when the condition ends. Show the rating distribution and a helpful critical review beside the average, and never filter reviews by score. Keep sold-out variants findable and marked (STA-07), worded with the way forward (WRD-05).
- **How to check:** Every scarcity or countdown text traces to a real stock count or end date in the data; reloading after a deadline does not restart a timer; the default review list includes low-star reviews.

### COM-05 · Proof at the decision point

- **Rule:** When trust is the main hesitation, put the proof beside each action it supports: security cues next to the card fields, a rating or a named person with a reply time next to a contact or booking action, warranty, returns and delivery terms next to add-to-cart and the final call to action. Many landing pages also put proof on the first screen and make the headline a promise that answers the buyer's biggest fear rather than a slogan; those two parts are opinion, so test them rather than assume them.
- **Why:** Doubt is present from the first second and comes back at the moment of the click, so the reassurance has to be where the decision happens.
- **Research:** Partial - [Baymard: Perceived Security of Payment Form](https://baymard.com/blog/perceived-security-of-payment-form) · [NN/g: Trustworthiness in Web Design: 4 Credibility Factors](https://www.nngroup.com/articles/trustworthy-design/). Placing reassurance next to the action is supported for payment: Baymard finds security worries peak at the card step, and cues placed close to the card fields raise perceived security; 19% of users (2025, n=1,026) had abandoned a checkout over distrust of card handling.
- **Exceptions:** Well-known brands need fewer cues (Baymard). Placeholder or invented proof (made-up ratings, stock avatars) is worse than none (COM-04).
- **How to apply:** Make proof a slot in the shared product, checkout and contact components so it sits beside the action on every page; show real figures with their basis (number of reviews, source, date). A one-line reassurance under a paid commit is WRD-08.
- **How to check:** The payment step shows security cues next to the card fields; every rating shown has a review count and a source; no placeholder testimonial or avatar ships.

### COM-06 · Value before sign-up

- **Rule:** Let people browse, try or finish their first task before asking for an account. Ask for sign-up right after a small success, framed as keeping what they already earned (progress, a streak, saved items, an order's tracking), with a plain way to decline (SAF-06). Guest checkout is COM-12.
- **Why:** People commit once they have something to lose, and a request framed as protecting earned progress feels like a benefit rather than a toll.
- **Research:** Supported - [NN/g: Login Walls Stop Users in Their Tracks][r3] · [Duolingo blog: The habit-building research behind your Duolingo streak][r4] · [Lenny's Newsletter: How Duolingo reignited user growth][r5]. NN/g (2014) advises showing value first and deferring account creation to the point of commitment or after the task, and it cites reciprocity; its evidence is qualitative.
- **Exceptions:** Highly personal services (banking, health records) and products whose core value is the account itself may require sign-in first (NN/g).
- **How to apply:** Keep anonymous progress on the device or in a temporary account and carry it over on sign-up; show the prompt after the first success, naming what is kept; let declining keep the person working.
- **How to check:** A new user reaches the first value without creating an account; the sign-up prompt names what is kept and has a plain decline.

### COM-07 · Plans, paywalls and trials

- **Rule:** Keep a plan offer small enough to compare at a glance: one plan with a billing-period switch when the period is the only real choice, about three when the alternatives genuinely differ. Avoid a large tier grid or a comparison table when one offer will do; treat about three as a heuristic, not a limit. Before a trial turns into a paid plan, state the charge date and amount up front, and send a reminder before charging.
- **Why:** Comparing plans is work done before any value. A small set can be compared at a glance. A reminder before billing keeps a trial from feeling like a trap.
- **Research:** Partial - [Scheibehenne, Greifeneder & Todd: Can There Ever Be Too Many Options? (JCR 2010)](https://academic.oup.com/jcr/article/37/3/409/1827427) · [Iyengar & Lepper: When Choice Is Demotivating (JPSP 2000)](https://faculty.washington.edu/jdb/345/345%20Articles/Iyengar%20%26%20Lepper%20(2000).pdf). Choice overload as a general law is contested: Scheibehenne et al.'s meta-analysis (50 experiments, N=5,036) found a mean effect of virtually zero with high variance.
- **Exceptions:** None stated. Business products whose buyers genuinely compare features may need a comparison table, ideally one link away from the plan cards (inference).
- **How to apply:** Show each plan's price as it is billed (the yearly total, not only a per-week figure; TOT-08); claim a saving only from real figures (COM-11); add a no-charge-today line only when it is true (WRD-08); give the decline a plain, real button (SAF-06). Make the reminder a system feature: a scheduled message with the date, the amount and a working cancel link.
- **How to check:** The paywall shows one plan with a period switch or about three plans; the trial screen names the charge date and amount; a reminder with a cancel link is scheduled before the first charge.

### COM-08 · The image is the product

- **Rule:** On a listing or product page, treat the main image as the product itself: give it most of the card, lay secondary controls (badge, favourite, carousel dots) over it, and provide enough resolution and zoom on the product page. For rooms and spaces, a practitioner's rule of thumb is to shoot from a corner showing two walls, at about chest height, facing the light.
- **Why:** Buyers decide on what they see before they read.
- **Research:** Supported - [Baymard: 25% of E-Commerce Sites Don't Have Product Images with Sufficient Resolution or Level of Zoom](https://baymard.com/blog/ensure-sufficient-image-resolution-and-zoom) · [First Round Review: How Design Thinking Transformed Airbnb](https://review.firstround.com/how-design-thinking-transformed-airbnb-from-failing-startup-to-billion-dollar-business/). Baymard (2020) found 56% of users start a product page by exploring the images, and poor images hurt trust, which supports giving the image most of the card.
- **Exceptions:** None stated. Items chosen by specification rather than looks (parts, cables) may lead with their key facts instead (DAT-06; inference).
- **How to apply:** Set an image ratio and a minimum resolution in the shared product card and gallery; give overlaid controls a scrim or backing so they stay legible on any photo (CLR-12) and a full touch target (MOB-02); describe the product in alt text.
- **How to check:** Product images meet the minimum resolution and offer zoom; overlaid controls stay readable on the brightest image (PRC-05) and have accessible names.

### COM-09 · Confirm an add in place, without upsell inside

- **Rule:** After add-to-cart, confirm in place with a persistent, non-modal confirmation that shows only the item just added and the way on (view cart, checkout, keep shopping). Do not put related-item or complete-the-set rows inside it; offer related items on the page or after checkout, clearly apart from the cart. The in-place mechanics are FBK-06 and FBK-07.
- **Why:** The source its surrounding claims lean on argues the opposite: promotions inside the confirmation are mistaken for cart contents or ignored, and the confirmation's job is to show what the action did.
- **Research:** Contested - [NN/g: Adding an Item to a Shopping Cart: Provide Clear, Persistent Feedback](https://www.nngroup.com/articles/cart-feedback/) (Laubheimer, 2018). The article recommends a persistent, non-modal confirmation that shows only the item just added; upsell rows in it get mistaken for cart items or ignored.
- **Exceptions:** A required accessory the item cannot work without (a charger that is not included) may be mentioned as information, not as a sales row (inference).
- **How to apply:** Build the add-to-cart confirmation once (a mini-cart or slide-in panel) and keep cross-sell out of it; place recommendations on the product page or the order confirmation.
- **How to check:** The confirmation after an add shows the added item, the updated count or total, and the next actions, and nothing else.

### COM-10 · Gamified comparison and lapse penalties

- **Rule:** Do not rank newcomers against people with years of history, such as global all-time leaderboards; small cohorts of similar users that reset periodically are a different case. Build forgiveness into any rule that punishes a lapse (for example one automatic free skip per period) and show the allowance remaining.
- **Why:** Ranking a beginner against people with years of history demotivates, and one busy day should not wipe out a month of effort.
- **Research:** Partial - [Duolingo blog: The habit-building research behind your Duolingo streak][r4] · [Lenny's Newsletter: How Duolingo reignited user growth][r5]. Forgiveness holds: Duolingo reports that letting learners equip up to two Streak Freezes raised the daily share of active learners by 0.38%, without more days off, and links this to research showing that some slack in a goal motivates more than a rigid rule.
- **Exceptions:** None stated. Products where users opt into competition (games, sport) may rank them openly (inference).
- **How to apply:** Show progress against the person's own history first; if you compare people, use small, similar, periodically reset cohorts; show the remaining allowance beside the streak (the remaining-allowance point of TOT-03).
- **How to check:** There is no default global all-time ranking, and any streak or lapse rule shows its forgiveness allowance and how much is left.

### COM-11 · Honest reference prices

- **Rule:** Show a was-price, a struck-through price or a saving claim only when the reference is a real price the item was sold at (in the EU, the lowest price in at least the previous 30 days). State the difference as a figure (the amount saved) rather than leaving people to subtract, and add one small line that names the basis (lowest price in the last 30 days, the monthly price times twelve). The general rule for reference values beside an amount is TOT-07.
- **Why:** People cannot judge an isolated price and go elsewhere to find a comparison, so a reference helps them decide. Inflated anchors still work on people, which is exactly why they are abused and regulated, and a fake one destroys trust once noticed.
- **Research:** Supported - [NN/g: Choosing Chart Types: Consider Context](https://www.nngroup.com/articles/choosing-chart-types/) · [EUR-Lex: Directive 98/6/EC consolidated (Article 6a)](https://eur-lex.europa.eu/eli/dir/1998/6/2022-05-28/eng) · [EconBiz: Urbany, Bearden & Weilbaker (1988)](https://econbiz.de/Record/the-effect-of-plausible-and-exaggerated-reference-prices-on-consumer-perceptions-and-price-search-urbany-joel/10001063707). Urbany et al. is JCR 15(1):95-110.
- **Exceptions:** An item with no meaningful prior price does not get an invented one.
- **How to apply:** Store price history and compute the reference from it on the server; never derive a was-price as a factor of the current price. Give the struck-through price an accessible label that says it is the previous price, since strike-through alone is usually not announced. Render both prices through the formatter (NUM-07).
- **How to check:** Every reference price traces to a stored historical price, or to a stated computation from real prices; no was-price is a constant or a multiple of the current price; a screen reader announces both prices with their roles.

### COM-12 · Guest checkout by default

- **Rule:** Do not put an account wall in front of a purchase or a booking. Make continuing as a guest the primary path and signing in a secondary one, ask only for what the order needs (FRM-06), and offer to create an account after the order, prefilled from it. Say plainly that no account is needed, and state in one line what signing in gives.
- **Why:** A detour before the task turns into abandonment: forgotten credentials, duplicate accounts and password-reset detours lose people who came to finish one purchase.
- **Research:** Supported for guest checkout (FLW-05, which owns the wider no-unneeded-gate rule, rates that rule partial for its other parts) - [Jared Spool: The $300 Million Button (2009)](https://articles.centercentre.com/three_hund_million_button/) · [NN/g: Login Walls Stop Users in Their Tracks][r3] · [Baymard: Cart Abandonment Rate statistics][r1]. Spool's figures are accurate as quoted: 45% duplicate registrations, about 160,000 password requests a day, 75% of requesters never bought, then +45% purchasing customers, +$15M in the first month and +$300M in the first year.
- **Exceptions:** Products where the account is the service, purchases that legally require identity checks (inference), and NN/g's highly personal services (COM-06).
- **How to apply:** Collect only what fulfilment needs (an e-mail for the receipt, the delivery address); keep the guest order so a post-order sign-up can attach it; keep sign-in one tap away for returning customers. Give the guest path the primary style (ACT-10) and the reassurance line beside it (WRD-08).
- **How to check:** A first-time buyer can complete an order without creating an account; the guest path is the visually primary option; the account offer comes after the order and keeps that order.

### COM-13 · Leaving as easy as joining

- **Rule:** Make cancelling a subscription or membership as short and as visible as signing up: the same number of steps or fewer, reachable where the subscription is managed, with neutral labels for keeping and cancelling on buttons of equal weight, at most one retention offer or confirmation, and no loop back. State what happens on cancel: until when access lasts, and whether a refund applies.
- **Why:** Asymmetric flows, one tap in and many clicks out, trap users and erode trust. Each extra screen works against the person's stated intent, and a guilt-framed decline pressures rather than informs.
- **Research:** Supported - [FTC: Historic $2.5 Billion Settlement Against Amazon](https://www.ftc.gov/news-events/news/press-releases/2025/09/ftc-secures-historic-25-billion-settlement-against-amazon) · [Deceptive Patterns: cancellation dark patterns](https://www.deceptive.design/articles/dark-patterns-in-subscription-service-cancellation-processes) · [Fenwick: Eighth Circuit vacates FTC's click-to-cancel rule](https://www.fenwick.com/insights/publications/eighth-circuit-vacates-ftcs-click-to-cancel-rule). The FTC's June 2023 complaint described the cancel flow as four pages, six clicks and fifteen options, so four pages rather than six screens.
- **Exceptions:** None stated. A single retention offer shown once is acceptable when declining it takes one plain click (inference from the ask-at-most-once rule, SAF-05).
- **How to apply:** Put cancel beside the plan details in account settings, with the same visual weight as changing plan; build it from the shared confirmation component with outcome labels (SAF-02) and one step; send a confirmation of the cancellation with the end date. The general exit rules are SAF-06 and ACT-03, equal-weight choices ACT-15, and the wording WRD-01.
- **How to check:** Count the steps to subscribe and to cancel: cancelling takes no more. The cancel entry is visible on the subscription page without searching help; its labels are neutral; no more than one interstitial stands before the cancellation completes; a confirmation with the end date is sent.

[r1]: https://baymard.com/lists/cart-abandonment-rate
[r2]: https://webtransparency.cs.princeton.edu/dark-patterns/
[r3]: https://www.nngroup.com/articles/login-walls/
[r4]: https://blog.duolingo.com/how-duolingo-streak-builds-habit/
[r5]: https://www.lennysnewsletter.com/p/how-duolingo-reignited-user-growth
