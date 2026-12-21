---
name: answer-buyers
description: Work through unanswered eBay buyer messages in MyListerHub, drafting each reply for the seller to approve. Use when the seller asks to answer, reply to or catch up on buyers.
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

## 3. Draft and agree the text

Draft a short, friendly reply in the seller's voice, under 2000 characters, that answers with the facts you found. Don't offer refunds, returns, discounts or deadlines the seller hasn't agreed to; refunds happen in eBay or MyListerHub, not here.

Show the draft and ask the seller what to do with it:

- **Send now:** after an explicit yes, `reply_to_message_thread`.
- **Send later:** ask the time and their timezone, then `reply_to_message_thread` with `send_at`.
- **Review in MyListerHub:** `save_message_draft`. Nothing is sent; the seller edits or sends it from the thread's reply box. It replaces any draft already on the thread, images included, so ask first when step 2 found one.

## 4. Send a saved draft

When the seller asks you to send a draft saved in MyListerHub, `get_message_thread` and show them the draft as it stands now, since they may have edited it. After their yes, call `get_message_thread` again right before `send_message_draft` (with `send_at` to schedule): it sends whatever the draft says at that moment, images included. If the text or images changed since the seller approved, show the new version and ask again.

To stop a scheduled reply, `cancel_scheduled_reply`. The draft stays, and a scheduled thread refuses `save_message_draft` until you cancel.

Confirm what happened (sent, scheduled for when, or saved), then move to the next thread.
