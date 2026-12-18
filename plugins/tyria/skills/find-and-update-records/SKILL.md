---
name: find-and-update-records
description: This skill should be used when the user wants to find Tyria leads, prospects, clients, deals or vendors and change them, for example "move all new leads from last week to Contacted", "assign these leads to Sam", "update the phone number on this client", "close out these deals", or "clean up my lead statuses".
---

# Find and update records in Tyria

Find the right leads, prospects, clients or deals, show the user what will change, then update them one by one. Follow the rules in the `using-tyria` skill.

## Steps

1. **Learn the fields.** Call `leads.fields.get` (or `prospects.fields.get`, `clients.fields.get`, `deals.fields.get`). Note the field keys, allowed choices and status values. Never guess a status or field key.
   Vendors have no fields tool: read one vendor with `vendors.get` first to see its fields, then use `vendors.list` and `vendors.update` the same way.

2. **Find the records.**
   - `leads.list` (and the other `.list` tools) returns id, display id, name, status, owner and dates, 25 per page, up to 100 with `limit`. Filter by `status` when that helps. Page with `offset` until the list runs out.
   - Lists don't search by name or other fields. Ask the user to narrow it first (status, owner, dates or display ids). If records still need checking one by one with `leads.get`, say how many first: it is slow at 120 calls a minute.
   - Only records the member can see come back. A record outside their view reads as not found.

3. **Resolve owners.** If the change involves an owner, call `members.list` and match the person by name. Ask if more than one member matches.

4. **Show the plan.** List each record (display id and name) with the exact change. For more than 5 records, any deal amount change, or any delete, wait for a clear yes.

5. **Update.** Call `leads.update` (or the prospects, clients or deals version) once per record:
   - `id`, a fresh `idempotencyKey` per record, and only the changed fields in `patch`;
   - `status` and `ownerId` at the top level, not in `patch`;
   - for deals, amount changes sync to finance; add payments with `deals.setup` or `finance.payments.create`, not here.

6. **Handle errors.** On `RATE_LIMITED`, wait the given delay and retry with the same key. On `VALIDATION_FAILED`, recheck the fields. On `FORBIDDEN`, the member can't edit that record: skip it and report it.

7. **Report.** Say how many records changed, list any skipped with the reason, and don't repeat personal details the user didn't ask for.

## Deleting

Only delete when the user asks. Deleting a lead or client is permanent; deleting a prospect or deal marks it deleted. Name each record and get a clear yes before calling `leads.delete` (or the other delete tools).
