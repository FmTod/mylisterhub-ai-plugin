---
name: list-an-item
description: Guided new eBay listing through MyListerHub. Use when the seller wants to list, sell or post a new item on eBay.
---

# List an item on eBay

Walk the seller from a description of an item to a live eBay listing. Never guess a fact about the item: ask.

## 1. Collect the details

Ask for anything missing, in one message:

- What the item is: title, brand, part number or model, condition.
- Price and quantity.
- Photos: at least one, since eBay won't list without it. Public `https` links work, and so do photos the seller attaches in the chat.
- Where it ships from, unless it's their usual shop address.

## 2. Pick the category and item specifics

1. `find_ebay_categories` with a short description of the item. If the top matches are close, show the best two or three and let the seller choose.
2. `get_ebay_category_item_specifics` for that category. Put each value where its `set_with` says: a `custom_attribute` goes in `custom_attributes` under that name, a `product_field` in that `create_product` argument. When `only_listed_values` is true, pick from `values`. Ask for any required value you don't have; never invent one.
3. An aspect with `set_with` null never reaches eBay, so don't fill it. If it is required, or the seller wants it sent, follow the tool's guidance and ask the seller before changing their mapping or exclusions.
4. If the seller wants a store category, find its id with `list_store_categories`. If theirs is missing, `refresh_store_categories` for that account once, then list again.

## 3. Choose where it lists

`get_ebay_listing_options`. Listing needs an `account_id` and a launching `profile_id` from it. Ask the seller only where there is a real choice: more than one account or profile, or a format or policy other than the defaults.

## 4. Create and check

1. `create_product` with the details, category, item specifics and photos. Leave out the ship-from when the seller said it's their shop address: a single shop address is filled in. If the result has no `city` or `zip`, ask and set them with `update_product`.
2. `check_product_for_ebay` with the account, site, format and policies you'll list with. Nothing goes live in this step. Until `ready` is true, fix each error with `update_product` and check again, asking the seller when a fix needs information you don't have. Mention any warnings.

## 5. Confirm, then list

Show the seller a summary: title, category, condition, price, quantity, ship-from, photo count, account and policies. Say it will go live to buyers on eBay. Wait for an explicit yes.

Then `list_product_on_ebay` with the same choices. Listing is queued, so don't call it again: about a minute later, `get_product` to find the new listing, then `get_listing` for its status and any errors eBay returned. If eBay refused it, fix the product with `update_product`, check again, and after the seller's OK list it again.
