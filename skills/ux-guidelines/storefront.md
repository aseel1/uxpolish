# Storefront decisions

## Reconcile claims (COM-23, COM-21, COM-01, COM-31)

Check terms, data, UI, tests, API and hidden copy. Cite both conflicting sources. Fix misleading presentation now. Keep qualifications. Separate new inventions, retained unsupported claims and false success.

| Conflict | Safe correction |
| --- | --- |
| VAT included vs added | Show actual breakdown early. Escalate basis. |
| Applied coupon without benefit | Drop false success and zero rows. Show actual adjustments. |
| Free shipping vs paid method | Suppress unverified promises. Test below, at and above thresholds. |
| Free returns vs fee | Keep verified fee and exceptions. |
| Sale, signup discount, prior price, reviews or scarcity | Suppress unsupported claims everywhere, including relocated promos. Preserve true low stock. |

## Payable (COM-28, COM-32)

Compare same basket before/after in minor units. Preserve tax basis, eligibility and rounding despite conflicting labels. Respect fresh service quotes. For proven local omissions include known selected delivery exactly once in summary, submit, request and receipt. A label alone is insufficient. Show total excluding delivery before choice. Distinguish verified zero from unknown. Show “Price not listed” beside unpriced pickup and in summary. Block unverified charges. Flag unresolved tax or mismatch as release blocker. Requote on changes. Check paid → zero → unknown → paid and stale replies.

## UX vs business (COM-24, COM-12)

| Restriction | Fix | Respect |
| --- | --- | --- |
| Arbitrary size | Require choice before add or buy | Saved choice, deep link, single option |
| Paid Express default | Verified eligible free Standard or explicit choice | Saved choice, service rules |
| Forced account or DOB | Enable supported guest flow, remove needless validation | Auth, age and payload requirements |
| Early offer | Reachable nonblocking signup if supported | Campaign, consent and real submission |

Trace guards and consumers. An unseen backend proves nothing.

## Working journey

- COM-25, COM-27. Compare routes, title, h1, labels, icon names and focus. Keep desktop and mobile navigation, real links, labelled toggle, expanded state, Escape and focus return. Preserve working paths. Trace delegated handlers, search, guide, wishlist and signup. No invented destinations, measurements or interactive aria-hidden spans.
- COM-20, SEL-09. Name options, show non-color state and unavailable text. Check combination stock down to one. Guard quick add. Announce resets. Sync hero, srcset, zoom, thumbnail and alt before size. Use mapped assets or approved fills. Reject stale responses.
- COM-09, COM-16, COM-17. Confirm item, options, price, quantity and next action. Keep cart and checkout paths, thumbnails and independent SKUs. Check blank, negative, zero, excess and rejected quantities. Offer undo with revalidation. Recompute totals.
- COM-31, SEL-10. Preserve real terms links before commitment. Missing terms block release. Start unchecked. Separate required acceptance and optional merchant and partner choices through payload. If bundled, keep optional consent off and flag. No invented policies.
- COM-30, COM-22, COM-18, SAF-09. Align hints and validation. Test bad email, dates, decline and reload. Focus errors. Retain safe input only. Prevent repeats. Reconcile unknown before retry. Require matching acknowledgement for each success. Show the confirmed customer order reference across retries and reloads. If absent, omit it and flag. No payment IDs. Only a saved demo may show a stable “Demo reference”. An unsent demo must say no order was sent. Never log or persist payment secrets.

## Verify once (COM-26, COM-29)

Keep brand tokens and working controls. Group media, price and primary action. Inspect specificity, RTL, focus, contrast, radio and checkbox errors, wrapping and mobile summary before submit. Without runtime trace CSS statically and report limits.

Use authorized mocks at 390×844, 360×800 and 1366×900. Choose alternate colour and size by name. Wait for media, verify currentSrc or fill, stock, price, confirmation, cart and checkout. Switch back and check independent lines. Check overflow (scrollWidth vs clientWidth, both edges and clipped children, 1 px tolerance) before, during and after errors. Fix the source, never mask it. Check guide vs last size, overlays, duplicate nav, keyboard and pointer by observable effects. Recheck fixes.

<!-- GENERATED SECTION RANGES -->
## Section locations

Use Read on references/<file> with both numeric arguments. Confirm the heading before citing.

```text
ID file offset limit evidence · topic
COM-23 commerce.md 222 6 practice · Reconcile contradictory commercial presentation
COM-21 commerce.md 204 6 practice · Require a verified basis for each commercial claim
COM-01 commerce.md 11 7 supported · Show the all-in price first; never reveal a mandatory fee late
COM-31 commerce.md 294 6 practice · Verify offers, terms and separate consent choices
COM-28 commerce.md 267 6 practice · Carry a verified delivery price through to payment
COM-32 commerce.md 303 6 practice · Preserve tax authority while repairing proven fee omissions
COM-24 commerce.md 231 6 practice · Distinguish a frontend restriction from a genuine dependency
COM-12 commerce.md 121 7 supported · Let people buy as guests; offer an account after the order
COM-25 commerce.md 240 6 practice · Check page identity and real control outcomes
COM-27 commerce.md 258 6 practice · Preserve access to existing destinations and actions
COM-20 commerce.md 195 6 practice · Synchronize product media with selected options and confirmed lines
SEL-09 selection.md 91 7 supported · Show an unavailable option in place, marked, rather than removing it
COM-09 commerce.md 91 7 contested · Confirm an add in place; keep upsell rows out of the confirmation
COM-16 commerce.md 159 6 practice · Explain stock and quantity limits and restore rejected edits
COM-17 commerce.md 168 6 practice · Protect totals during recalculation
SEL-10 selection.md 101 7 supported · Never pre-tick a consent or acknowledgement checkbox
COM-30 commerce.md 285 6 practice · Confirm only the outcome the transaction proves
COM-22 commerce.md 213 6 practice · Match instructions and recovery messages to actual behavior
COM-18 commerce.md 177 6 practice · Separate a decline from an unresolved payment
SAF-09 safety.md 151 14 supported · For a reversible action, act at once and offer undo instead of asking
COM-26 commerce.md 249 6 practice · Complete and verify every requested journey surface
COM-29 commerce.md 276 6 practice · Check responsive form states and report verification limits
```
