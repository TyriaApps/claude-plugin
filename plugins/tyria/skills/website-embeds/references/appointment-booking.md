# Appointment booking embed

Contents: [1. Surfaces](#1-choose-a-surface) · [2. SDK install](#2-native-sdk-install) · [3. Attributes](#3-sdk-attributes) · [4. Presets](#4-routing-presets) · [5. CRM context](#5-crm-context) · [6. Protected routing](#6-protected-per-visitor-routing) · [7. Form handoff](#7-form-to-booking-handoff) · [8. Refresh](#8-availability-refresh-reset) · [9. Consent/timezone](#9-sms-consent-and-timezone-control) · [10. Events](#10-events-and-multi-widget) · [11. Styling](#11-styling) · [12. CSP/security](#12-csp-and-security-notes) · [13. Troubleshooting](#13-troubleshooting)

Copy install code from Settings → Appointments → Embed. Never hand-write workspace, type, preset, or host values — the placeholders below (`WORKSPACE_SLUG`, `APPT_TYPE_ID`, `PRESET_ID`, `TYRIA_ORIGIN`) stand for values copied from Tyria.

## 1. Choose a surface

| Surface | Install | Preset input | Best for |
|---|---|---|---|
| Native SDK (new work) | `<script type="module" src=".../embeds/v1/tyria-embeds.js">` + `<tyria-appointment-booking>` | `routing-preset-id` attribute | New installs, styled on-page booker |
| Legacy iframe | `<div data-tyria-appointment-booking>` + `appointment-booking.js` | `data-routing-preset-id` attribute | Existing installs worth keeping |
| `/book` URL | Link to `/book/:workspace/:typeId` | `?routingPresetId=` query param | Email/CTA links, no embed |

Do not mix SDK and iframe patterns on one mount.

## 2. Native SDK install

```html
<script
  type="module"
  src="https://TYRIA_ORIGIN/embeds/v1/tyria-embeds.js"
></script>
<section id="tyria-booking">
  <tyria-appointment-booking
    workspace="WORKSPACE_SLUG"
    appointment-type-id="APPT_TYPE_ID"
  ></tyria-appointment-booking>
</section>
```

The loader is framework-free, loads the appointment chunk only when the tag is present, is safe to include twice, and observes late-added tags. The element makes no request while `workspace` or `appointment-type-id` is absent. Use `href="#tyria-booking"` for CTAs that scroll to the booker.

Legacy iframe equivalent (existing installs only):

```html
<div
  data-tyria-appointment-booking
  data-workspace="WORKSPACE_SLUG"
  data-appointment-type="APPT_TYPE_ID"
></div>
<script async src="https://TYRIA_ORIGIN/embeds/appointment-booking.js"></script>
```

## 3. SDK attributes

| Attribute | Required | Effect |
|---|---|---|
| `workspace` | Yes | Workspace slug copied from Tyria |
| `appointment-type-id` | Yes | Appointment type ID copied from Tyria |
| `routing-preset-id` | No | Stable routing preset, forwarded unchanged on bootstrap, availability, and booking (see §4) |
| `timezone` | No | IANA zone; defaults to the visitor browser zone |
| `locale` | No | Defaults to `en-US` |
| `show-timezone` | No | Flag: renders the timezone label and picker (see §9) |
| `interface-version="1.1"` | No | Opts into the v1.1 representation; any other value behaves as absent |

Sensitive context is property/method-only — never an attribute or URL param.

## 4. Routing presets

A preset pins one placement of a shared appointment type to stable routing (e.g. `website-sales` for round robin, `dr-alvarez` for a fixed provider page, `lead-intake` for Lead-owner with fixed fallback).

Create and manage presets under the appointment type's provider-routing settings in Tyria. Each preset holds: public preset ID, admin label, enabled flag, source (`eligibleProviders` | `leadOwner` | `fixedProvider`), fixed provider when required, fallback (`eligibleProviders` | `roundRobin` | `providerSelect` | `fixedProvider` | `noAvailability`), fallback provider when required, and lock-provider flag. Use a placement-describing ID, never a provider user ID.

Supply the preset:

```html
<tyria-appointment-booking
  workspace="WORKSPACE_SLUG"
  appointment-type-id="APPT_TYPE_ID"
  routing-preset-id="PRESET_ID"
></tyria-appointment-booking>
```

```html
<!-- legacy iframe -->
<div
  data-tyria-appointment-booking
  data-workspace="WORKSPACE_SLUG"
  data-appointment-type="APPT_TYPE_ID"
  data-routing-preset-id="PRESET_ID"
></div>
```

```text
https://TYRIA_ORIGIN/book/WORKSPACE_SLUG/APPT_TYPE_ID?routingPresetId=PRESET_ID
```

Rules:

- Precedence: valid protected `bookingContextToken` > valid `routingPresetId` > appointment-type default. A higher-priority input replaces the routing rule; it never bypasses provider eligibility, availability, workspace isolation, or booking-time validation.
- The preset value is forwarded unchanged on every step and re-resolved server-side each time. A missing, disabled, or invalid preset is refused: HTTP `400` with `Invalid routing preset` (`INVALID_ROUTING_PRESET` on the SDK path).
- Routing always intersects with the appointment type's current eligible providers. Only `direct`, `providerSelect`, and `roundRobin` modes are publicly bookable; `manual` and `rolling` stay internal.
- A resolved single provider can lock the experience (`locked`); provider selection renders only when routing plus booking mode require it. `fallbackApplied` tells the widget the fixed fallback is active.

## 5. CRM context

`entityType` is `lead`, `prospect`, or `client`. The server revalidates the entity inside the widget workspace; missing, invalid, or wrong-workspace IDs are refused. Linked context hides name/email fields and loads canonical contact details at confirmation. Unlinked mode requires a valid email plus a 7–15 digit phone. Email-match linking never reveals whether a match exists.

Pre-load before the SDK script (unsigned display defaults only — never routing authority):

```html
<script>
  window.TyriaAppointmentBooking = {
    context: { entityType: "prospect", entityId: "prospect_123" },
  };
</script>
```

Post-load or per-widget (SDK):

```js
const booking = document.querySelector("tyria-appointment-booking");
await booking.setContext({ entityType: "lead", entityId: "lead_123" });
```

Per-mount override before the loader runs: `mountEl.tyriaContext = {...}` (legacy) or the element `context` property (SDK). Signed authority always goes through `setContextCapability()` (§6), never `setContext()`.

Legacy equivalents: `window.TyriaAppointmentBooking.setContext({ entityType, entityId })`, or pass a mount element/selector as the second argument to update one widget.

## 6. Protected per-visitor routing

Needs a developer and your own web server; most sites don't need this. Use protected routing when the provider must be decided at runtime for a specific visitor. The website's own server asks Tyria for a short-lived token with a Tyria API key that never leaves that server; the browser only ever sees the opaque token.

```http
POST /api/appointments/booking-context
Authorization: Bearer <tyria-api-key-kept-on-your-server>
Content-Type: application/json

{
  "appointmentTypeId": "APPT_TYPE_ID",
  "entity": { "type": "lead", "id": "lead-record-id" },
  "routingSource": "leadOwner",
  "lockProvider": true
}
```

Success returns HTTP `201` with `{ "bookingContextToken", "expiresAt" }`. The token expires after 15 minutes and is tied to your workspace and appointment type. Put it on the `/book` URL (`?bookingContextToken=opaque-token`); a valid token takes precedence over any preset. Keep it in memory only — never in logs, analytics, storage, or a second appointment type.

On the native SDK path, per-visitor authority arrives as the form handoff capability (§7): pass it with `setContextCapability()`:

```js
const booking = document.querySelector("tyria-appointment-booking");
await booking.setContextCapability(opaqueCapabilityFromTyria);
```

Conflicting unsigned context is refused. `setContext()` must never be treated as routing authority.

## 7. Form-to-booking handoff

Native SDK (preferred): the form's `tyria:form-submitted` detail carries `bookingHandoff { capability, expiresAt }` (plus an optional server-approved `linkage { responseId, linkedEntity }` for your own backend only — never third parties). Forward the capability, keep it in memory or same-origin session storage, use it within minutes, and never place it in URLs, logs, or analytics:

```js
document.addEventListener("tyria:form-submitted", async (event) => {
  const handoff = event.detail?.bookingHandoff;
  if (!handoff) return;
  const booking = document.querySelector("tyria-appointment-booking");
  await booking.setContextCapability(handoff.capability);
});
```

Legacy iframe: embed form and booking widget from the same Tyria origin; the loader consumes same-origin `tyria:form:submitted` automatically and forwards `leadId` / `prospectId` / `clientId`. The page origin must still be trusted under the appointment type's allowed origins. Custom forms call `setContext()` after resolving the record server-side.

Availability and booking calls also accept a short-lived `entityContextToken` (16,384 chars max). Invalid, expired, or cross-workspace tokens return `INVALID_ENTITY_CONTEXT` (HTTP `400`); the widget stops retrying until fresh context arrives.

## 8. Availability refresh, reset

- The SDK re-polls the selected date every 30 seconds while the tab is visible; hidden tabs pause. A tick never disturbs an in-progress booking or a selected-but-unconfirmed slot — it defers and runs once idle. Identical payloads change nothing: no DOM rebuild, announcement, or focus move.
- `await booking.refreshAvailability()` always refetches now (user-initiated; clears the selected slot).
- `booking.reset()` clears context, timezone override, drafts, and errors, then restarts.

## 9. SMS consent and timezone control

When bootstrap carries the workspace name, the form renders an unchecked "Text me appointment reminders and booking updates" checkbox with a workspace-naming disclosure. Checking it sends `smsConsent: true`; Tyria records a campaign-scoped opt-in before creating the booking so the confirmation text can go out. Consent records only for guests linked to a Lead, Prospect, or Client.

Timezone picker:

```html
<tyria-appointment-booking
  workspace="WORKSPACE_SLUG"
  appointment-type-id="APPT_TYPE_ID"
  show-timezone
></tyria-appointment-booking>
```

Without it, times follow the `timezone` attribute or the visitor zone. The picker lists the browser's zones plus UTC, re-fetches on change, locks while a slot is selected or a booking submits, and exposes `part="timezone"`.

## 10. Events and multi-widget

```js
// Wait for load before treating the integration as ready.
document.addEventListener("tyria:embed-ready", () => {});

// Native SDK completion: status + timestamps only.
document
  .querySelector("tyria-appointment-booking")
  .addEventListener("tyria:appointment-booked", (event) => {
    const { status, startAt, endAt } = event.detail;
  });

// Legacy mount completion: public booking payload passthrough.
document
  .querySelector("[data-tyria-appointment-booking]")
  .addEventListener("tyria:appointment-booked", (event) => {
    const { status, startAt, endAt } = event.detail;
  });

// Errors carry only safe details — report without visitor data.
document.addEventListener("tyria:embed-error", (event) => {});
```

Events reach your page and carry only a few safe fields: no answers, contact data, notes, credentials, capabilities, booking references (native), response references, CRM identifiers, or raw configuration. Multiple widgets share one script load; `setContext` updates every widget unless given a mount target. Never forward event detail to analytics beyond status/timestamps.

## 11. Styling

Style the custom element with public CSS properties and `::part`s. Do not target Shadow internals; there is no headless renderer in v1.

```css
tyria-appointment-booking {
  --tyria-color-primary: #295f4e;
  --tyria-border-radius: 0.75rem;
  --tyria-component-max-width: 48rem;
}
tyria-appointment-booking::part(primary-action) {
  font-weight: 700;
}
```

Supported parts include `container`, `header`, `title`, `description`, `section`, `field`, `label`, `input`, `help-text`, `error`, `actions`, `primary-action`, `secondary-action`, `calendar`, `date`, `slot`, `timezone`, and `confirmation`. Appointment colors saved in Tyria may be applied inline; if the host design must override a saved public color token, apply `!important` to that custom-property declaration only.

## 12. CSP and security notes

- Requests use absolute HTTPS, `credentials: "omit"`, `no-store`, `no-referrer`. Capabilities ride dedicated headers, never query params.
- The API returns exact-origin CORS; credentials and wildcards are never used. Restricted resources reject missing, malformed, insecure, or unapproved Origins. Public mode still validates shape, eligibility, rate limits, and capabilities. Safe localhost HTTP is development-only.
- Host CSP: allow the SDK origin in `script-src` and the Tyria API origin in `connect-src`. Legacy iframe installs additionally need the Tyria origin in `frame-src`. Never add `unsafe-inline` or wildcard sources for the embed.
- Trusted origins gate CRM context only, not widget display. Prefer restricted mode (up to 20 exact HTTPS origins); invalid restricted policies are rejected, never silently opened.

## 13. Troubleshooting

| Symptom | Check |
|---|---|
| `Invalid routing preset` / `INVALID_ROUTING_PRESET` | Exact preset ID, preset enabled, appointment type unchanged; re-resolve each step server-side |
| Booking token rejected | 15-minute expiry, same tenant/workspace/appointment type, memory-only transport |
| `INVALID_ENTITY_CONTEXT` | Fresh handoff required; widget pauses retry until new context arrives |
| `tyria:embed-error` on load | `tyria:embed-ready` never fired; console + network for SDK/API failure; confirm allowed origin |
| CRM context ignored | Exact origin allowlisted; `entityType` spelling; record in widget workspace |
| Widget asks for email after handoff | Handoff arrived after load without `setContextCapability`, or capability expired |
| No times shown | Booking window, minimum notice, host eligibility, preset fallback (`noAvailability` is intentional emptiness); try another date |
| Owner routing ignored | Owner active, eligible, with slots somewhere in the full window; fallback only applies on zero owner slots window-wide |
| Visitor can still pick a provider | `lockProvider` on, and routing resolves exactly one provider |
| Preview differs from live | Save settings first; preview renders saved settings; preview bookings are real — use disposable slots |
| Stale slot at confirm | `SLOT_UNAVAILABLE`; refresh availability and reselect |
