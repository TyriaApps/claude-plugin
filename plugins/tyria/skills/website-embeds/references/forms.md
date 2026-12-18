# Forms embed

Copy the form link from Tyria. `TYRIA_ORIGIN`, `FORM_ID` and `WORKSPACE_ID` below stand for values from that link.

## Standard iframe

```html
<iframe
  src="https://TYRIA_ORIGIN/forms/FORM_ID?workspaceId=WORKSPACE_ID&embed=1"
  title="Lead Intake"
  style="width:100%;min-height:760px;border:0;"
  loading="lazy"></iframe>
```

- Keep `workspaceId`: the public form lookup needs it.
- `embed=1` hides the header, name, description, version, print button and logo. Turn any back on with `embedTitle=1`, `embedDescription=1`, `embedVersion=1`, `embedLogo=1` or `embedPrint=1`.
- Only forms shared as public, password or individual code work for website visitors. Forms limited to signed-in members ask visitors to sign in. Password and code screens still show inside the iframe.
- Use `loading="eager"` only for forms near the top of the page, or when a tracking script needs the iframe ready early.

## Prefill and partner tracking

- Prefill from the URL: `?prefill[field]=value`, `?prefill.field=value`, `?answer[field]=value`, or URL-encoded JSON `?prefill={"field":"value"}`.
- Store a partner's URL parameter in a form field: `?prefillFrom[everflow_transaction_id]=_ef_transaction_id&_ef_transaction_id=ef_txn_123`. The target must be an editable short-text style field. Signatures, uploads, payments, calculated fields and content blocks are refused.
- Update values after the form loads:

```js
iframe.contentWindow.postMessage(
  { type: "tyria:form:prefill", values: { everflow_transaction_id: "ef_txn_123" } },
  tyriaOrigin,
);
// Reply: { type: "tyria:form:prefill:applied", formId, appliedKeys, ignoredKeys }
```

- Everflow bridge: put the Tyria bridge snippet first and the Everflow script second. Everflow writes the value into a hidden input on your page and the bridge passes it into the form. The hidden input must exist before the Everflow script runs. `ignoredKeys` means the field id is wrong or the field can't take the value.

## What the form sends when submitted

The iframe tells the parent page:

```js
{ type: "tyria:form:submitted", formId, responseId, leadId, prospectId, clientId }
```

Redirects stay in the same tab and never add answers to the URL. A Tyria booking widget from the same origin picks this message up on its own (see the booking reference). Treat every prefilled value as something a visitor could change, and check payout-driving ids on a server.
