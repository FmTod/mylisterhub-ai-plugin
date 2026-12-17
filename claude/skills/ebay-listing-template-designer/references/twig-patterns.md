# Template patterns

Design patterns that work in a MyListerHub description template. For syntax, the allowed tags, filters and functions, the custom tags and the eBay gotchas, read `get_template_guide` (topics `overview`, `tags`, `twig`). Check each variable path against `get_template_guide` topic `variables` with a real `listing_id`: an undefined path renders empty, so a typo fails silently.

## Setup block

Put it right under the Google Fonts `<link>`, at the top of `content`. Seller facts come first, marked so nobody ships a placeholder.

```twig
{# Seller facts: confirm each one with the seller. logo is the src from upload_template_asset. #}
{% set store = 'Your Store' %}
{% set logo = '' %}
{% set ca = custom_attributes %}
{% set rp = return_policy.details ?? {} %}
{% set svcs = shipping_policy.details.domestic_shipping.shipping_services ?? [] %}
{% set freeship = svcs|length > 0 and svcs[0].freeShipping %}
{% set hd = shipping_policy.details.handling ?? 0 %}
{% set retok = rp.returns_accepted ?? false %}
{% set days = (rp.return_period ?? '')|regex_replace('/\\D+/', '') %}
{% set sellerpays = (rp.return_shipping_cost_payer ?? '')|upper == 'SELLER' %}
{% set w = ca['Manufacturer Warranty'] ?? '' %}
{% set showw = w is filled and not (w matches '/unspecified|^no/i') %}
{% set wl = w|regex_replace('/\\s*years?\\b/i', '-year')|lower %}
```

`return_period` can be a number (`30`) or text (`"30 Days"`); the regex handles both. In Twig regex strings, escape backslashes: `'/\\D+/'`.

## Conditional promise cards

```twig
{% if showw %}<div class="x-card"><b>{{ wl }} warranty</b></div>{% endif %}
{% if retok %}<div class="x-card"><b>{{ days }}-day returns</b>
  <span>{% if sellerpays %}We pay return shipping{% else %}Easy returns{% endif %}</span></div>{% endif %}
<div class="x-card"><b>{% if freeship %}Free shipping{% else %}Fast shipping{% endif %}</b>
  {% if hd > 0 %}<span>Ships in {{ hd }} business day{{ hd > 1 ? 's' }}</span>{% endif %}</div>
```

`handling` is one number, so the template can say "Ships in 3 business days" but not a range like "1 to 3".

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

Item specific names must match exactly. A seller who names a specific differently sees that block hide, so tell them which names the template expects.

## Lists of copy

Keep repeated copy in a hash or list and loop, instead of repeating markup per branch:

```twig
{% set symptoms = {
  idm: ['Hard to start in the cold', 'Rough idle or misfires'],
  ecm: ['No start, or cranks but will not run', 'Stalling or rough idle']
} %}
<ul class="x-ticks">{% for s in symptoms[kind] %}<li>{{ s }}</li>{% endfor %}</ul>
```

Style the bullets in `styles` (`.x-ticks li:before{content:"\2713"}`) rather than repeating an icon per item.

## Numbers from specifics

```twig
{% set lw = (ca['Lens Width'] ?? '')|regex_replace('/[^0-9.]/', '') %}
{% set fit = lw is empty ? '' : (lw < 50 ? 'Small' : (lw <= 54 ? 'Medium' : 'Large')) %}
{% set mark = lw is empty ? 50 : max(4, min(96, ((lw - 44) / 18 * 100)|round)) %}
<div class="x-marker" style="left: {{ mark }}%"></div>
```

A computed value is the one case for an inline `style`; Twig goes inside the attribute's quotes.

## Spec cards for filled specifics only

```twig
{% for k in ['Frame Color', 'Lens Color', 'Frame Material', 'Style'] %}
  {% if (ca[k] ?? '') is filled %}<div class="x-spec"><small>{{ k }}</small>{{ ca[k] }}</div>{% endif %}
{% endfor %}
```

To show every filled specific without picking names, use the `<custom-attributes>` tag. For fitment, use `<compatibility-list>`, and hide its heading when there is none: `{% if compatibility|length > 0 %}…{% endif %}`.

## CSS-only carousel with side arrows

The built-in `<image-gallery>` has no counter, and its arrows are Font Awesome icons the layout does not load. This hand-built one has arrows, a counter and thumbnails. Content:

```twig
<div class="g">
{% for u in images.urls %}{% if loop.first %}<input type="radio" name="gr" id="g{{ loop.index }}" checked>{% else %}<input type="radio" name="gr" id="g{{ loop.index }}">{% endif %}{% endfor %}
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

The `checked` radio is a whole tag inside `{% if %}`: Twig between a tag's attributes (`<input{% if loop.first %} checked{% endif %}>`) is refused on save.

Styles (write the `:checked` selectors out for 1 to 24):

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

Use `padding-top` boxes for the photo frame, as the guide's gotchas explain. Give each template its own class prefix (`g`, `v1g`, `eg`) so a snippet's styles never clash with it.

## FAQ accordion

Use `<details>` when answers depend on the listing, since each item can sit inside its own `{% if %}`:

```twig
{% if retok %}<details><summary>What if it does not fit?</summary><div>Return it within {{ days }} days.</div></details>{% endif %}
```

```css
details summary{list-style:none}details summary::-webkit-details-marker{display:none}
details summary:after{content:"+";float:right}details[open] summary:after{content:"\2212"}
```

The built-in `<faq>` tag takes its items as JSON in one attribute, so an item cannot hide per listing, and its icons are Font Awesome, which the layout does not load.

## Testing tip

`preview_template` renders unsaved content against a listing. To debug risky logic (ternaries, regex, loops), preview just the setup block plus a line that prints the computed values, for example `kind={{ kind }} days={{ days }} hd={{ hd }}`.
