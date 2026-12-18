# Tyria tools by area

The member only sees the tools their Tyria permissions allow. Write tools need an `idempotencyKey`.

| Area | Tools | Notes |
|---|---|---|
| Leads | `leads.fields.get`, `leads.list`, `leads.get`, `leads.create`, `leads.update`, `leads.delete` | Delete is permanent. |
| Prospects | `prospects.fields.get`, `prospects.list`, `prospects.get`, `prospects.create`, `prospects.update`, `prospects.delete` | Delete marks deleted. |
| Clients | `clients.fields.get`, `clients.list`, `clients.get`, `clients.create`, `clients.update`, `clients.delete` | Delete is permanent. |
| Deals | `deals.fields.get`, `deals.list`, `deals.get`, `deals.create`, `deals.update`, `deals.delete`, `deals.setup` | `deals.setup`: stage, show the preview, collect only on a clear yes. Payments are added with `deals.setup` or `finance.payments.create`. |
| Vendors | `vendors.list`, `vendors.get`, `vendors.create`, `vendors.update`, `vendors.delete` | Delete marks deleted. |
| Members | `members.list` | Names, roles and ids for `ownerId`. No emails or phones. Member sign-in only. |
| Forms | `forms.list`, `forms.get`, `forms.questionTypes.get`, `forms.create`, `forms.update`, `forms.duplicate` | `forms.duplicate` is member sign-in only. |
| Form entries | `forms.entries.list`, `forms.entries.get`, `forms.entries.create`, `forms.entries.update`, `forms.entries.delete` | `list` shows which questions were answered; `get` shows answers. |
| Share links | `forms.shares.list`, `forms.shares.get`, `forms.shares.create`, `forms.shares.update`, `forms.send` | The share's `url` is the link to give people. `forms.send` emails or texts it. |
| Sales events | `sales-events.fields.get`, `sales-events.list`, `sales-events.get`, `sales-events.create`, `sales-events.update`, `sales-events.attendees.list`, `sales-events.expenses.list` | Dates `YYYY-MM-DD`, times `HH:MM`. Attendees, check-ins and expenses are read-only here. |
| Calendar | `calendar.week.get`, `calendar.events.list`, `calendar.revision.get`, `appointments.list` | Use `calendar.week.get` for "what's on this week". `appointments.list` is for older appointment records only. |
| Email | `communication.email.list`, `communication.email.preview`, `communication.email.send` | Email tied to a lead, prospect, client or deal. Preview before sending. |
| Team messaging | `messaging.channels.list`, `messaging.messages.list`, `messaging.messages.get`, `messaging.messages.send`, `messaging.unread.get` | Member sign-in only. Messages are sent as the member. |
| Commissions | `commissions.list`, `commissions.get` | Ids and amounts only. |
| Finance | `finance.overview.get`, `finance.profitability.get`, `finance.payments.list`, `finance.payments.create`, `finance.payments.update`, `finance.payments.delete`, `finance.refunds.list`, `finance.refunds.create`, `finance.refunds.update`, `finance.refunds.delete`, `finance.adjustments.list`, `finance.adjustments.create`, `finance.adjustments.update`, `finance.adjustments.delete`, `finance.adjustments.run-due`, `finance.bills.list`, `finance.bills.get`, `finance.agent.work`, `finance.agent.execute` | Confirm every money change with the user first. |
| Automations | `automations.list`, `automations.get`, `automations.save`, `automations.test` | Member sign-in only. New automations are saved switched off. `test` is a dry run. |
| Workflows | `workflows.definitions.list`, `workflows.definitions.get`, `workflows.runs.list`, `workflows.run-steps.list`, `workflows.runs.retry`, `workflows.manual.fire`, `workflows.manual.resolve`, `workflows.test-trace.run`, `workflows.draft.create`, `workflows.draft.get`, `workflows.draft.list`, `workflows.draft.validate`, `workflows.draft.save` | Drafts are always off and never run. Firing or retrying a workflow does real work: confirm first. |
| Settings | `settings.listScopes`, `settings.get`, `settings.update` | Permission groups need a workspace owner. |
