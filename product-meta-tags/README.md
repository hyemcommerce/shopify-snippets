# product-meta-tags

Open Graph meta tags for Shopify product pages, with prices that match what the customer actually sees.

## Why this exists

Most Shopify themes ship product Open Graph meta tags out of the box, but pull the price from `{{ product.price }}` (the lowest variant price) rather than from the variant the customer is currently viewing. That breaks whenever:

- The product has variants at different prices (the meta tags show one variant's price, but the customer is viewing another)
- The product has subscription selling plans (the meta tags show the one-time price, but the customer sees the subscription price)

The customer sees one price on the page; the meta tags carry a different one. Social share previews are wrong, Merchant Center reads the wrong price, and price mismatch warnings start appearing.

This snippet replaces the broken meta tags with a version that pulls the price from `product.selected_or_first_available_variant` (the variant matching `?variant=X` in the URL, or the first available if none selected), with subscription price (`allocation.price`) used for selling-plan variants.

## When you'd use this

- Your store sells subscriptions and the theme's meta tags don't account for selling plan pricing
- Your store has variants with different prices and the theme uses a single variant for meta tags
- Merchant Center is showing price mismatch warnings between the visible page and meta tags

If your store has a single price across all variants and no subscriptions, your theme's existing meta tags are probably fine.

## What it outputs

Open Graph and Facebook product namespace tags: `og:type=product`, `og:url`, `og:title`, `og:image` (with dimensions), `og:description`, `product:price:amount`, `product:price:currency`, `product:availability`, `product:brand`, `product:retailer_item_id` (SKU), `product:upc` (barcode), `product:condition`.

For variants with selling plan allocations, uses `allocation.price`. For variants without, uses `variant.price`.

Twitter/X cards aren't output. Twitter falls back to the OG tags above for card previews if you share a product URL there.

## Install

1. Drop `product-meta-tags.liquid` into your theme's `snippets/` directory.
2. Disable your theme's existing product OG meta tags. Most themes have a snippet like `social-meta-tags.liquid` with a product-specific block. Remove or wrap that block. Keep the non-product OG tags (site name, Twitter handle, etc.) intact.
3. In `theme.liquid`, render inside `<head>` for product templates only. Use `template_base` rather than `template contains 'product'` so unrelated templates like `page.featured-products` aren't matched:

```liquid
{%- assign template_base = template | split: '.' | first -%}

<head>
  ...
  {%- if template_base == 'product' -%}
    {% render 'product-meta-tags' %}
  {%- endif -%}
  ...
</head>
```

## Verify

- View page source. Confirm `product:price:amount` shows the correct price as a decimal (e.g. `7.61`)
- Confirm no duplicate `product:price:amount` or `og:type` tags from theme code
- [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/): correct title, image, description, price
- Merchant Center price mismatch report clears once you submit the affected products for review

## Multi-currency

Multi-currency / Shopify Markets stores are supported. The price currency uses `cart.currency.iso_code` (the visitor's presentment currency) so it matches the price values, which Shopify auto-converts to presentment currency.

## Prerequisites for subscription stores

For subscription price support, the store must be on Recharge's Shopify Checkout Integration (not the legacy hosted checkout). Only the Shopify Checkout Integration creates native `selling_plan_allocations` in Liquid. On legacy stores, the snippet falls back to `variant.price`.
