# Validation & error recovery

Part of the ux-guidelines skill · rule prefix `VAL` · each rule's Research line says how well published research backs it.

This chapter covers when a field is checked, where and how an error shows, how it clears, how errors are worded, how to prevent them in the first place, and what the user gets back after a failed save or submit. Most of these rules are best implemented once, in the shared form, field and dialog components, so every screen behaves the same way.

## Summary

| ID | Rule | Research |
| --- | --- | --- |
| VAL-01 | Show a field error at the field, in text, and let it wait | partial |
| VAL-02 | Show errors on leaving or submit; clear them the moment they are fixed | supported |
| VAL-03 | After a failed save keep every value, restore the buttons, say why | supported |
| VAL-04 | After a blocked submit, take the user to the first problem | supported |
| VAL-05 | Never hide a required or consequential choice inside a closed control | partial |
| VAL-06 | Word an error as what is wrong, what to do and where | supported |
| VAL-07 | Keep non-blocking warnings apart from blocking errors; red stays for errors | partial |
| VAL-08 | Pair error colour with an icon and visible text, from one shared style | supported |
| VAL-09 | Keep error text calm: no capitals, enlarged type or exclamation marks | partial |
| VAL-10 | Run check-digit validation only once the number is complete or left | supported |
| VAL-11 | Show a failure on the failed item, which stays visible and retryable | partial |
| VAL-12 | Test a new field's label and its effect on neighbouring fields | partial |
| VAL-13 | Decide success marks once for all forms, only for non-obvious fields | partial |

## Rules

### VAL-01 · The error lives on the field

