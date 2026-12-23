---
name: answer-buyers
description: Draft and send replies to eBay buyers, saving each draft in MyListerHub. Use when the seller asks to draft, write or send a reply to a buyer message, or to catch up on buyers.
---

# Answer buyers

Help the seller clear buyer messages one thread at a time. A sent reply can't be unsent, so nothing is sent or scheduled until the seller approves the exact text.

## 1. Find who is waiting

`list_message_threads` with `needs_reply: true`. List them briefly: buyer, item and what they're asking. If the seller named a buyer or item, pass `search` (item or subject words, or the buyer's exact eBay username) and go straight to that thread.

## 2. Read and look up the facts

For each thread:

1. `get_message_thread`. If the latest buyer message already has a `draft` or a `reply_scheduled_at`, tell the seller before writing anything: someone may have started on it.
2. Look up what the answer depends on rather than guessing:
   - Shipping or tracking: `list_orders` with the buyer's username as `search`, then `get_order`. `list_orders` only holds open orders; when the order isn't there, ask the seller.
   - Fit, specs or stock: `list_listings` with the thread's `item_id` (the eBay item ID) or the title, then `get_listing`.

If the facts don't answer the question, such as a fitment the listing doesn't state, ask the seller instead of drafting a guess.

## 3. Save the draft, then ask

Write a short, friendly reply in the seller's voice, under 2000 characters, that answers with the facts you found. Don't offer refunds, returns, discounts or deadlines the seller hasn't agreed to; refunds happen in eBay or MyListerHub, not here.

Save it with `save_message_draft` as soon as it's written, before you show it. Saving sends nothing, so it needs no approval, with one exception: it replaces the thread's current draft, images included, so when step 2 found a draft you didn't write, ask before replacing it. If a reply is scheduled, ask before `cancel_scheduled_reply`; the thread refuses a new draft until then.

Then show the seller the saved text, say it's in the thread's reply box in MyListerHub, and ask which they want:

- **Change it:** `get_message_thread` first, to build on any edits they made in MyListerHub, then save the new text with `save_message_draft`, show it and ask again. Saving drops attached images, so if they added any, ask whether to go ahead or let them edit it there.
- **Send it:** now, or later at a time and timezone they give. Go to step 4.
- **Leave it as a draft:** nothing more to do; they can edit or send it in MyListerHub.

When the seller asked for drafts on several threads, save them all, then show them together and ask once which to change, send or leave.

## 4. Send the draft

The seller may have edited the draft in MyListerHub, and `send_message_draft` sends whatever it says at that moment, images included. So call `get_message_thread` right before sending. If the draft matches what the seller approved, call `send_message_draft`, with `send_at` to schedule. If it doesn't, or they haven't seen it yet, show it and get their yes first.

To stop a scheduled reply, `cancel_scheduled_reply`. The draft stays.

Confirm what happened (sent, scheduled for when, or left as a draft), then move to the next thread.
