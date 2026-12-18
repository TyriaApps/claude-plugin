---
name: using-tyria
description: Background rules for any Tyria task. This skill should be used whenever Claude works with the user's Tyria workspace through the Tyria tools, for example "look up a lead in Tyria", "create a client", "update this deal", "make a Tyria form", "send a form link", "what's on my Tyria calendar", or when a Tyria tool returns FORBIDDEN, VALIDATION_FAILED, RATE_LIMITED or an unexpected result.
---

# Using Tyria from Claude

The Tyria tools act inside the user's Tyria workspace as the signed-in member. Every call is limited to what that member can already do in the Tyria app, and `tools/list` only shows tools they can use. If a tool is missing or returns `FORBIDDEN`, the member lacks that permission in Tyria: say so plainly and suggest asking a workspace admin. Never try to work around it.

Talk to the user in plain language. Don't show tool names, error codes or field keys unless they ask.

For the full tool list by area, read [references/tools.md](references/tools.md).

## Before writing a record, get its fields

Before creating or updating a lead, prospect, client or deal, call `leads.fields.get` (or `prospects.fields.get`, `clients.fields.get`, `deals.fields.get`). For sales events, call `sales-events.fields.get`. These return the field keys this workspace uses, their types, the allowed choices and the allowed status values.

- Records are flat objects keyed by those field keys, passed as `record` on create and `patch` on update.
- `status` and `ownerId` go at the top level, never inside `record` or `patch`.
- An update changes only the fields in `patch`; everything else stays.
- Owner ids come from `members.list`, which returns names and roles but never email addresses or phone numbers.
- Tools that take a record id accept both names, for example `id` or `leadId`.

Never guess a field key or a status value. If what the user wants has no matching field, tell them.

## Idempotency keys

Every write tool needs an `idempotencyKey`: 16 to 128 characters of letters, digits, `-` or `_`. It stops a retry from doing the same thing twice. If a call is sent again with the same key, Tyria returns the first result (marked `idempotentReplay: true`) instead of creating a second record or sending a second email.

- Make a new key for each separate change, for example `lead-update-` plus a random suffix.
- Reuse a key only when retrying the exact same change after a timeout or error.
- Never put names, emails or other personal details in a key.

## Forms

- Forms have no draft or published state. A form takes submissions as soon as it exists, from whoever its sharing level allows. Through these tools a form's `sharingLevel` is `workspace` (signed-in members only, the default) or `public` (anyone, including a website embed); password and individual-code sharing for the whole form are set in the Tyria app.
- `forms.questionTypes.get` lists every question type and the settings each one takes. Each question needs an `id` unique in the form, a `type` and a `label`.
- **Link a form to a sales event:** add an `entity-select` question with `entityType: "sales-event"` and `profileFieldKey: "salesEventId"`. The event the respondent picks becomes their Linked Event when the form captures a lead, prospect or client. (For a sub-event use `entityType: "sub-event"` and `profileFieldKey: "subEventId"`.) An `event-details` question only shows event details; it does not register anyone.
- To fill a contact field from an answer, set `profileFieldKey` on the question to a key from `leads.fields.get`, `prospects.fields.get` or `clients.fields.get`.
- `forms.entries.list` shows which questions were answered, not the answers. Use `forms.entries.get` to read one submission.

## Share links

A share link is separate from the form's own sharing: it is one link with its own access rule. `forms.shares.create` makes one for a form, optionally tied to one record (`entityType`, `entityId`). `accessLevel` is `public` (anyone with the link), `workspace` (signed-in members), `password` or `per-user` (an individual code per person). The result includes `url`: that is the link to give people. Website embeds and affiliate branding need the form's direct link instead (`/forms/FORM_ID?workspaceId=...`): the user copies it from the form in the Tyria app. `forms.send` can then send that share by email or SMS.

## Ask before anything that leaves Tyria or can't be undone

Confirm with the user, showing exactly what will happen, before:

- sending anything: `forms.send`, `communication.email.send`, `messaging.messages.send`;
- deleting: deleting a lead or client is permanent; deleting a prospect, deal or vendor marks it deleted;
- money: `deals.setup` runs in two steps. The `stage` step only prepares the deal and returns a preview. Show the preview and call the `collect` step (`confirm: true`) only after the user clearly says yes. The same care applies to finance payments, refunds and adjustments;
- turning on an automation or firing a workflow.

Workflow drafts (`workflows.draft.*`) are always saved switched off and never run. `automations.test` is a dry run only.

## Sign-in vs. API key

The plugin signs in as the member through Claude, so every tool the member is allowed to use works. A **personal API key** behaves the same way: it acts as its owner.

A **workspace API key** has no member behind it, so these tools refuse it:

- internal team messaging: `messaging.channels.list`, `messaging.messages.list`, `messaging.messages.get`, `messaging.messages.send`, `messaging.unread.get` (entity email tools `communication.email.*` do work with any credential);
- simple automations: `automations.list`, `automations.get`, `automations.save`, `automations.test`;
- `forms.duplicate` and `members.list`;
- the `collect` step of `deals.setup` (a workspace key can only stage);
- reading or changing permission groups in settings (also needs a workspace owner).

All other tools work with a workspace key that has the matching scope.

## Limits and errors

- Lists return 25 items by default and at most 100; use `limit` and `offset` to page.
- 120 calls per minute per tool. `RATE_LIMITED` includes a retry delay: wait, then retry with the same idempotency key.
- Errors come back as readable results such as `Not found (NOT_FOUND)` or `Not allowed (FORBIDDEN)`. `VALIDATION_FAILED` usually means a wrong field key, a bad status value or a malformed idempotency key: check the fields tool again.
- After an admin gives the member more access, the user must reconnect the Tyria connector so Claude reloads the tool list.

## Privacy

Tyria returns real records, which can include personal or health information. Only read what the task needs, don't repeat sensitive details back unless the user asks, and never paste them into other tools or websites.