- **Rule:** Show a field-level error at the field that caused it, as text plus a visual cue, and let it wait there: while the user moves between fields, do not pull focus back to a field that turned red, and do not block work on other fields. Do not also answer an input fault with a modal dialog. After a blocked submit, moving the user to the problem is VAL-04; on long forms an error summary at the top that links to each field complements the inline errors and never replaces them.
- **Why:** An error beside its cause is found at once and says exactly which field to fix. A waiting error lets people finish the next field first and come back.
- **Research:** Partial - [NN/g: 10 Design Guidelines for Reporting Errors in Forms](https://www.nngroup.com/articles/errors-forms-design-guidelines/); [NN/g: Error-Message Guidelines](https://www.nngroup.com/articles/error-message-guidelines/); [Microsoft: Error Messages](https://learn.microsoft.com/en-us/windows/win32/uxguide/mess-error). Errors next to the field, and no modal for an input fault, are well supported; modals are kept for serious blocking errors. A general ban on moving focus is not supported: after a blocked submit, the W3C WAI forms tutorial moves focus to the first invalid field and GOV.UK to an error summary - hence the limit to the filling phase. Research does not support banning summaries either: NN/g only warns against a summary used alone, GOV.UK requires one together with inline errors, and for long forms the record favours summary plus inline. WCAG 3.3.1 (A) requires the error to be described in text, so a red outline alone, or a message that appears only while the field has focus or on hover, does not meet it. The Uber attribution could not be verified.
- **Exceptions:** A check with no single field to mark (a cross-field total that does not balance, an empty selection list, a missing configuration) goes to the error summary or to a dialog that names the fix (VAL-06).
- **How to apply:** Make the shared field component render its error message as persistent text under the field, linked with aria-describedby and flagged with aria-invalid. Keep dialogs for business-rule refusals and server failures, and never fire one for a fault a field already shows. For long forms and multi-section pages, add an error summary component that lists each problem as a link to its field.
- **How to check:** Submit a form with one invalid field: the message is visible at the field without hovering or focusing it, and no modal appears for it. Leave a field invalid and move on: focus is not pulled back. On a long form, each summary link moves focus to its field.

### VAL-02 · Show late, clear early

- **Rule:** Do not mark a field invalid while it is being typed for the first time. Check it when focus leaves it, and check every field again on submit. Once a field shows an error, re-check it on each change and clear the error the moment the value becomes valid. An empty required field that the user merely tabbed through is not an error until submit.
- **Why:** A half-typed value always fails, so an early error is noise that reads as scolding; leaving the field is the first moment the value can be called finished. Clearing on the fixing keystroke confirms the fix without another blur or submit.
- **Research:** Supported - [Baymard: Usability Testing of Inline Form Validation](https://baymard.com/blog/inline-form-validation); [A List Apart: Inline Validation in Web Forms (Wroblewski)](https://alistapart.com/article/inline-validation-in-web-forms/); [NN/g: Hostile Patterns in Error Messages](https://www.nngroup.com/articles/hostile-error-messages/). Baymard (2024): no validation while first typing, most fields checked on blur, the error removed on the fixing keystroke. Wroblewski and Etre (2009, 22 users): validation on blur was fastest and premature validation worst. NN/g (2023) notes that leaving a field empty is not necessarily a mistake. A stricter, credible alternative is GOV.UK's, which validates only on submit, not on blur. Errors that appear without a focus change should be announced (WCAG 4.1.3).
- **Exceptions:** Per-keystroke masking, digit restriction and grouping are formatting, not error display, and may run while typing. Fixed-length values may be checked as soon as they reach full length (VAL-10).
- **How to apply:** Put the timing in the shared form layer or field component (many form libraries offer validate-on-blur plus revalidate-on-change once a field is invalid). Watch two common traps: a text field that commits its value on every keystroke while validation runs on every value change (errors appear mid-typing), and a component that resets its validity on focus (the error disappears before anything is fixed). Never run validation when a form opens.
- **How to check:** Open a fresh form: no errors show. Type a partial value: no error until you leave the field. Fix an invalid field: the error clears on the fixing keystroke. Focus an invalid field without changing it: the error stays.

### VAL-03 · A failed save loses nothing

- **Rule:** When a save or submit fails (a server-side validation, a network error, a declined payment), keep every value the user entered in place, return the buttons to their normal state, and show one message that says why it failed and what to do - persistently, at the field, near the action or in a dialog, never as a toast that vanishes. The user fixes and retries without retyping.
- **Why:** Retyping is costly; preserved content turns a failure into a quick retry. A button that returns to normal, with a reason beside it, lets the user act at once instead of guessing why nothing happened.
- **Research:** Supported - [GOV.UK: Error message](https://design-system.service.gov.uk/components/error-message/); [NN/g: Error-Message Guidelines](https://www.nngroup.com/articles/error-message-guidelines/); [W3C: Understanding SC 3.3.7 Redundant Entry](https://www.w3.org/WAI/WCAG22/Understanding/redundant-entry.html). Do not clear fields when showing errors; preserve input so it can be corrected. For financial and legal submissions, WCAG 3.3.4 (AA) relies on the user being able to check and correct, which depends on keeping the input. Transient messages are a poor fit for errors (see VAL-11).
- **Exceptions:** Fields that security rules require you to clear (a password, a card security code) may be cleared, with the message saying so.
- **How to apply:** Handle failure once in the shared submit flow: on failure, do not reset the form, close the panel or dialog, clear a list or navigate away; re-enable the buttons in a finally block (ACT-05). Make sure a save function signals failure (it throws or returns an error) rather than resolving as if it succeeded, or the shared flow will close the form. Show the server's message through one channel only, so the same error does not appear twice. Protect unsaved work with a leave-page warning.
- **How to check:** Force a server error on submit: every value remains, the buttons are enabled again, exactly one message explains the failure, and the screen does not close or navigate.

### VAL-04 · Take the user to the problem

- **Rule:** After a submit, Next or Save is blocked, bring the user to the first thing to fix: move focus to the first invalid field (scrolling it into view and expanding any collapsed section or step that holds it), or to an error summary that links to each field. When a dialog explains the block, make the action that leads to the fix its primary button (*Go to payment details*, *Try again*) rather than offering only OK.
- **Why:** The user lands where action is needed instead of hunting for a red outline, and the recovery path becomes the obvious next press after the mistake.
- **Research:** Supported - [W3C WAI: Forms tutorial, User Notifications](https://www.w3.org/WAI/tutorials/forms/notifications/); [W3C: Understanding SC 3.3.1 Error Identification](https://www.w3.org/WAI/WCAG22/Understanding/error-identification.html); [GOV.UK: Error summary](https://design-system.service.gov.uk/components/error-summary/). WAI moves focus to the first input in error after a failed submit; WCAG lists jump-to-error (G139) as an advisory technique; GOV.UK reaches the same goal by focusing a linked summary. The primary Try again part has research support only in the general advice to suggest a way forward. A field inside a collapsed or unrendered section must be rendered before it can take focus, and the error should be announced (a live region, or aria-describedby on the focused field).
- **Exceptions:** A problem the user cannot fix on this screen (a setting only an administrator can change) has no field to go to; the message names where the fix lives instead (VAL-06).
- **How to apply:** Build the focus move into the shared form, stepper and panel components, not into individual screens: on a blocked submit, expand the section or step that holds the first error, render it, then focus the field. Give the validation dialog component an optional primary action that opens the step or section to fix.
- **How to check:** Submit an incomplete form using only the keyboard: focus lands on the first invalid field or on the error summary, collapsed sections holding errors open, and a screen reader announces the error.

### VAL-05 · Do not hide a required choice in a closed control

- **Rule:** Keep required and consequential choices in the natural reading path before the primary action, not inside a closed control. Show a small, fixed option set as visible options (SEL-03), keep required fields out of collapsed sections, and keep a consequential default visible or repeat it before commit (SEL-01).
- **Why:** An error discovered only after pressing the main button, or a default submitted without being looked at, is avoidable when the choice is in view. Users miss a closed control even right beside the primary button.
- **Research:** Partial - [Baymard: Drop-Down Usability](https://baymard.com/blog/drop-down-usability); [Baymard: Address Line 2](https://baymard.com/blog/address-line-2); [NN/g: Error-Message Guidelines](https://www.nngroup.com/articles/error-message-guidelines/). Preventing an error beats reporting it, and hidden options give poor information scent (Baymard: drop-downs with few options force opening; radio buttons suit small sets). Baymard's Address Line 2 study supports collapsing only fields most users do not need. Required status should be conveyed beforehand, and not by colour alone (WCAG 3.3.2, 1.4.1).
- **Exceptions:** Collapsing optional fields that most users do not need is fine. A defaulted value is not exempt: users submit a preselected value they never looked at, so a consequential default stays visible or is shown again before commit.
- **How to apply:** If a design collapses a section that holds required fields (a document header, an address block), open it when the form loads incomplete and summarise its values in the collapsed header once filled (NAV-04, FLW-09). Mark required fields before submit (FRM-02).
- **How to check:** Load an incomplete form: every required field is visible without opening anything, and consequential defaults are visible on the commit or review screen.

### VAL-06 · Say what is wrong, what to do, and where

- **Rule:** Word an error as an instruction: what is wrong, what to do and where to do it (*Enter an email address in the format name@example.com*, *Choose a size*), rather than a bare verdict such as Invalid, Wrong or a generic Required. Mention what is already fine only when that helps the user find the problem.
- **Why:** A bare wrong or invalid makes people guess again blindly; pointing at the problem guides the correction, and an instruction tells the user how to recover.
- **Research:** Supported - [GOV.UK: Error message](https://design-system.service.gov.uk/components/error-message/); [NN/g: 10 Design Guidelines for Reporting Errors in Forms](https://www.nngroup.com/articles/errors-forms-design-guidelines/); [W3C: Understanding SC 3.3.3 Error Suggestion](https://www.w3.org/WAI/WCAG22/Understanding/error-suggestion.html). Say what went wrong and how to fix it, use an instruction for an empty field, and avoid invalid and generic required wording; WCAG 3.3.3 (AA) requires a known correction to be suggested. In RTL text, isolate embedded left-to-right values (IDs, email addresses, Latin names) (WRD-10).
- **Exceptions:** none stated.
- **How to apply:** Replace the component library's default validation messages, which are usually generic verdicts, once at the design-system level with instruction-style text for each rule type, and let field-specific messages name the field. In gendered languages use a neutral form; in Hebrew, יש ל plus an infinitive addresses everyone (WRD-02). Keep each message to one sentence so translations still fit the space. For a problem fixed elsewhere, name the screen or setting where the fix lives.
- **How to check:** Read every error message: each one contains an action and, where one exists, the field, step or screen. Search the strings for bare verdicts (invalid, wrong, error, required) used alone.

### VAL-07 · Warnings are not errors

- **Rule:** Keep an expected, recoverable issue that the user may continue past (a soft limit, missing optional data, an unusual but allowed value, a possible duplicate) visibly apart from a blocking error: a warning treatment (amber, a warning icon and wording) that lets the flow continue, versus the error treatment (red, an error icon) that blocks. Keep red for blocking errors and destructive actions, and never soften a real blocking error into a warning look.
- **Why:** Matching the signal to the severity tells the user whether they must act.
- **Research:** Partial - [NN/g: 10 Design Guidelines for Reporting Errors in Forms](https://www.nngroup.com/articles/errors-forms-design-guidelines/); [NN/g: Indicators, Validations, and Notifications](https://www.nngroup.com/articles/indicators-validations-notifications/); [Microsoft: Error Messages](https://learn.microsoft.com/en-us/windows/win32/uxguide/mess-error). Red for errors, orange or yellow for warnings, and intrusiveness matched to severity are supported. No research was found for the claim that amber keeps people going. Microsoft warns against using warning icons for errors, which supports keeping invalid fields red. Amber must not be the only cue (WCAG 1.4.1), and amber on white often fails contrast (1.4.11, 1.4.3).
- **Exceptions:** An invalid field always uses the error treatment; there is no amber state for a field that blocks submission.
- **How to apply:** Give the design system a warning colour token and a warning banner or inline-message component with an icon and text, passing contrast in every theme. For a non-blocking check, either inform and continue, or ask whether to continue with outcome-labelled buttons (ACT-07); for a blocking check, show the error and stop.
- **How to check:** A soft check never blocks once the user chooses to continue. Warning messages carry an icon or word as well as colour and pass contrast in every theme. No blocking error is styled amber.

### VAL-08 · Colour plus icon plus text, from the shared styling

- **Rule:** Show an invalid field with the error colour together with an icon and a text message that is visible without hover or focus - never colour alone and never a neutral grey. Apply the same treatment everywhere, including inside data-grid cells, from one shared style and one error colour; extra cues at the field (a tinted label, the message directly beneath) are added consistently for every form, not per screen.
- **Why:** Coordinated cues at the point of the problem make the error unmistakable and local.
- **Research:** Supported - [W3C: Understanding SC 1.4.1 Use of Color](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html); [NN/g: 10 Design Guidelines for Reporting Errors in Forms](https://www.nngroup.com/articles/errors-forms-design-guidelines/); [NN/g: Error-Message Guidelines](https://www.nngroup.com/articles/error-message-guidelines/). This is a WCAG Level A matter: failure F81 (error fields identified by colour only) fails 1.4.1, and 3.3.1 requires a text description. NN/g recommends icons and warns against tooltip-only errors. The red needs 3:1 contrast against its background (1.4.11). Icons at the field's end edge should use logical (inline-end) positioning so they mirror in RTL.
- **Exceptions:** none stated.
- **How to apply:** Define one error colour token and one invalid-field treatment in the design system, and let the field component render the icon and message. Check data-grid cells separately: some grid libraries hide the invalid icon or show the message only on hover, which leaves a broken cell signalled by colour alone. Set aria-invalid and link the message with aria-describedby.
- **How to check:** Take a greyscale screenshot of a form with errors: each error is still identifiable. The message is visible without focusing the field. Fields and grid cells use the same red. aria-invalid is set on invalid fields.

### VAL-09 · Calm error text

- **Rule:** Let colour and the icon carry severity. Write error text in sentence case at the normal size, without all capitals, enlarged type or exclamation marks, and without stacking severity words in front of the message.
- **Why:** Piling capitals, bold and a bigger size onto an error makes the form shout and slows reading.
- **Research:** Partial - [Microsoft: Error Messages](https://learn.microsoft.com/en-us/windows/win32/uxguide/mess-error); [NN/g: Hostile Patterns in Error Messages](https://www.nngroup.com/articles/hostile-error-messages/); [NN/g: Error-Message Guidelines](https://www.nngroup.com/articles/error-message-guidelines/). No exclamation marks or all caps (they read as shouting), no stacked severity words, and the icon conveys severity: supported by Microsoft and by GOV.UK's plain tone. Hebrew and Arabic have no capitals, so the caps clause matters for Latin-script locales.
- **Exceptions:** none stated.
- **How to apply:** Style error messages once, globally, so screens cannot enlarge or restyle them. Ban exclamation marks and uppercase transforms on error text in the content guidelines. In a dialog already titled with a severity word, do not open the body with the same word (WRD-07).
- **How to check:** No error string contains an exclamation mark or markup; no style applies an uppercase transform or an enlarged size to error text.

### VAL-10 · Check digits wait for the whole number

- **Rule:** For a number verified by a check digit (a payment card, a national ID, an IBAN or other bank account number), run the checksum only when the full length has been entered or the field is left; restricting input to digits, masking and grouping may run on every keystroke. If legitimate numbers might fail your check (rules that vary by issuer or bank), warn and let the user continue rather than block.
- **Why:** A partial number cannot be judged invalid, because the last digit completes the checksum.
- **Research:** Supported - [Baymard: Usability Testing of Inline Form Validation](https://baymard.com/blog/inline-form-validation); [W3C WAI: Forms tutorial, User Notifications](https://www.w3.org/WAI/tutorials/forms/notifications/); [A List Apart: Inline Validation in Web Forms](https://alistapart.com/article/inline-validation-in-web-forms/). Fixed-length fields may be validated once they reach full length, otherwise on blur; format checks run on focus change, not while typing. Some national IDs allow shorter values padded with zeros (the Israeli ID is nine digits with a weighted check digit, and shorter IDs are left-padded), so full length must allow for padding; bank-account check rules differ by bank (general knowledge, not verified).
- **Exceptions:** none stated.
- **How to apply:** Implement each checksum once in a shared helper. Pad to the full length before computing where the format allows shorter values. Keep numbers that can start with zero as strings, never as numeric fields that drop the zeros. Never attach a checksum to a field that validates on every keystroke.
- **How to check:** Type a valid number digit by digit: no error appears before the last digit. Leading zeros survive saving. A number that fails a soft check can still be submitted after a warning.

### VAL-11 · The failed item stays findable

- **Rule:** When an action on one item fails (sending a message, saving a row, flipping a toggle), show the failure on or beside that item - still visible and identifiable, with the error cue and an inline retry - rather than only in a detached message that disappears. If the item was updated optimistically, mark it failed or roll it back when the server refuses. For money and other irreversible actions, never show the item as done before the server confirms.
- **Why:** The error appears where the user's attention already is, and recovery is one action away.
- **Research:** Partial - [NN/g: Indicators, Validations, and Notifications](https://www.nngroup.com/articles/indicators-validations-notifications/); [Microsoft: Error Messages](https://learn.microsoft.com/en-us/windows/win32/uxguide/mess-error); [W3C: Understanding SC 3.3.1 Error Identification](https://www.w3.org/WAI/WCAG22/Understanding/error-identification.html). Contextual errors and avoiding transient messages for errors are supported, and WCAG 3.3.1 requires the item in error to be identified. No study was found on an in-list failed-item state with retry; that part rests on platform convention. Not presuming success for financial submissions fits WCAG 3.3.4.
- **Exceptions:** Money documents, payments and server-numbered records are never shown as completed before the server answers; the optimistic pattern is for low-risk actions only (ACT-05).
- **How to apply:** Give the shared list and grid components pending, failed and retry states for rows, so screens do not invent their own. Show the failure once: the item's own state, plus at most one message. When the screen itself refuses an item before calling the server, name that item in the message.
- **How to check:** Simulate a failure on a row action: the row stays, is marked failed and offers a retry. For a payment or money record, nothing is shown as done before the server confirms.

### VAL-12 · Fields that share a domain

- **Rule:** When adding a field, test its label for a second reading, consider how a wrong answer in it could change what users enter in the neighbouring fields, and question whether an optional field is needed at all (FRM-06). Where two fields of the same kind sit near each other (company and bank, payer and account holder, billing and shipping), label them so they cannot be confused.
- **Why:** A misread label sends users the wrong way: an optional billing-address field read as the bank's address made payments fail.
- **Research:** Partial - [Baymard: Address Line 2](https://baymard.com/blog/address-line-2); [Econsultancy: Expedia on how one extra data field can cost $12m](https://econsultancy.com/expedia-on-how-one-extra-data-field-can-cost-12m/). Baymard found that users fill fields by position, misread labels, and that an adjacent field made them doubt and change an earlier entry - direct evidence of one field priming another. The Expedia story is a self-reported account by Expedia's Joe Megibow (around 2010, about $12M a year): an anecdote with a known source, not a controlled study. The Econsultancy page could not be re-read, so its details are unverified.
- **Exceptions:** none stated.
- **How to apply:** Watch real users fill new forms and note every misread label; a quick label-comprehension test catches most second readings. Any advice on field order is an inference; the evidence is about labels and optional fields.
- **How to check:** Judgement, from usability sessions: no field is routinely filled with data meant for its neighbour.

### VAL-13 · Decide success marks once, for every form

- **Rule:** A small success mark at the end edge of a correctly completed field is optional. Decide it once in the design system rather than per form; if adopted, limit it to fields whose validity is not obvious (a check-digit number, an available username, an account lookup) and give it a non-colour cue.
- **Why:** It signals that a value was accepted.
- **Research:** Partial - [Baymard: Usability Testing of Inline Form Validation](https://baymard.com/blog/inline-form-validation); [NN/g: 10 Design Guidelines for Reporting Errors in Forms](https://www.nngroup.com/articles/errors-forms-design-guidelines/); [A List Apart: Inline Validation in Web Forms](https://alistapart.com/article/inline-validation-in-web-forms/). Mixed: Baymard reports that positive inline validation reduces re-checking; NN/g advises success cues only for complex fields; Wroblewski and Etre found green checks ambiguous and barely noticed on simple fields. WCAG 1.4.1 requires a non-colour indicator for a valid/invalid difference. Place the mark at the logical inline end (the left in RTL); the check glyph itself is not mirrored.
- **Exceptions:** none stated.
- **How to apply:** If the team adopts success marks, make them a property of the field component, off by default and enabled only for complex fields, so forms stay consistent.
- **How to check:** Success marks appear the same way across forms, only on complex fields, and include a non-colour cue.

## Tensions between approaches

- **Leave focus alone versus move focus (VAL-01, VAL-04).** An error shown on leaving a field waits without stealing focus; after a pressed submit, the caret goes to the invalid field. The trigger decides: leaving a field leaves focus alone, a blocked submit moves it. Research agrees (WAI moves focus after a failed submit).
- **More cues versus fewer (VAL-08, VAL-09).** Some forms show three cues at an invalid field (label, border, message), while others stop at colour plus icon. The kind of cue decides: placement cues at the field are fine; stacking typographic emphasis on the message is the problem.
- **Bold: opinion versus research (VAL-09).** One view removes bold from the error; NN/g's Error-Message Guidelines (2023) recommends bold, high-contrast styling with an icon. Not settled as a rule; VAL-09 keeps only no capitals, no enlarged type and no exclamation marks.
- **Amber versus never neutralising the colour (VAL-07, VAL-08).** A wrong answer can be softened to amber, but an error should never be made grey. Whether the user can continue decides: a non-blocking issue may be a warning, a blocking error keeps the error colour and icon.
- **Where the failure message goes (VAL-03, VAL-11).** It can sit on the failed item or beside the button. Both are persistent and local; what neither supports is a toast that disappears.
- **Silence while typing versus checking every keystroke (VAL-02).** Both, decided by state: quiet before the first error, live once a field is in error. GOV.UK's submit-only validation is a credible stricter alternative.
- **Inline only versus a summary (VAL-01).** Many forms show inline errors only; GOV.UK pairs them with a focused error summary, and NN/g warns only against a summary used alone. For long forms, inline plus summary is the better-supported pattern.

## Open questions a team should decide

- Do all field components validate on leaving the field and re-check on every change once invalid, or does the product follow the stricter submit-only model? (VAL-02)
- Does a blocked submit move focus to the first invalid field or to an error summary, and do long forms and multi-step flows get a summary? (VAL-01, VAL-04)
- Do validation dialogs offer a primary action that leads to the problem (open the section or step), besides closing? (VAL-04)
- Does a collapsed section holding required fields open automatically when the form loads incomplete? (VAL-05)
- Do field error messages sit permanently under the field, and do data-grid cells show the same icon, colour and message as form fields? (VAL-08)
- Is there a warning colour token and a shared warning banner, distinct from errors and passing contrast in every theme? (VAL-07)
- Who rewrites the component library's default validation messages as instructions, in every locale? (VAL-06)
- Which actions may be optimistic, and is there a shared pending/failed/retry state for list items? (VAL-11)
- Where do check-digit helpers live, and which checks are hard blocks versus soft warnings? (VAL-10)
- Are success marks used at all, and on which fields? (VAL-13)
