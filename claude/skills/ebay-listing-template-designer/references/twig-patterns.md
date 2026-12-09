# MyListerHub template patterns

A MyListerHub template has two fields: `content` (HTML, custom tags and Twig) and `styles` (plain CSS, no `<style>` wrapper). Read `get_template_guide` (overview, tags, twig, variables) before building, and check output with `preview_template`.

## Hard rules

- **No JavaScript.** eBay strips `<script>`, `on*` handlers and `javascript:` URLs. Interactivity is pure CSS (radios plus `:checked ~`, or `<details>`).
- **Allowed filters only:** escape, format_currency, format_date, format_datetime, format_number, format_time, json_encode, round, upper, lower, title, replace, length, split, join, keys, trim, regex_replace, format_shipping_service, image_to_base64. Functions: max, min, date, include, shipping_service_name, shipping_service_days, public_template_url. `slice`, `capitalize`, `first` and others are NOT allowed.
- Operators, ternaries (`a ? b : c`, `a ? b`), `??`, `matches`, `in`, `~` and tests (`is filled`, `is empty`, `is defined`) all work.
- Undefined variables render empty; a typo fails silently, so preview.
- Variables are HTML-escaped and `raw` is blocked.
- Put a Google Fonts `<link>` at the very top of `content`. CSS goes in `styles`.
- Avoid `ad` or `promo` in class names (ad blockers hide them).
- In Twig regex strings, escape backslashes: `'/\\D+/'`.

## Key variables

- `item.title`, `item.condition`, `item.fixed_price` (format with `format_currency(item.currency)`)
- `images.urls` (list), `images.count`
- `custom_attributes['Name']`: item specifics, by exact eBay name
- `return_policy.details.returns_accepted` (bool), `.return_period` (for example "30 Days"), `.return_shipping_cost_payer` ("SELLER" or "BUYER")
- `shipping_policy.details.handling` (days), `shipping_policy.details.domestic_shipping.shipping_services` (each has `freeShipping`, `shippingServiceCode`)
- `<compatibility-list group="model" layout="list" limit="12"></compatibility-list>`: the listing's fitment, renders nothing if none
- `<custom-attributes columns="2"></custom-attributes>`: every filled item specific

## Setup block (top of content)

```twig
{% set ca = custom_attributes %}
{% set rp = return_policy.details %}
{% set svcs = shipping_policy.details.domestic_shipping.shipping_services ?? [] %}
{% set freeship = svcs|length > 0 and svcs[0].freeShipping %}
{% set hd = shipping_policy.details.handling ?? 0 %}
{% set retok = rp.returns_accepted ?? false %}
{% set days = rp.return_period|regex_replace('/\\D+/', '') %}
{% set sellerpays = (rp.return_shipping_cost_payer ?? '')|upper == 'SELLER' %}
{% set w = ca['Manufacturer Warranty'] ?? '' %}
{% set showw = w is filled and not (w matches '/unspecified|^no/i') %}
{% set wl = w|regex_replace('/\\s*years?\\b/i', '-year')|lower %}
```

## Conditional promise cards

```twig
{% if showw %}<div class="card"><b>{{ wl }} warranty</b></div>{% endif %}
{% if retok %}<div class="card"><b>{{ days }}-day returns</b>
  {% if sellerpays %}We pay return shipping{% else %}Easy returns{% endif %}</div>{% endif %}
<div class="card"><b>{% if freeship %}Free shipping{% else %}Fast shipping{% endif %}</b>
  {% if hd > 0 %}Ships in {{ hd }} business day{{ hd > 1 ? 's' }}{% endif %}</div>
```

Note: `handling` is one number, so the template can say "Ships in 3 business days" but not a range like "1 to 3".

## Branching on item specifics or the title

```twig
{% set pr = (ca['Programming Required'] ?? '')|lower %}
{% set plug = pr == 'no' %}
{% set vin = (ca['VIN Required'] ?? '')|lower == 'yes' or pr == 'yes' %}
{% set t = item.title|lower %}
{% set kind = t matches '/idm|ficm|injector driver/' ? 'idm'
  : (t matches '/tcm|transmission/' ? 'tcm'
  : (t matches '/bcm|tipm|body control/' ? 'body' : 'ecm')) %}
```

Item specific names must match exactly. Sellers who name a specific differently will see that block hide, so tell them which names the template expects.

## Numbers from specifics

```twig
{% set lw = (ca['Lens Width'] ?? '')|regex_replace('/[^0-9.]/', '') %}
{% set fit = lw is empty ? '' : (lw < 50 ? 'Small' : (lw <= 54 ? 'Medium' : 'Large')) %}
{% set mark = lw is empty ? 50 : max(4, min(96, ((lw - 44) / 18 * 100)|round)) %}
```

## Spec cards for filled specifics only

```twig
{% for k in ['Frame Color','Lens Color','Frame Material','Style'] %}
  {% if (ca[k] ?? '') is filled %}<div class="spec"><small>{{ k }}</small>{{ ca[k] }}</div>{% endif %}
{% endfor %}
```

## CSS-only carousel with side arrows

Content:

```twig
<div class="g">
{% for u in images.urls %}<input type="radio" name="gr" id="g{{ loop.index }}"{% if loop.first %} checked{% endif %}>{% endfor %}
<div class="g-v">{% for u in images.urls %}<div class="g-s g-s{{ loop.index }}">
  <img src="{{ u }}" alt="{{ item.title }} photo {{ loop.index }}">
  {% if images.count > 1 %}
  <label class="g-a g-p" for="g{{ loop.first ? images.count : loop.index - 1 }}" aria-label="Previous photo">‹</label>
  <label class="g-a g-n" for="g{{ loop.last ? 1 : loop.index + 1 }}" aria-label="Next photo">›</label>
  <span class="g-c">{{ loop.index }} / {{ images.count }}</span>
  {% endif %}</div>{% endfor %}</div>
{% if images.count > 1 %}<div class="g-t">{% for u in images.urls %}<label for="g{{ loop.index }}" class="g-t{{ loop.index }}"><img src="{{ u }}" alt=""></label>{% endfor %}</div>{% endif %}
</div>
```

Styles (generate the `:checked` selectors for 1 to 24):

```css
.g{position:relative}.g>input{position:absolute;opacity:0;pointer-events:none}
.g-v{position:relative;overflow:hidden;border-radius:16px}
.g-s{display:none;position:relative;padding-top:75%}
.g-s img{position:absolute;top:0;left:0;width:100%;height:100%;object-fit:contain}
.g-a{position:absolute;top:50%;margin-top:-24px;width:48px;height:48px;border-radius:50%;background:#fff;box-shadow:0 4px 14px rgba(0,0,0,.2);display:flex;align-items:center;justify-content:center;cursor:pointer}
.g-p{left:12px}.g-n{right:12px}
#g1:checked~.g-v .g-s1,#g2:checked~.g-v .g-s2 /* … to 24 */{display:block}
#g1:checked~.g-t .g-t1,#g2:checked~.g-t .g-t2 /* … to 24 */{border-color:#111}
```

Use `padding-top` boxes, not `aspect-ratio` (older WebKit on eBay ignores it). Use a unique class prefix per template so two templates never clash.

## FAQ accordion

```html
<details><summary>Do I need to send my VIN?</summary><div>…</div></details>
```

With `details summary{list-style:none}` and a `+` / `−` marker via `summary:after` in styles.

## Testing tip

`preview_template` renders unsaved content against a listing. Test a compact version holding just the setup block and the risky logic (ternaries, regex, loops) and print the computed values, for example `kind={{ kind }} days={{ days }}`.
