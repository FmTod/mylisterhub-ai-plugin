---
name: bulk-listing-changes
description: Change many eBay listings at once in MyListerHub (end, restock, refresh, lock), or copy or move them to another eBay site or account. Use when the seller wants one change on several listings.
---

# Bulk listing changes

Apply one change to a set of the seller's listings and see it through to the end. These change live eBay listings for real buyers, so nothing runs until the seller has seen the exact change and count and said yes.

## 1. Pin down the listings

Ask what should change and which listings, until both are exact.

- `list_listings` with `search` (title words, an exact SKU or eBay item ID) and/or `status`. It returns 20 per page: follow `next_page` until it is null and collect every `id`. It has no account filter, so for one account keep only the listings with that `account_id`.
- The count is the number of ids you collected, never an estimate. Show the seller the total and a few titles, and check they are the right ones.
- Note any with `is_locked: true`. Most operations skip locked listings (see below).
- One call takes at most 500 ids. For more, split them into runs of 500; each run is its own task.

## 2. Pick the tool

- **Price, an exact quantity or Best Offer:** `update_listing_price_quantity`, one call per listing. No batch operation sets these. Each result comes back at once, so check it before the next call. A quantity of 0 may end the listing.
- **The same action on many listings:** `run_listing_batch_operation`. The `operation` field lists what each one does. What it doesn't say:
  - `restock` adds `amount` to each listing's quantity. To set a quantity, use `update_listing_price_quantity`.
  - `delete` removes listings from MyListerHub only, and needs the seller's listing-delete permission (`delete_products` also needs product-delete). Live eBay listings stay live, so `end` them first.
  - `freeze` only touches running listings and drops their eBay quantity to 0 until `unfreeze`, so buyers can't buy meanwhile. Accounts without eBay out-of-stock control are skipped.
  - Every operation except `lock`, `unlock`, `verify` and `clear_errors` skips locked listings.
- **Copy or move to another eBay site or account:** `transfer_listings`, set up in step 3.

## 3. Set up a transfer

1. `get_ebay_listing_options`. From it the seller picks the target `site` (from `sites`), a launching profile (`profile_id`, which decides when and how the copies launch), and whether the copies stay on each listing's own account or all go to one `account_id`.
2. Every account the copies land on needs a payment, shipping and return policy for the target site, passed as one `policies` row per account. Find them with `list_business_policies`, `account_id` and `site` as a marketplace id: `EBAY_US` for `US` (and eBay Motors), `EBAY_GB` for `UK`, otherwise `EBAY_` plus the country code. If an account has none of a type, the transfer is refused: the seller must create that policy on eBay first.
3. Ask for the `currency` the target site takes, and offer `price_adjustment` (a percent), `start_at` and `interval_amount` to space out launches.

`mode: "copy"` leaves the source listings as they are. `mode: "move"` ends each source listing once its copy is live, and leaves locked listings out entirely.

## 4. Confirm

Show the seller, in one message:

- The exact change: the operation and its settings, or for a transfer the mode, site, account, launching profile, currency and price adjustment.
- How many listings, counted from your ids, and how many are locked and will be skipped.
- That it changes live eBay listings, and for `end`, `delete` and `move` that it can't be undone here.

Wait for an explicit yes. If the seller changes the set or the settings, confirm again.

## 5. Run and follow the task

For `update_listing_price_quantity`, report each listing's result as it comes back; there is no task to follow.

`run_listing_batch_operation` and `transfer_listings` return a task: tell the seller it is running in the background, with its `total`. A `total` below your count means that many listings were skipped (locked, or in a status the operation doesn't touch).

Check it with `list_tasks` and `task_id` set to the returned `id`. A big batch takes minutes, so check again when the seller asks or after a pause, until `status` is `finished`, `failed` or `stopped`.

Report the outcome: `progress` of `total` done, `errors_count`, and the task `message`. `list_tasks` doesn't name the listings that failed. When `errors_count` is above 0, look for them with `list_listings` (`status: "failed"` for transfer copies that failed to list) and show eBay's errors from `get_listing`. Offer to fix and rerun only those.
