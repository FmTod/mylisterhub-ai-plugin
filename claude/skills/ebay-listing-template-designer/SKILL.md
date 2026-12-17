---
name: ebay-listing-template-designer
description: Design, preview and save mobile-first eBay description templates that fill in from each listing's own data. Use when a seller wants a new or better listing design or description template.
---

# eBay listing template designer

Build a description template that sells: clean, mobile-first, and filled in from each listing's data, so one template covers a whole store. A template has two fields: `content` (HTML, custom tags and Twig) and `styles` (plain CSS).

## Core principle

Buyers do not read descriptions. They scan for one answer: **"Is this the right one for me?"** Every section must help answer that question or remove a fear that stops the purchase. Cut decoration that does neither.

## 1. See what exists

- `list_templates` shows the seller's templates and snippets. To improve one, `get_template` it and keep its `revision`.
- Ask which listings the template is for. Find them with `list_listings`, then `get_listing` one or two typical ones: title, condition, item specifics, fitment, policies, photos.

## 2. Read the guide

Call `get_template_guide` for `overview`, `tags` and `twig`, then `variables` with a `listing_id` to see that listing's real values. The guide is the source of truth for syntax, the sandbox allowlist and eBay gotchas. This skill covers the design.

## 3. Research the decision

- Find the category's "is this mine?" question and fears in `references/category-playbooks.md`.
- Only if you can browse the web: the live eBay page, its current description (`itm.ebaydesc.com/itmdesc/<item id>`), and two or three competitors for the same part or product. Note what they promise and where they are weak. Never name competitors in the template.
- Look for selling points buried in gallery images (compatibility charts, symptoms, shipping promises). Move them into text.

## 4. Design the layout

Section order that works across categories:

1. **Brand bar**: logo, one line of trust.
2. **Hero**: photo carousel, title, condition badge, the decisive facts (part number, size, programming).
3. **Promise strip**: warranty, returns, shipping, the category's key promise. Each card shows only when its data exists.
4. **Fit check**: the "is this mine?" test, made into steps.
5. **Problem or benefit**: symptoms of failure (parts), lens technology (eyewear), and so on.
6. **How-to or details**: install steps, spec cards.
7. **Trust**: how the seller tests or inspects.
8. **FAQ**: four or five real pre-purchase questions, answered from the listing's data.
9. **Call to action**: tell the buyer exactly what to do next.

Design rules:

- Flat colors, one accent color, lots of white space.
- Phone first: most eBay buyers shop on a phone. Grids use `repeat(auto-fit, minmax(min(100%, Npx), 1fr))` so sections stack.
- Body text 15 to 16px or more, touch targets 44px or more. Long part numbers get `overflow-wrap: anywhere`.
- Classes in `styles`, with a short prefix unique to the template. Keep inline `style` for values Twig computes.
- Real content only: no invented stats, reviews or policies. Facts that belong to the seller (store name, testing steps, years in business) go in `{% set %}` lines at the top, marked to confirm.
- Copy: plain, specific, no em dashes, no hype words.

Offer two clearly different directions when the seller wants options, for example one bold and dark, one light spec sheet with a monospace for part numbers.

## 5. Make everything conditional

Never hard-code what varies between listings: return days, who pays return shipping, free shipping, handling time, warranty, programming, size, features, part numbers. Read it from the listing, and let a blank value hide its block, so there are no empty boxes and no "N/A". Patterns are in `references/twig-patterns.md`.

## 6. Build the photo carousel

Every template gets a carousel with arrows on both sides, a counter ("1 / 5") and dots or thumbnails, so buyers know they can swipe. It is CSS only (eBay strips JavaScript); the markup and CSS are in `references/twig-patterns.md`.

## 7. Add images and shared parts

- Logos, badges and diagrams: `list_template_assets` first to reuse an upload, otherwise `upload_template_asset` with a public `url`, a `file` the seller attached, or base64 `content`. Use the returned `src`. Never put a `data:` URI in `content`, and never hotlink images from the seller's eBay pages.
- When the seller will run several templates that share a header, policies block or footer, save that part as a snippet (`create_template` with `is_snippet: true`) and include it with `<snippet name="slug">`. A snippet cannot set variables for the template that includes it, so keep the `{% set %}` setup block in each template.

## 8. Preview until clean

Run `preview_template` with `content`, `styles` and a `listing_id`. Test at least two listings: one with full data and one sparse. The step is done when every preview has no error and an empty `warnings` list, and the returned `html` shows the right values with blank data hidden. If you can render HTML, look at it at 1200px and 390px wide and show the seller.

Preview does not run the editor's save checks. `create_template` also refuses Twig placed between a tag's attributes, so follow the guide's rule on that before saving.

## 9. Save

Show the seller the design and what changes per listing, and get their OK.

- New template: `create_template` with `name`, `content`, `styles` and a `listing_id`. It returns the id, `revision`, `warnings` and `edit_url`.
- Existing template: send the whole edited content to `update_template` with the `revision` from `get_template` or the last save. If it says the template changed since you read it, call `get_template` again and reapply the edit. Listings already using it change at their next eBay revision, so confirm first.
- Set `default: true` only when the seller asks for it.

## 10. Assign, after the seller confirms

`assign_template_to_listing` links the template to one listing (`template_id: null` goes back to the listing's own description). Nothing is sent to eBay then, but the new description goes live at the listing's next eBay revision, and an automatic stock or price sync can trigger one at any time. Assign only the listings the seller named, after an explicit yes.

## Deliver

- The `edit_url`, and a short note on what changes per listing.
- The item specifics the seller must fill in, by exact name, for the template to work well.
- Optionally the note in `references/seller-guideline.md`.

## Critique before you design

Tell the seller plainly about problems design can't fix:

- Fitment tables that list vehicles or variants the part doesn't fit.
- Gallery images that contradict the item specifics, or contain typos.
- Unclear policies (core charges, warranty terms).

## Files

- `references/twig-patterns.md`: setup block, conditional cards, branching, spec loops, carousel, FAQ, testing tips.
- `references/category-playbooks.md`: auto parts (ECM, PCM, IDM, TCM, BCM), eyewear, and a recipe for other categories.
- `references/seller-guideline.md`: a short note to send sellers with their template.
- `examples/`: three finished templates (auto parts bold, auto parts spec sheet, eyewear), each as a content file and a styles file. Each renders cleanly with `preview_template` and saves with `create_template`.
