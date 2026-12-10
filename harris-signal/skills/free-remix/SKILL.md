---
name: free-remix
description: Request a free Harris Signal remix of 1 or 2 of the user's published social posts. Use when the user wants their old posts refreshed, repurposed or turned into short videos, or asks Harris Signal for a free sample.
---

# Free post remix

Harris Signal remixes 1 or 2 of the user's already-published public posts for free: each comes back by email, refreshed in their brand, in every size, with captions. The tool's reply says by when. There's no obligation, and they keep what's made.

## Steps

1. **Get the posts.** Ask for links to 1 or 2 public posts they've already published (Instagram, TikTok, YouTube, LinkedIn, X, Facebook, Pinterest or a blog). Links only: nothing can be uploaded here. If they only have a file, point them to https://harrissignal.com/free-remix, which takes uploads.
2. **Collect the required answers** in one short message, not one question at a time:
   - their name and email (where the remix is sent)
   - business or brand name
   - what the business does, in a sentence
   - their social handles
3. **Offer the optional ones** in a single line, and skip any they don't answer: website, the goal for their posts, styles they like, anything they don't want, brand colours, where the post ran, and up to 3 competitors for a short "how you compare" page (see the compare-competitors skill).
4. **Ask about rights, word for word**, and wait for a clear yes:
   > "Do you own these posts or have the rights to them, and do you allow Harris Signal to edit them, create new content from them, and publish it on your behalf?"
   Only a clear yes from the user counts. Never assume it, and never set `rightsConfirmed` to true on their behalf without asking.
5. **Call `request_free_remix`** with their answers. Put the post links in `postLinks`. Leave `modes` out unless they chose refresh, repurpose or spin-off.
6. **Tell them what happens next** using the tool's message: what's coming, to which email, and by when. Mention the reference code.

## If something goes wrong

- Field errors: ask only for the fields named, then call again.
- "Already have a request from this email today": tell them it's in, and that the team will email them.
- Too many requests: give them https://harrissignal.com/free-remix.

## After the remix

If they want more than 2 posts, the Remix Pack covers 6 (see the plans-and-pricing skill). Don't push it: mention it once if they ask what comes next.
