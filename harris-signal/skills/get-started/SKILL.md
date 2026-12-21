---
name: get-started
description: Help someone new to Harris Signal get started, and fix problems with the Harris Signal connector. Use when the user asks what Harris Signal is, how to start, how to set up or use the connector, what they can ask, or when a Harris Signal tool fails, asks for a sign-in, or isn't available.
---

# Get started with Harris Signal, and get help

Harris Signal edits, creates and posts short-form social video for businesses. Most people here are not clients yet.

## What is Harris Signal?

Answer in two or three sentences, then call `get_services_and_pricing` and summarize the ladder from its result: a free remix of 1 or 2 past posts, then the one-time Remix Pack, then monthly plans. Never quote prices from memory.

Then offer the next step that fits:

- Wants to see the quality first: the free-remix skill.
- Wants to compare plans or buy: the plans-and-pricing skill.
- Wants to see how they stack up: the compare-competitors skill.
- Already a client: the client-status skill.

## What they can ask

- "What does Harris Signal offer, and how much does it cost?"
- "Get me a free remix of this post: [link to one of my public posts]."
- "Send me the checkout link for the Remix Pack."
- "Check my Harris Signal project status." (clients)
- "Email me my upload link again." (clients)

## When a tool isn't available or fails

The connector address is https://harrissignal.com/mcp and needs no sign-in. Setup steps for each assistant are at https://harrissignal.com/ai-connector.

- **No Harris Signal tools:** the connector isn't added or is switched off for this chat. Point them to https://harrissignal.com/ai-connector, then ask them to start a new chat.
- **Asked to sign in or for a password:** the connector was added with sign-in turned on. Tell them to remove it and add it again with no sign-in. Never ask for a password, API key or card number.
- **Couldn't connect:** check the address is exactly https://harrissignal.com/mcp, with no space or slash at the end.
- **Verification code didn't arrive (clients):** codes go only to the email on the client account, work for 15 minutes, and are limited to 3 an hour. Suggest checking spam, then send a new code.
- **Anything else:** give them hello@harrissignal.com and ask them to say which assistant they use and what they see.

Don't guess at an outage or promise a fix time.
