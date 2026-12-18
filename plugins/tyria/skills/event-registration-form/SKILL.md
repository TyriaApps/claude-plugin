---
name: event-registration-form
description: This skill should be used when the user wants a Tyria form that signs people up for a sales event, seminar, webinar or workshop, for example "make a registration form for our seminar", "collect attendees for the workshop", "set up event sign-ups in Tyria", "create an RSVP form for the March event", or "link this form to an event".
---

# Set up an event registration form

Build a Tyria form whose respondents become leads (or prospects or clients) linked to a sales event, then share it. Follow the rules in the `using-tyria` skill (fields first, idempotency keys, confirm before sending).

## Steps

1. **Find or create the event.**
   - Look for it with `sales-events.list` (add `startDate` and `endDate` to narrow by date) and confirm the right one with the user. Note its id.
   - If it doesn't exist yet: call `sales-events.fields.get`, then `sales-events.create` with `record` holding `name` and the schedule fields (`eventStartDate` as `YYYY-MM-DD`, `eventStartTime` and `eventEndTime` as `HH:MM`, `timezone`, or `eventAllDay`). An owner is optional; if the user names one, get the id from `members.list`.

2. **Decide who the form creates.** Usually a lead. Ask if unsure. Call `leads.fields.get` (or the prospects or clients version) to get the contact field keys, and `forms.questionTypes.get` for question types.

3. **Create the form** with `forms.create`:
   - `name`, `entityType` (`lead`, `prospect` or `client`), `sharingLevel: "public"` if people outside the workspace will fill it in, and an `idempotencyKey`.
   - `questions`, each with a unique `id`, a `type` and a `label`. Map contact answers with `profileFieldKey`. For example:

```json
[
  { "id": "name", "type": "short-text", "label": "Full name", "required": true, "profileFieldKey": "FIELD_KEY_FROM_FIELDS_GET" },
  { "id": "email", "type": "email", "label": "Email", "required": true, "profileFieldKey": "FIELD_KEY_FROM_FIELDS_GET" },
  { "id": "event", "type": "entity-select", "label": "Which event?", "required": true, "entityType": "sales-event", "profileFieldKey": "salesEventId" }
]
```

   - The `entity-select` question with `entityType: "sales-event"` and `profileFieldKey: "salesEventId"` is what links each respondent to the event. Use `"sub-event"` and `"subEventId"` for a sub-event. An `event-details` question only displays the event and does not register anyone.
   - Use only field keys returned by the fields tool, and follow its shape (for example separate first and last name fields). Never guess them.
   - Respondents pick the event from a list of the workspace's events. If the user wants the form for one event only, tell them so and suggest they check the form in Tyria before sharing it.

4. **Check it.** Call `forms.get` and show the user the questions and sharing level.

5. **Share it.** Call `forms.shares.create` with the `formId`, `accessLevel` (`public` for anyone with the link) and an `idempotencyKey`. Give the user the returned `url`. To put the form on a website instead, use the `website-embeds` skill.

6. **Send it (only if asked).** `forms.send` sends a share by `email` or `sms` to one recipient. Show the recipient and message and get a clear yes first.

## After it goes live

- `forms.entries.list` shows submissions; `forms.entries.get` reads one.
- `sales-events.attendees.list` shows who is attached to the event.
