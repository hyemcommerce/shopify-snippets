# subscription-product-structured-data-per-plan

Complete Product JSON-LD for Shopify stores with subscription selling plans, outputting separate Offers for one-time and each selling plan. Each subscription Offer has its own URL with `?selling_plan=Y`, its own SKU (suffixed with the selling plan ID), and the subscription price as the main price (with the one-time price as ListPrice).

## Why this exists

When a Shopify theme/widget reads `selling_plan` from the URL and preselects the right plan on page load, the structured data needs to mirror that: each plan is its own purchase option with its own price and URL. This snippet emits separate Offers (and Products in `hasVariant`) for one-time and each selling plan, so Google Shopping and Merchant Center see the full set of prices a customer can choose between.

## When you'd use this

- Your store sells subscriptions via Recharge or another app using Shopify's native selling plans
- Your theme/widget reads `selling_plan` from the URL and preselects the matching plan on page load
- You want each plan to be a discrete Offer in structured data with its own URL and price

If your widget doesn't preselect on URL param, use [`subscription-product-structured-data/`](../subscription-product-structured-data/) instead. Emitting separate Offers without preselection creates a price mismatch (Google sees the per-plan prices but the page shows the one-time price for direct visits).

If your store doesn't have subscriptions, your existing schema setup (or a basic schema app) is likely sufficient.

## What it outputs

- **ProductGroup + hasVariant**: Google's recommended variant structure, with one Product per variant per selling plan combination plus the one-time variant. Eligible for variant display in merchant listing experiences
- **One-time + per-plan Offers per variant**: a variant with 2 selling plans produces 3 Offers (one-time + plan 1 + plan 2). All have unique URLs
- **AggregateOffer**: `lowPrice`/`highPrice` calculated across variants and selling plans, `offerCount` reflects the total Offer count
- **`priceSpecification` with ListPrice**: one-time price shown as compare-at/strikethrough on subscription Offers
- **`@id` linking**: all Offers and Products have unique `@id` values for stable linked data
- **SKU suffixing**: subscription Offer/Product SKUs are appended with `-{selling_plan_id}` to keep them distinct from the one-time SKU
- **Seller, `shippingDetails`, `hasMerchantReturnPolicy`** on every Offer
- **Brand** (from vendor), MPN, GTIN (from barcode), images, availability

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

Drop `subscription-product-structured-data-per-plan.liquid` into your theme's `snippets/` directory.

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
  {% render 'subscription-product-structured-data-per-plan' %}
{%- endif -%}
```

### 5. Confirm widget URL behaviour

Before going live, test that your subscription widget correctly preselects the matching plan when you visit `/products/<handle>?variant=<id>&selling_plan=<id>`. If it doesn't, the schema will disagree with the page price for direct visits and Merchant Center will flag mismatches. If preselection isn't working, switch to `subscription-product-structured-data/` (one Offer per variant, no `selling_plan` in URLs).

## Verify

- [Rich Results Test](https://search.google.com/test/rich-results): ProductGroup detected with no errors
- Multiple Offers detected per variant: one for one-time, one per selling plan
- Each Offer's price matches what the page shows when navigating to that Offer's URL
- Currency correct on every Offer
- `offerCount` matches the number of variants × (1 + selling plans per variant)
- SKUs distinct: one-time SKU for one-time Offer, `-{plan_id}`-suffixed SKU for each subscription Offer
- Only one Product/ProductGroup entity detected at the page level. Two usually means inline microdata is still present in `product.liquid`
- `variesBy` outputs as an array for multi-option products
- Merchant Center price mismatch report clears once you submit the affected products for review
- [Schema Markup Validator](https://validator.schema.org/) for additional warnings

Missing `review`/`aggregateRating` warnings in Rich Results Test are expected if a review widget is outputting review schema independently. Google merges them correctly in practice.

## Multi-currency

Multi-currency / Shopify Markets stores are supported. The price currency uses `cart.currency.iso_code` (the visitor's presentment currency) so it matches the variant and allocation prices Shopify auto-converts.

Shipping is configured per-market via the `case cart.currency.iso_code` block at the top of the snippet. Set rate range, destination country, currency, and transit times for each market you actively ship to. Visitors on currencies without an explicit override fall back to the default config at the top.

## Prerequisites

For selling plan price support, the store must be on Recharge's Shopify Checkout Integration (not the legacy hosted checkout). Only the Shopify Checkout Integration creates native `selling_plan_allocations` in Liquid. On legacy stores, the snippet falls back to `variant.price`.

## Troubleshooting

- **Price mismatch on direct visits to product pages**: the widget isn't preselecting the right plan from the URL. Test by visiting `?variant=X&selling_plan=Y` and checking the page price matches the schema price for that Offer. If it doesn't, switch to `subscription-product-structured-data/`
- **Duplicate Product schema**: something else is still outputting Product JSON-LD. Check theme code, app embeds (theme editor → App embeds), other SEO apps. Also check for inline microdata in `product.liquid`
- **Currency wrong for international visitors**: known limitation. See "Multi-currency note" above
