# Affiliate click tracking

Copy the script tag from Tyria. There are two scripts; use the right one.

## Live tracking: `affiliate-tracking.js`

- Finds the affiliate from `?affiliate=`, `?aff=` or `?tyria_affiliate=` in the page URL, or from a `data-affiliate-param` or `data-affiliate-id` attribute on the script tag.
- Records the click with Tyria (`POST TYRIA_ORIGIN/api/affiliate-attribution/track`) and keeps the result `{ trackingId, affiliateId, expiresAt }` in the browser (localStorage key `tyria:affiliate:tracking`, cookie `tyria_affiliate_tracking`).
- Adds the tracking id to links that point at Tyria forms (`/forms/`) on the same Tyria origin, and adds hidden `tyria_affiliate_tracking_id` and `tyria_affiliate_id` inputs to forms on your page. Forms and links added later are picked up too. Mark anything to skip with `data-tyria-affiliate-ignore`.
- Reuses a saved click while it is fresh and the affiliate is the same; records a new click when the affiliate in the URL changes. An inactive or unknown affiliate gets a 404 and nothing is saved.
- Script API: `window.TyriaAffiliateTracking.get()`, `.appendToUrl(url)`, `.decorateForms()`, `.decorateLinks()`. It fires `tyria:affiliate-attribution-ready` with the saved record when ready.

## Test only: `affiliate-click.js`

- Sends nothing to Tyria. It makes a local id starting `qa_aff_click_`, keeps it for 30 days (cookie `tyria_qa_aff_click`, localStorage `tyria:qa:aff:click`), and decorates `form[data-tyria-affiliate-lead-form]` and `iframe[data-tyria-affiliate-lead-form]`.
- Script API: `window.TyriaAffiliateClick.get()`, `.getClickId()`, `.getAffiliateId()`, `.appendToUrl(url)`, `.buildAttribution()` (returns `{ aff_click, affiliate_id }`), `.decorateLinks()`, `.refresh()`.
- Talks to the form iframe with `tyria:affiliate:click-context` and hears back `tyria:affiliate:lead-form-ready`. Fires `tyria:affiliate:click-ready` and `tyria:affiliate:lead-submitted` page events.
- Never use it for real attribution. Its records don't mix with live ones.

## If clicks aren't credited

- Check which script is on the page.
- Check the URL parameter name, the cookie and storage names, and that the track request reached Tyria in the browser's network tab.
- Check the hidden `tyria_affiliate_*` inputs exist when the form is submitted.
