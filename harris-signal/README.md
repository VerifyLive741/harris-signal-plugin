# Harris Signal plugin for Claude

[Harris Signal](https://harrissignal.com) edits, creates and posts short-form social video for businesses. This plugin lets you work with us from Claude: get a free remix of your posts, see how you compare to competitors, pick a plan and get a checkout link, and, if you're already a client, check on your work.

## Install

In Claude, find **Harris Signal** in the plugin directory and select Install. In Claude Code:

```
/plugin marketplace add VerifyLive741/harris-signal-plugin
/plugin install harris-signal@harris-signal
```

## What's inside

**Connector:** the Harris Signal connector at `https://harrissignal.com/mcp` (no sign-in to connect). Its tools:

| Tool | What it does |
|---|---|
| `get_services_and_pricing` | Our offers and current prices. Read-only. |
| `request_free_remix` | Sends us your free remix request (links to 1 or 2 public posts, plus your answers). |
| `get_checkout_link` | A Stripe checkout link for the Remix Pack or a monthly plan. You pay on Stripe's page; nothing is charged here. |
| `send_client_verification_code` | Clients: emails a 6-digit code to the address on your account. |
| `get_client_status` | Clients, with that code: your plan, upcoming batches, deliveries and last payment. |
| `resend_upload_link` | Clients: emails your private upload link to the address on your account. |

**Skills:**

- **get-started**: explains Harris Signal to someone new, suggests a first step, and fixes common connector problems.
- **free-remix**: collects your answers and post links, asks you to confirm you own the posts, and sends the request.
- **compare-competitors**: adds up to 3 competitors to your free remix for a short "how you compare" page.
- **plans-and-pricing**: explains the offers with live prices, helps you choose, and gets the checkout link.
- **client-status**: checks your account with a code from your inbox, or emails your upload link.

## Try it

- "Remix my last Instagram post for free: https://www.instagram.com/p/…"
- "How does my bakery's Instagram compare to these two competitors?"
- "What does Harris Signal charge, and which plan fits 3 platforms?"
- "I'm a Harris Signal client. When's my next batch?"

## What it sends, and where

Everything goes only to `https://harrissignal.com/mcp`, run by Harris Signal (VerifyLive LLC). The plugin has no hooks or scripts and runs nothing on your computer.

- **Free remix:** your name, email, business name, what it does, social handles, post links, and any optional answers you give (website, goals, likes, dislikes, colours, competitors), plus your rights confirmation. We use them to make your remix and email it to you.
- **Client tools:** your email address and the code you received.
- Nothing else from your conversation is sent. Files can't be uploaded through the plugin.
- Payments happen on Stripe's checkout page, never in Claude.

Privacy: https://harrissignal.com/privacy · Terms: https://harrissignal.com/terms · Questions: hello@harrissignal.com

## License

MIT. See [LICENSE](LICENSE).

## Help

Setup steps for every assistant, and fixes for common problems, are at https://harrissignal.com/ai-connector. Still stuck? Email hello@harrissignal.com.
