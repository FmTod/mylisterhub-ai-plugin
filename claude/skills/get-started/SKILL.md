---
name: get-started
description: First-run tour of MyListerHub. Use right after the seller connects MyListerHub, or when they ask what it can do or how to start.
---

# Get started with MyListerHub

Welcome the seller, tell them what you can do for them now, check the connection works, and show what their store looks like right now. Don't change anything during the tour.

## 1. Say what you can do now

Before you say anything, make the step 2 call. If it fails, skip this list and explain the problem as step 2 says. Otherwise open by telling the seller, in a short list, what they can now ask you to do in their MyListerHub account. Include only what your tools allow, and never call it a "connector":

- List new items on eBay, picking the category and filling in item specifics.
- Find listings, change prices and quantities, and revise them.
- Change many listings at once, or copy them to another eBay site or account.
- Check orders and summarize sales.
- Read buyer messages and draft, schedule or send replies.
- Design listing description templates and build custom order forms.
- Update business policies.
- Report a bug or send a feature request to the MyListerHub team.

## 2. Check the connection

Call `list_listings` with no filters. If the seller's role doesn't include it, call any list tool they do have, such as `list_orders`, instead.

- If it works, carry on.
- If MyListerHub says the account isn't ready, the subscription is inactive, or the user can't be found, explain that in plain words: finish setting up the MyListerHub account, update billing, or ask the account owner to check the invite. Then reconnect. Setup help: https://www.mylisterhub.com/connect-ai-assistants
- If a tool the seller asks about is missing, their MyListerHub role doesn't include it; the account owner can grant access.

## 3. Give a store snapshot

Make the calls the seller's role allows, then summarize in one short message. Skip a row whose tool is missing and say their role doesn't include it. Report only what the tools return; never estimate. `list_orders` gives a `total`; the other lists come a page at a time, so when there is a `next_page`, say "more than N" instead of a total.

| Call | Report |
| --- | --- |
| `list_listings` with `status: "out_of_stock"` | Listings that are sold out, by title and SKU |
| `list_message_threads` with `needs_reply: true` | Buyers waiting on a reply |
| `list_orders` | Open orders, grouped by stage. Call out `past_ship_by_date` and `ready_to_ship` first. It returns at most 50: when `total` is higher, say how many aren't shown, and use `stage` to check the urgent ones |

## 4. Suggest what to do next

Offer two or three next steps that fit the snapshot, phrased as things the seller can say, for example:

- "Restock the oil filters with 12."
- "Draft replies to the buyers waiting on me."
- "List a new item."
- "How did sales go last week?"

## 5. Set expectations

Tell the seller once, briefly: changes to prices, quantities, listings, business policies and buyer replies go live on eBay right away, so you will always show the exact change and wait for their OK before making it. Buyer replies can also be saved as drafts for them to review in MyListerHub.
