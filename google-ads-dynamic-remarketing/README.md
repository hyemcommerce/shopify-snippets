# google-ads-dynamic-remarketing

Theme-level Google Ads on-site dynamic remarketing events for Shopify, with country-scoped product IDs that match international Merchant Center feed item IDs.

The Google & YouTube channel app handles single-feed dynamic remarketing fine. Where it breaks is international setups with multiple Merchant Center feeds. The channel captures product viewers correctly as audiences, but the product IDs it sends to Google Ads don't match the country-specific feed item IDs. So when dynamic remarketing ads try to show those visitors the products they've viewed, the ad can't find matching products in the right country feed. Visitors either see products in the wrong currency or no product creative at all. This snippet sends country-specific IDs that do match, so dynamic remarketing ads show the right products in the right currency.

## When you'd use this

- You have multiple Merchant Center feeds for different countries on a Shopify store running multi-currency
- Your feeds use the default Shopify item ID format (`shopify_XX_productid_variantid` where XX is the country code)
- You want dynamic remarketing ads to show the right products from the right country feed

## What it does

Detects the page template and fires the matching Google Ads dynamic remarketing event:

| Page template | Event | Notes |
|---|---|---|
| Cart | `add_to_cart` | Fires on cart page view |
| Collection | `view_item_list` | First 5 products |
| Product | `view_item` | |
| Search | `view_search_results` | First 5 results |

Product IDs are formatted as `shopify_XX_productid_variantid` where XX is the country code resolved from `cart.currency.iso_code` via the mapping at the top of the file.

## Install

1. Drop `google-ads-dynamic-remarketing.liquid` into your theme's `snippets/` directory.
2. Set `google_conversion_id` at the top of the file to your Google Ads conversion ID.
3. Update the currency-to-country mapping at the top of the file to match your active feeds.
4. In `theme.liquid`, render after `{{ content_for_header }}`:

```liquid
{% render 'google-ads-dynamic-remarketing' %}
```

## Verify your feed format

Before using this, confirm your Merchant Center feed item IDs use the country-scoped Shopify format. In Merchant Center: **Products > All products** and look at the **Item ID** column. You're looking for `shopify_GB_<numbers>_<numbers>` or similar with the country code.

Other Shopify feed formats that won't work as-is:

- SKU only (e.g. `aga-012`) - the feed uses your variant SKUs as item IDs
- Variant ID only (e.g. `21283160948841`) - the feed uses Shopify variant IDs

If your feed uses a different format, adapt the `google_items` `capture` blocks in the snippet to emit IDs in your format.

## Finding your country codes

The currency-to-country mapping uses [CLDR territory codes](https://unicode-org.github.io/cldr-staging/charts/37/supplemental/language_territory_information.html) (GB, US, DE, etc.). Cross-reference with how your Shopify feed names items in Merchant Center - the prefix between `shopify_` and the product ID is your country code.

## Currency-to-country mapping

The mapping resolves which country feed a visitor's product IDs should reference, based on their cart currency:

```liquid
{% assign shopify_store_country = 'GB' %}        {%- comment -%} Default {%- endcomment -%}
{% if cart.currency.iso_code == 'USD' %}
  {% assign shopify_store_country = 'US' %}
...
```

The default (`GB` here) catches anything not explicitly mapped. Extend the `if/elsif` chain with your actual feed countries and pick a sensible default.

## Notes on `add_to_cart`

The event fires on cart page view rather than the actual add-to-cart action, and it doesn't handle ajax/slideout carts. For getting the right products into the dynamic remarketing creative, `view_item` is the more impactful event anyway - users browse far more products than they add to cart, so `view_item` with correct country-scoped IDs covers most of what this snippet exists to fix.

## Using alongside the Google channel app

If you're keeping the Google channel connected and running this snippet for Google Ads dynamic remarketing, the channel will fire its own events for things like product views. Without intervention, Google Ads receives both, leading to duplicate events.

In the Google & YouTube channel app: **Conversion measurement settings**. For each event this snippet handles (`view_item`, `view_item_list`, `add_to_cart`, `view_search_results`), set the destination to **"Don't measure in linked account"**.

Setting events to "Don't measure" loses enhanced conversions on those events through the channel. In practice the impact is minimal. Visitors haven't typically provided personal data at the browse/cart stages, so the enhanced conversions match rate for these events is negligible. Enhanced conversions matter most at the purchase event.

## References

- [Google Ads Dynamic Remarketing for Shopify](https://businessdotczartodotcom.wordpress.com/2017/02/07/shopify-dynamic-remarketing-setup/) by Alex Czartoryski - original pattern for country-scoped product IDs and Liquid template-based event detection. The snippet here is built on this approach
