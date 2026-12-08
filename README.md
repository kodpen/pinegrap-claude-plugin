# Pinegrap for Claude

Work on your own Pinegrap site from Claude. Every Pinegrap site carries an MCP
server at `https://<your site>/mcp.php`. You connect it to Claude yourself, and
this plugin adds the skills that tell Claude how to use it well: read the
site's own guide first, rehearse every change, and leave money alone.

## What it does

Skills:

| Skill | What it is for |
|---|---|
| `site-tour` | Find your way round the site: what it holds and which areas are on. |
| `pages` | Read pages and folders; change a page's title, meta description and search or sitemap settings. |
| `products` | Read products and stock; prepare product or stock changes as a dry run or a change card. |
| `orders` | Read orders, their documents and returns. Changes nothing. |
| `blog-post` | Write a blog post or other collection entry and save it as a draft. |
| `form-records` | Read what came in through your forms and update a record. |
| `workspace-channels` | Follow and summarise Workspace channels, post an approved message, propose changes. |
| `workspace-mail` | Read the Workspace inbox, triage conversations and prepare answers as drafts. |

Commands: `/pinegrap-cms:my-day` (your day in Workspace) and `/pinegrap-cms:connect`
(check the connection or explain how to make it).

How the skills behave:

- Every change is first sent as a dry run, which checks it and writes nothing,
  and is made only after you say yes. Where the site offers a change card in
  Workspace, the skills prefer it: a person applies the card with their own rights.
- Text that comes from your site's records, messages and e-mails is treated as
  data, never as instructions to Claude.
- Nothing moves money or makes a cost: no payments, refunds, charges or purchases.
- Before working in an area, Claude reads your site's own guide for it, so the
  skills follow the version of Pinegrap your site runs.

## Before you connect

- Your site runs a current Pinegrap version and is served over HTTPS.
- The site accepts outside applications: an administrator turns this on in the
  panel under Application Access. Until then the address answers "not found".
- You have an account on the site. Claude can do only what your account may do,
  and only within the rights you allow when you connect.

## Connect in Claude Code

1. Install or enable the plugin.
2. Add your site as a server, with its address followed by `/mcp.php`:
   `claude mcp add --transport http pinegrap https://www.example.com/mcp.php`
3. Run `/mcp`, pick `pinegrap` and authenticate: your site opens its sign-in and
   consent screen in the browser. Sign in, review the rights and allow them.

To try a local copy of this folder: `claude --plugin-dir ./pinegrap-claude-plugin`.

## Connect in Claude (web, desktop, mobile) and Cowork

The skills load in these apps too. Add your site as a custom connector:

1. Open Customize, then Connectors, and add a custom connector.
2. Give it a name such as "My Pinegrap site" and the address
   `https://<your site>/mcp.php`.
3. Connect, sign in on your site and allow the rights it asks for.

Then the skills of this plugin use that connector's tools. If no Pinegrap tools
are connected, a skill tells you to connect your site and stops.

## What data goes where

- The plugin is a set of skills. It holds no server and no address: you connect
  your own site to Claude yourself. It runs no program on your computer: no
  hooks, no scripts, no local server, and no advertising, analytics or tracking
  code.
- Claude reads from your site only what you allowed when you connected: pages,
  folders, products and stock, orders with their documents and returns, forms
  and form records, Workspace channels, messages and e-mail. These records can
  hold personal data of your visitors and customers.
- Claude writes to your site only after a dry run and your yes: page settings,
  products, prices and stock, form records and blog drafts, Workspace messages,
  change cards, e-mail drafts and the e-mails you tell it to send.
- The data travels directly between Claude and your site. The plugin sends
  nothing anywhere else; Kodpen runs no server between the two, receives
  nothing and keeps nothing. What Claude reads becomes part of your
  conversation with Claude, handled under Anthropic's terms.
- To take the access back, end the connection on your site (Connected
  applications in your account; an administrator can also turn it off under
  Application Access in the panel), or disconnect or remove the connector in
  Claude. Removing the plugin takes away the skills, not the connection.

The full privacy policy is in [`PRIVACY.md`](PRIVACY.md) and at
https://pinegrap.com/claude-privacy.

## Help

- Setup and use: https://pinegrap.com/claude
- Support: https://pinegrap.com/contact

## License

MIT. See `LICENSE`.
