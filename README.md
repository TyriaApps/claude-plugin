# Tyria plugin for Claude

Connect Claude to your Tyria workspace. Ask Claude to find and update leads, prospects, clients and deals, build forms, set up event sign-ups, send form links, check your calendar, and more. The plugin also teaches Claude how to add Tyria booking, form and affiliate embeds to your website.

## What's inside

- **Tyria connector**: Claude talks to Tyria at `https://www.tyriacore.app/api/mcp/mcp` as you, after you sign in.
- **Skills**:
  - `using-tyria`: how to work with Tyria safely (fields first, idempotency keys, forms, share links, what needs a confirm).
  - `find-and-update-records`: find leads, prospects, clients, deals or vendors and change them.
  - `event-registration-form`: build a form that signs people up for a sales event, then share it.
  - `website-embeds`: add Tyria appointment booking, forms, affiliate click tracking and affiliate branding to your website.

## Install

Pick the one that fits how you use Claude.

### claude.ai, Claude Desktop (upload one file)

1. Download `tyria.plugin` from the [latest release](https://github.com/TyriaApps/claude-plugin/releases/latest).
2. In Claude, go to **Customize → Plugins → Add → Upload plugin** and choose the file.
3. Connect Tyria (see "First sign-in" below).

Uploading a plugin needs a paid Claude plan.

### Claude Code (marketplace)

```bash
claude plugin marketplace add TyriaApps/claude-plugin
claude plugin install tyria@tyria
```

Restart Claude Code, then run `/mcp`, pick **tyria**, and sign in.

### Claude Team or Enterprise (admins)

An Owner can add the plugin for everyone:

1. **Add the plugin.** In **Organization settings → Plugins**, upload `tyria.plugin`, or add this repo as a marketplace to sync. You can mark it installed by default.
2. **Add the connector separately.** In **Organization settings → Connectors**, add a custom connector named Tyria with the URL `https://www.tyriacore.app/api/mcp/mcp`. Leave the OAuth client id and secret empty: Tyria recognises Claude on its own.

Members then sign in to Tyria once, from the connector.

## First sign-in

The first time Claude uses Tyria, it opens the Tyria sign-in page in your browser:

1. Sign in to Tyria. If you belong to more than one workspace, switch to the right one first: the connection is tied to the workspace you're in when you approve.
2. Tyria shows **Connect Claude?** (or **Connect Claude Code?**) published by claude.ai. Check it and approve.
3. You're back in Claude, connected.

No API key or client id is needed. Signing out of Tyria ends Claude's access too; Claude asks you to sign in again next time.

## What it can do, and what it can't

Claude acts **as you**. Every action is limited to what your own Tyria account can already do: if you can't see a record or edit a form in Tyria, Claude can't either. Claude only sees the Tyria tools your permissions allow.

When you approve, Tyria grants the plugin these permissions, which then only narrow what your account can do:

| Area | What Claude can do |
|---|---|
| Your identity | Know who you are and stay signed in (`openid`, `profile`, `offline_access`). |
| Leads, prospects, clients | Read and edit records and their comments. |
| Deals and payments | Read and edit deals, payments and refunds. |
| Commissions and affiliates | Read and edit commissions, link and onboard affiliate vendors. |
| Vendors | Read and edit vendors. |
| Forms | Read and edit forms, submissions and share links, and send share links. |
| Events and appointments | Read and edit sales events and appointments; read your calendar. |
| Tasks, notes, files | Read and edit tasks, notes and files. |
| Deliveries and inventory | Read and edit delivery items and inventory. |
| SMS consent | Read and record SMS consent. |
| Portals | Read and edit client portals, portal orders, payment methods and webhooks. |
| Messaging | Read team channels and email records; send messages and email. |
| Settings | Read and change workspace settings. |
| Workflows and automations | Read, test and run workflows and automations. |
| Finance | Read finance reports and make finance changes. |

Not every permission has a Claude tool yet; the ones without tools do nothing today.

Claude is told to ask before it sends anything, deletes anything, or moves money.

### Health information

Tyria returns real records. If your workspace holds health information (PHI), only connect Claude if your organization has the agreements in place that your compliance rules require (for example a BAA covering Claude).

## Fallback: a personal API key

If browser sign-in isn't an option (for example on a server), use a personal API key instead. It acts as you, the same way sign-in does.

1. In Tyria, open your profile → **Security** and create a personal API key with only the scopes you need.
2. Set it in your environment as `TYRIA_API_KEY`. Don't commit it or paste it into chats.
3. In Claude Code, add the server with the key header:

```bash
claude mcp add --transport http tyria https://www.tyriacore.app/api/mcp/mcp \
  --header "Authorization: Bearer ${TYRIA_API_KEY}"
```

Or in a project `.mcp.json`:

```json
{
  "mcpServers": {
    "tyria": {
      "type": "http",
      "url": "https://www.tyriacore.app/api/mcp/mcp",
      "headers": { "Authorization": "Bearer ${TYRIA_API_KEY}" }
    }
  }
}
```

A workspace API key (Settings → API) also works, but it has no person behind it, so team messaging, automations, `members.list`, `forms.duplicate` and charging a deal are not available with it.

## What the plugin sends and runs

The plugin runs no code on your computer. It contains instructions (skills) for Claude and one connector setting. Claude sends your requests to Tyria at `www.tyriacore.app` over HTTPS, and Tyria returns the data your account can see. Tyria logs each call with ids and field names only.

## Build the upload file

```bash
git archive --format=zip -o tyria.plugin HEAD:plugins/tyria
```

## Support

Questions or problems: open an issue in this repository.

Privacy: [Tyria privacy policy](https://www.tyriacore.app/privacy-policy).

## License

MIT. See [LICENSE](LICENSE).
