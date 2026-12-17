---
name: fix-item-specifics
description: Get a product's or listing's eBay item specifics right. Use when eBay refuses an item for a missing or invalid item specific, a value is wrong, or the seller wants one kept off eBay.
---

# Fix item specifics

An item specific reaches eBay from one **source**: the place MyListerHub reads its value from. Find the source, fix it there, confirm, then push it live. Never invent a value: ask the seller.

## 1. Find the source

1. From a listing, call `get_listing` for its `product_id` and its eBay `errors`. Item specifics are fixed on the product.
2. `get_product`. Compare `item_specifics` (what the product holds) with `item_specifics_sent_to_ebay` (what eBay gets). If `ebay_category` is null, pick one with `find_ebay_categories` first.
3. `get_ebay_category_item_specifics` with the product's `category_id`. For each specific in question, read `required`, `values`, `only_listed_values` and `set_with`, which is its source. Note `category_mapping` and `category_mapping_needed`.

## 2. Pick the fix

Take the first row that matches:

| Situation | Fix |
| --- | --- |
| Seller wants it off eBay | `set_excluded_item_specifics` `excluded: true` with the name `get_product` lists. |
| `set_with.custom_attribute` | `update_product` `custom_attributes` with exactly that name. |
| `set_with.product_field` | `update_product` that field, such as `brand`. If `update_product` has no such argument, ask the seller to set it on the product in MyListerHub. |
| `set_with` has only `default` | The value is fixed for the whole category. Tell the seller to change it in the category's mapping in MyListerHub. |
| `set_with` null, `category_mapping` false | The seller has hidden it. Unhide it with `set_excluded_item_specifics` `excluded: false`, then set the value. |
| `set_with` null, `category_mapping_needed` false | The mapping only filters. Offer to remove it (step 3). |
| `set_with` null, `category_mapping_needed` true | `add_ebay_category_item_specific`, then set the value with `update_product`. |

- When `only_listed_values` is true, the value must be one of `values`. That list is cut at 50, so if the seller's value isn't there, try it: `update_product` rejects a value eBay won't take.
- A required specific can't be hidden: eBay refuses the item without it. Say so and ask for a value instead.
- Never suggest creating a category mapping, for hiding or anything else.

## 3. Confirm what reaches beyond this item

Three fixes change more than this product. Spell out the reach and wait for an explicit yes before each:

- `set_excluded_item_specifics`: every product and listing that has that specific.
- `add_ebay_category_item_specific`: every product in that category.
- Removing a mapping: call `preview_ebay_category_mapping_removal` with the `category_ids`. Show the seller `item_specifics_newly_sent` (and the total count): these start going to eBay. Hide the ones they want off with `set_excluded_item_specifics`, preview again, and only then pass `removable_category_ids` to `remove_ebay_category_mappings`.

## 4. Check, then push live

1. `get_product` again: the specific now shows in `item_specifics_sent_to_ebay` with the right value, or is gone if hidden.
2. Not yet on eBay: `check_product_for_ebay` until `ready` is true, then list as usual.
3. Live listings change only on their next revise. List the affected live listings from `get_product`, tell the seller each one will be overwritten on eBay with MyListerHub's details, and on a yes call `revise_listing` for each. Listings update from the product in the background, so give it a minute after `update_product` before revising.
4. A listing eBay refused: `list_product_on_ebay` again.

If `get_listing` still shows the same error after a revise, or the listing has `is_locked` true, the listing keeps its own item specifics and won't follow the product. Send the seller to its `url` to fix it in MyListerHub.
