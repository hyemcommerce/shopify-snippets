# subscription-product-structured-data

Complete Product JSON-LD for Shopify stores with subscription selling plans. Outputs a ProductGroup with one Offer per variant: subscription price for variants with selling plans, one-time price for variants without. Includes full merchant listing fields (shipping, returns, GTIN) and `variesBy` for variant display.

## Why this exists

Subscription stores often end up with structured data that shows the one-time price while the page shows the subscription price. Usually this is the theme's built-in Product JSON-LD using `variant.price`, or inline microdata in `product.liquid` that isn't subscription-aware. The schema price doesn't match the page price, Merchant Center flags mismatches, and rich results show wrong information.

This snippet fills that gap with subscription-aware Product schema and full merchant listing fields.

## When you'd use this

- Your store sells subscriptions via Recharge or another app using Shopify's native selling plans
- Subscribe & save is preselected on the product page (via Recharge widget settings, or because the theme/widget doesn't read `selling_plan` from the URL)
- You want full merchant listing eligibility for Google Shopping (ProductGroup + hasVariant + shipping + returns)
- Existing schema apps either miss subscription pricing or skip the merchant listing fields

If your store doesn't have subscriptions, your existing schema setup (or a basic schema app) is likely sufficient.

If your theme/widget reads `selling_plan` from the URL and preselects the matching plan on page load, use [`subscription-product-structured-data-per-plan/`](../subscription-product-structured-data-per-plan/) instead. That variant emits separate Offers per selling plan with their own URLs and SKUs.

## What it outputs

- **ProductGroup + hasVariant**: Google's recommended variant structure, with `inProductGroupWithID`, `variesBy`, and variant-level `size`/`color` properties. Eligible for variant display in merchant listing experiences
- **One Offer per variant** with subscription-aware pricing
- **AggregateOffer**: `lowPrice`/`highPrice` calculated across variants and selling-plan prices
- **`priceSpecification` with ListPrice**: one-time price shown as compare-at/strikethrough on subscription Offers
- **Seller** (Organization) on each Offer
- **`shippingDetails`**: shipping rate range, destination country, handling and transit times
- **`hasMerchantReturnPolicy`**: return window, method, fees, policy URL
- **Brand** (from vendor), SKU, MPN, GTIN (from barcode), images, availability
- **`@id` linking**: all Offers and Products have stable `@id` values for linked data

## Install

### 1. Audit and disable existing schema

Before adding the snippet, check what's already on the product page:

- [Rich Results Test](https://search.google.com/test/rich-results): paste a product URL, see what schema is currently detected
- View page source: search for `application/ld+json` to find existing JSON-LD blocks
- View page source: search for `itemscope` and `itemprop` to find inline microdata

Disable any existing Product schema source so it doesn't conflict:

| Source | How to disable |
|---|---|
| Existing schema app | Uninstall, or check app settings for a Product schema toggle. |
| Theme built-in JSON-LD | Comment out `<script type="application/ld+json">` blocks in theme code that output Product schema. Keep non-product JSON-LD (Organization, WebSite) if present. |
| Inline microdata | Older Shopify themes embed `itemscope itemtype="http://schema.org/Product"` directly in `product.liquid`. Strip the `itemscope`/`itemtype` attributes and any `itemprop` tags. Visual impact is zero. |
| Review widget schema (Feefo, Yotpo, Okendo, Loox) | Leave alone. Review widgets output their own Product + aggregateRating + review schema independently. Google generally merges this correctly with your ProductGroup. |

Don't just add the snippet on top of existing output. Duplicate Product schema is worse than no schema.

### 2. Drop the snippet into your theme

Drop `subscription-product-structured-data.liquid` into your theme's `snippets/` directory.

### 3. Set configuration values

At the top of the file, set:

- **Default shipping** (`shipping_country`, `shipping_rate_min`/`max`, `shipping_currency`, `transit_min`/`max`): values for your primary market in your base currency. The fallback for visitors on any currency without an explicit override
- **Per-market overrides** in the `case cart.currency.iso_code` block: for each currency/market you actively ship to, set destination country, rate range, currency, and transit times. The included USD/EUR cases are starters - extend or trim to match your active markets
- `handling_min` / `handling_max`: warehouse fulfillment time in days (typically constant across markets)
- `return_days`: return window from your policy
- `return_policy_url`: URL path to your returns/deliveries page

### 4. Render in `theme.liquid`

Use `template_base` rather than `template contains 'product'` so unrelated templates like `page.featured-products` aren't matched. Assign once near the top of `theme.liquid`:

```liquid
{%- assign template_base = template | split: '.' | first -%}
```

Render the snippet just before `</body>`:

```liquid
{%- if template_base == 'product' -%}
  {% render 'subscription-product-structured-data' %}
{%- endif -%}
```

JSON-LD can technically go anywhere in the document. Placing it at the end of `<body>` keeps the head lean for faster initial rendering and matches what most Shopify schema apps do.

## Verify

- [Rich Results Test](https://search.google.com/test/rich-results): ProductGroup detected with no errors
- Price in JSON-LD matches the subscription price (not one-time)
- Currency is correct
- Availability is `InStock` for available variants, `OutOfStock` otherwise
- Only one Product/ProductGroup entity detected. Two usually means inline microdata is still present in `product.liquid`
- SKU and GTIN populated where the variant has them in Shopify
- Images array populated
- `variesBy` outputs as an array for multi-option products (e.g. `["https://schema.org/size", "https://schema.org/color"]`)
- Merchant Center price mismatch report clears once you submit the affected products for review
- [Schema Markup Validator](https://validator.schema.org/) for additional warnings

Missing `review`/`aggregateRating` warnings in Rich Results Test are expected if a review widget is outputting review schema independently. Google merges them correctly in practice.

## Multi-currency

Multi-currency / Shopify Markets stores are supported. The price currency uses `cart.currency.iso_code` (the visitor's presentment currency) so it matches the variant and allocation prices Shopify auto-converts.

Shipping is configured per-market via the `case cart.currency.iso_code` block at the top of the snippet. Set rate range, destination country, currency, and transit times for each market you actively ship to. Visitors on currencies without an explicit override fall back to the default config at the top.

## Prerequisites

For selling plan price support, the store must be on Recharge's Shopify Checkout Integration (not the legacy hosted checkout). Only the Shopify Checkout Integration creates native `selling_plan_allocations` in Liquid. On legacy stores, the snippet falls back to `variant.price`.

## Troubleshooting

- **Price shows one-time price despite subscriptions**: store may be on Recharge's legacy hosted checkout. Only the Shopify Checkout Integration creates native `selling_plan_allocations`
- **Duplicate Product schema**: something else is still outputting Product JSON-LD. Check theme code, app embeds (theme editor → App embeds), other SEO apps. Also check for inline microdata in `product.liquid`
- **Currency wrong for international visitors**: known limitation. See "Multi-currency note" above
