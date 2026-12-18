# Tyria for Claude

Connect Claude to your Tyria workspace. Ask Claude to find and update leads, prospects, clients and deals, build forms, set up event sign-ups, send form links and check your calendar. It also helps you add Tyria booking, form and affiliate embeds to your website.

## Skills

- `using-tyria`: how Claude works with Tyria safely.
- `find-and-update-records`: find leads, prospects, clients, deals or vendors and change them.
- `event-registration-form`: build a form that signs people up for a sales event, then share it.
- `website-embeds`: add Tyria booking, forms, affiliate tracking and affiliate branding to your website.

## Connect Tyria

The plugin connects to `https://www.tyriacore.app/api/mcp/mcp`. The first time Claude uses Tyria, sign in to Tyria in your browser, switch to the right workspace, and approve **Connect Claude?**. No API key is needed. On Claude Team or Enterprise, an Owner also adds Tyria under **Organization settings → Connectors** with that URL, leaving the OAuth client fields empty.

## Permissions

Claude acts as you. Every action is limited to what your own Tyria account can already do, and Claude only sees the tools your permissions allow. Claude is told to ask before it sends anything, deletes anything or moves money.

Tyria returns real records. If your workspace holds health information, only connect Claude if your organization has the agreements your compliance rules require (for example a BAA).

## What it sends and runs

The plugin runs no code on your computer. Claude sends your requests to Tyria at `www.tyriacore.app` over HTTPS. Tyria logs each call with ids and field names only.

More: https://github.com/TyriaApps/claude-plugin · Privacy: https://www.tyriacore.app/privacy-policy
