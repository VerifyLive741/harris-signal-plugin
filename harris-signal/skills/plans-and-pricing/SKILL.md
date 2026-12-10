---
name: plans-and-pricing
description: Explain Harris Signal's services and current prices (free remix, the one-time Remix Pack, monthly social video plans, add-ons) and give the Stripe checkout link when the user wants to buy. Use for any question about what Harris Signal offers, what it costs, which plan fits, or how to sign up.
---

# Plans, pricing and buying

## Always start with live prices

Call `get_services_and_pricing` before quoting anything. Prices, plans and add-ons change, and the tool is the source of truth. Never quote a price, discount, guarantee or turnaround from memory or from this file.

## Help them choose

Harris Signal's offers form a ladder. Suggest the lowest step that fits:

1. **Free remix**: they want to see the quality first. Use the free-remix skill.
2. **Remix Pack** (one-time, 6 posts): they have past posts worth reusing and want a batch, without a subscription.
3. **Monthly plans**: they want ongoing short-form video edited and posted for them. Compare plans on videos per month, number of platforms, minimum term and turnaround. Ask how many platforms they post to and how much video they need, then recommend one plan and say why in a sentence.

Mention each plan's terms from the tool (minimum term, the 12-month discount where offered, the first-batch guarantee or 90-day pilot), so nothing surprises them at checkout.

## Buying

1. Confirm what they're buying and the price from the tool, including the term for plans that offer one (6 or 12 months).
2. Call `get_checkout_link` with the offer, and `term` where it applies.
3. Give them the link. They pay on Stripe's own page. Tell them what happens after paying, from the tool's `afterPayment`.

Never ask for card details, and never say a payment went through: you can't see it.

## When there's no link

If the tool says a plan isn't sold online, or new clients are on a waitlist, give them https://harrissignal.com/book to book a call.
