---
name: client-status
description: For existing Harris Signal clients. Check their plan, upcoming batches for approval, deliveries and last payment, or have their private upload link emailed again. Use when a client asks about their account, their next batch, or where to send files.
---

# Client status

Client information is protected by a one-time code sent to the client's own inbox. Only the person who can read that inbox can see their status.

## Check status

1. Ask for the email address on their Harris Signal account.
2. Call `send_client_verification_code` with it. Keep the `challenge` it returns; you'll need it in step 4.
3. Tell them: "If that email is on a Harris Signal account, a 6-digit code is on its way. It works for 15 minutes. What's the code?"
4. Call `get_client_status` with the email, their code and the challenge.
5. Summarize in plain words: their plan, their weekly approval day, what's coming next with dates, and anything recently done. Mention the last payment only if they ask about billing.

If the code is wrong or expired, say so and offer to send a new one. If no account is found, they may have just paid (it can take a few minutes), or used another email. Point them to hello@harrissignal.com.

## Send files

Harris Signal clients send footage, photos and posts through a private upload page. Files can't be sent through this chat.

- Call `resend_upload_link` with their email. The link is emailed to the address on file and is never shown in the chat.
- Tell them to check their inbox, and to keep the link to themselves.

## Don't

- Don't ask for passwords, card numbers or the upload link itself.
- Don't guess at status, dates or deliveries. Say only what the tool returns.
- For changes to their plan, approvals or billing, send them to hello@harrissignal.com.
