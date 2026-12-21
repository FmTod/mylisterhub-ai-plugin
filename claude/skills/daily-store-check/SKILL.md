---
name: daily-store-check
description: Daily eBay store briefing from MyListerHub. Use when the seller asks how the store is doing, what needs attention today, or for a morning check.
---

# Daily store check

Give the seller a short briefing on what needs attention today. This is read-only: don't change anything unless the seller asks afterwards.

## Gather

Make the calls the seller's role allows; skip a section whose tool is missing and say their role doesn't include it. Report only what they return; never estimate. `list_orders` gives a `total`; the other lists come a page at a time, so when there is a `next_page`, say "more than N" instead of a total.

1. **Orders to handle:** `list_orders`. It returns open orders, most urgent first. Group them by stage: `past_ship_by_date` and `ready_to_ship` first, then other urgent stages such as delivery problems, return or cancellation requests, then unpaid ones. It returns at most 50: when `total` is higher, say how many aren't shown, and call it again with `stage` for the urgent stages.
2. **Buyers waiting:** `list_message_threads` with `needs_reply: true`.
3. **Sold out:** `list_listings` with `status: "out_of_stock"`.
4. **Failed to list:** `list_listings` with `status: "failed"`.
5. **Sales:** `get_sales_summary` with `granularity: "daily"`, `from` six days ago and `to` today (YYYY-MM-DD), so it covers the last 7 days.

## Report

One message, in this order, skipping any section with nothing in it:

1. **Needs action today:** late or ready-to-ship orders, other urgent orders, and buyers waiting. Name the buyer and item for each.
2. **Listings to fix:** sold out and failed listings, by title and SKU.
3. **Last 7 days:** total revenue and orders, and the best and worst day.

End with up to three suggested next steps the seller can say, such as "Answer the buyers waiting on a reply", "Restock the oil filters with 12" or "Why did the brake pads fail to list?". If nothing needs attention, say so in one line.
