---
name: website-embeds
description: This skill should be used when the user wants to put Tyria on their own website, such as "add a Tyria booking widget to my site", "embed my Tyria form", "send form visitors straight to booking", "track affiliate clicks", "set up the affiliate click script", "show the affiliate's logo on my form", or when a Tyria embed, routing preset, form prefill or affiliate link is not working.
---

# Tyria website embeds

Help the user add Tyria to their own website: appointment booking, forms, affiliate tracking and affiliate branding.

Always use install code copied from Tyria. Never invent a workspace slug, form id, appointment type id, routing preset id or script host. In the examples, `TYRIA_ORIGIN`, `WORKSPACE_SLUG`, `APPT_TYPE_ID`, `FORM_ID`, `WORKSPACE_ID` and `PRESET_ID` stand for values the user copies from Tyria. If the user has not given them, ask, or tell them where to copy them (for booking: Settings → Appointments → Embed).

## Pick the embed type first

| Situation | Use |
|---|---|
| New website work | The web component SDK: one `tyria-embeds.js` script plus `<tyria-appointment-booking>` or `<tyria-form>` tags. Styled with CSS variables and `::part`. |
| A site that already has the older iframe embed | Keep the iframe loader unless there is a reason to move. Never mix the SDK and the iframe on the same spot. |
| A link only, no embed (emails, buttons) | The booking link `TYRIA_ORIGIN/book/WORKSPACE_SLUG/APPT_TYPE_ID`. |

## Which reference to read

- Appointment booking (SDK and iframe, routing presets, linking a booking to a contact, form-to-booking handoff, events, styling, troubleshooting): [references/appointment-booking.md](references/appointment-booking.md). Start here for any booking question.
- Forms (iframe embed, prefill, partner tracking ids, what the form sends when submitted): [references/forms.md](references/forms.md).
- Affiliate click tracking and attribution: [references/affiliate-tracking.md](references/affiliate-tracking.md).
- Affiliate branding on public forms: [references/affiliate-branding.md](references/affiliate-branding.md).

## Common setups

1. **Affiliate link to form.** A visitor arrives with `?affiliate=`, `?aff=` or `?tyria_affiliate=`. The affiliate tracking script records the click with Tyria and adds the tracking id to Tyria form links and hidden form fields, so the submission is credited to the affiliate.
2. **Form, then booking, on one page.** With the SDK, the form's `tyria:form-submitted` event includes a short-lived booking handoff. Pass it to the booking widget with `setContextCapability()` so the visitor doesn't type their details twice. With the iframe embeds, load the form and the booking widget from the same Tyria origin and the hand-off happens on its own. Either way, the website's address must be listed as a trusted origin on the appointment type.
3. **Fixed routing for one page.** Create a routing preset on the appointment type (for example "website-sales" for round robin, or one provider's page) and put its id on the embed.
4. **Affiliate-branded form.** Add `?affiliate=aff_...` to a direct form link to show the affiliate's logo and name. Branding never records attribution: use the tracking script for that.
5. **Testing affiliate clicks.** `affiliate-click.js` is a test-only script that makes local ids and sends nothing to Tyria. Never use it on a live site and never mix its `tyria_qa_aff_*` names with the live `tyria_affiliate_*` names.

## Safety rules

- Treat anything from the web page (prefill values, URL parameters, contact ids) as untrusted. Tyria checks the workspace, record, website origin and slot again on its side.
- Never put personal or health information, contact ids, or tracking secrets in embed URLs, HTML attributes, page URLs, logs, screenshots or analytics.
- A booking handoff from a form stays in page memory (at most same-origin session storage, used within minutes). A booking token made by your server stays in memory only. Neither ever goes in markup, URLs, logs or analytics.
- `setContext()` only fills in display defaults. It never grants access to a record and never changes routing. Routing for a specific visitor needs a preset or a signed token.
- Partner tracking ids that drive payouts (for example Everflow transaction ids) can be faked in the browser. Check them with the partner on a server before paying out.
- Never add `unsafe-inline` or wildcard sources to the site's Content Security Policy for these embeds.

## When done

Tell the user what was added, where the install code came from, which origins must be trusted in Tyria, and how to test it (page, screen size, whether a contact was linked).
