---
name: build-an-order-form
description: Build or edit a custom order form in MyListerHub, the questions a seller fills in per item on a direct order. Use when the seller wants a new order form or to change one.
---

# Build an order form

A custom order form is the set of questions the seller answers for one item line on a direct order they create in MyListerHub, such as ring size, engraving text or metal. Answers are saved on that order line under each field's `name`, and top-level single-value fields also become variables in direct order templates.

## 1. Understand what to collect

Ask what the form is for and what the seller needs to know to fulfil that item. For each piece, settle: the question wording, whether it's required, a fixed list of choices or free text, and whether it only applies after another answer (for example karat only when the metal is gold). If they're changing an existing form, `list_forms` to find it.

## 2. Read the guide, then draft

Call `get_form_builder_guide` before drafting. It is the authority on element types, `name` rules, validation, conditions, generated values and limits. Map each question to the closest type there.

When editing, call `get_form` and work from the `elements` it returns. `update_form` replaces the whole form, so send back the full edited list plus `name`, never just the changed fields.

## 3. Keep keys stable

A field's `name` and its option `value`s are the keys saved answers live under. Orders keep their old answers when the form changes, but:

- Renaming or removing a field hides its answer on existing order lines, and templates printing that name go blank on new orders.
- Renaming an option value makes that saved answer invalid, so the order can't be saved until it's re-picked.
- A new required field must be filled the next time an existing order using the form is saved.
- Renaming a `generated` field with a `{counter}` starts its numbering again from 1.

To reword a question, change `label` and leave `name` alone. If a key really must change, tell the seller what it does to existing orders first.

## 4. Confirm in plain words

Show the seller the form as a list they can read, not JSON: each question, its type in words ("pick one of Gold, Silver"), required or optional, and when it shows. When editing, say what changed and call out any of the step 3 effects. Wait for an explicit yes.

## 5. Save and fix errors

Call `create_form` or `update_form`. A validation error saves nothing; each message names the element by its label and says what is wrong. Fix every element it lists against the guide and resend the whole definition. Ask the seller only when the fix changes what they agreed to.

## 6. Hand over

Give the seller the `edit_url` from the result to review the form in MyListerHub. To use it: when creating a direct order, pick the form in the item line's **Form** dropdown and fill in the answers. Forms aren't attached to eBay listings. If the link won't open or there's no Form dropdown, custom forms aren't switched on for the account yet; the seller can ask MyListerHub support to enable them.
