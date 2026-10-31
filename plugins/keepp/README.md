# Keepp

Keepp is a website and link-in-bio builder for creators and small businesses. With this plugin you build and run your
Keepp site by asking Claude: one page at keepp.link/yourname or on your own domain, with your links, a shop, bookings,
forms and a chat. Products, bookings, articles and forms each open as their own page in the site menu, so it works
as a whole website.

Ask Claude to add a product, take bookings for a service, rearrange your blocks, change the theme or switch on chat.
Claude reads your page first and confirms before it changes anything. Payments go through Stripe checkout straight
into your own Stripe account, bookings can create Zoom or Google Meet links, and chat on your page can be answered by
AI or by you from Telegram.

Try:

- "Make me a page for my yoga classes with a booking for a 60 minute private session."
- "Add my new e-book as a product for $12."
- "Change the theme to something warmer and put my Instagram and TikTok at the top."
- "Turn on chat and have the AI answer questions about my opening hours."

## What this plugin contains

- **The Keepp MCP server** at `https://api.keepp.link/mcp` (remote, streamable HTTP). The first time you use it, you
  sign in to your Keepp account in the browser and approve what Claude can do. There is no key to copy. Changes you
  ask for are sent to and stored by Keepp, under the [privacy policy](https://keepp.link/privacy).
- **A skill, `keepp-page`,** for building a page through Keepp's HTTP API with an API key, for scripts and custom
  agents. When the MCP tools are available, the skill tells Claude to use them instead.

The plugin runs nothing on your computer and sends nothing anywhere except to the Keepp server you sign in to.

## Links

- Developer docs: https://keepp.link/developers
- Connect guides for Claude and ChatGPT: https://keepp.link/blog/how-to/connect-keepp-to-claude-or-chatgpt
- Support: contact@thinslatelabs.us

Made by Thinslate Labs LLC. MIT licence.
