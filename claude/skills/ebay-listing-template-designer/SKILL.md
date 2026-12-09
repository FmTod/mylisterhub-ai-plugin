---
name: ebay-listing-template-designer
description: Design mobile-first eBay listing description templates with MyListerHub Twig logic and photo carousels. Use when a seller asks for a listing design or description template.
---

# eBay Listing Template Designer

Build eBay listing description templates that sell: clean, mobile-first, and filled in automatically from each listing's own data, so one template covers a seller's whole store.

The deliverable is usually two things:
1. A **visual design** (desktop and phone) the seller can review, usually on a design canvas.
2. A **MyListerHub template** (a `content` field with HTML and Twig, plus a `styles` field with CSS) that renders the design for every listing.

## Core principle

Buyers do not read descriptions. They scan for one answer: **"Is this the right one for me?"** Every section must help answer that question or remove a fear that stops the purchase. Decoration that does neither is cut.

## Workflow

### 1. Research the seller's listing
- Fetch the eBay item page: title, price, condition, item specifics, fitment or compatibility, policies, photos, seller stats.
- Fetch the description iframe (`itm.ebaydesc.com/itmdesc/<item id>`) to see the current description. It is often thin, which is the opportunity.
- Look at the gallery images. Sellers often bury key selling points (symptoms, compatibility charts, shipping promises) inside images where they can't be searched or scanned.
- Note the seller's logo and brand colors from their store page.

### 2. Research two or three competitors
- Search eBay for the same part number or product type.
- Note what competitors promise (warranty, returns, core charge, programming) and where their presentation is weak: walls of part numbers, vague warranties, conflicting data, no fit guidance.
- Never name competitors in the template itself.

### 3. Find the category's decision questions
Ask: what does a buyer need to confirm before buying, and what are they afraid of? See `references/category-playbooks.md` for worked examples (auto parts, eyewear) and a recipe for any other category.

### 4. Design the layout
Section order that works across categories:
1. **Brand bar**: logo, one line of trust (years selling, specialty).
2. **Hero**: photo carousel plus title, condition badge, the key feature badges, and the decisive facts (part number, size, programming).
3. **Promise strip**: warranty, returns, shipping, and the category's key promise (for example "Plug and play"). Each card shows only if the data exists.
4. **Fit check**: the category's "is this mine?" test, made into steps.
5. **Problem or benefit section**: symptoms of failure (parts), lens technology (eyewear), and so on.
6. **How-to or details**: install steps, spec cards.
7. **Trust section**: how the seller tests or inspects.
8. **FAQ**: four or five real pre-purchase questions, answered from the listing's data.
9. **Closing call to action**: tell the buyer exactly what to do next.

Design rules:
- Flat colors, no gradients. One accent color. Lots of white space.
- Phone first: most eBay buyers shop on a phone. Use `repeat(auto-fit, minmax(min(100%, Npx), 1fr))` grids so sections stack.
- Body text at least 15 to 16px on phone, touch targets at least 44px.
- Fonts from Google Fonts, linked at the top of `content`.
- Real content only. No invented stats, reviews or policies. Missing facts become clear placeholders like `[CONFIRM WITH SELLER]`.
- Copy: plain, specific, no em dashes, no hype words.

Offer two clearly different directions when the seller wants options (for example, one bold and dark, one light "spec sheet" with cards and a monospace for part numbers).

### 5. Make everything conditional
Never hard-code anything that varies between listings: return days, who pays return shipping, free shipping, handling time, warranty, programming, size, features, part numbers. Read them from the listing. Anything blank hides itself, so no empty boxes and no "N/A". See `references/twig-patterns.md`.

Show the design with one real listing's values, and add a note beside the design listing every dynamic rule so the seller understands what changes per listing.

### 6. Build the photo carousel
Every template gets a carousel with **arrows on both sides**, a counter ("1 / 5") and dots or thumbnails, so buyers know they can swipe. eBay strips JavaScript, so it must be CSS-only (hidden radio inputs plus labels). The pattern is in `references/twig-patterns.md`.

### 7. Validate
- Render the design at 1200px and 390px wide and look at it. Check nothing overflows or wraps badly (long part numbers need `overflow-wrap: anywhere`).
- Run the Twig through MyListerHub's `preview_template` against a real listing (it saves nothing). Fix every error and warning.
- Only use allowed Twig filters (see the patterns file). A disallowed filter fails validation.

### 8. Deliver
- The design link, and the template as two files: content and styles.
- A short note on what changes per listing, and which item specifics the seller must fill in for the template to work well.
- Optionally the seller guideline in `references/seller-guideline.md`.
- Do not save or assign templates to a seller's live listings without explicit confirmation: the description goes out on the next revise.

## Critique before you design

Be direct with the seller about problems design can't fix, for example:
- Fitment tables that include vehicles or variants the part doesn't fit.
- Gallery images that contradict the item specifics.
- Typos in images.
- Policies that are unclear (core charges, warranty terms).

## Files

- `references/twig-patterns.md`: variables, the conditional setup block, carousel markup and CSS, spec loops, gotchas.
- `references/category-playbooks.md`: auto parts (ECM, PCM, IDM, TCM, BCM), eyewear, and a recipe for new categories.
- `references/seller-guideline.md`: a short note to send sellers with their template.
- `examples/`: three finished MyListerHub templates (auto parts bold, auto parts spec sheet, eyewear), each as a content file and a styles file.
