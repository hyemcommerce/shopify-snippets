# shopify-snippets

A small collection of Shopify Liquid snippets that we use across [Hyem](https://hyemcommerce.com) client builds.

The same handful of problems come up on every Shopify project, and shipping the same patterns over and over was worth writing down.

Free to use, copy, adapt. MIT licensed.

## What's here

- [`product-meta-tags/`](product-meta-tags/) - Open Graph meta tags with prices that match the on-page price (subscription-aware, variant-aware)
- [`subscription-product-structured-data/`](subscription-product-structured-data/) - complete Product JSON-LD for Shopify subscription stores. One Offer per variant, using the subscription price
- [`subscription-product-structured-data-per-plan/`](subscription-product-structured-data-per-plan/) - same as above but with separate Offers per selling plan (one-time + each plan), for stores where the widget reads `selling_plan` from the URL
- [`google-consent-mode/`](google-consent-mode/) - Shopify Customer Privacy API to Google Consent Mode v2 bridge for sites running Google tags outside the Google channel app
- [`google-ads-dynamic-remarketing/`](google-ads-dynamic-remarketing/) - theme-level Google Ads dynamic remarketing events with country-scoped product IDs for multi-region Merchant Center feeds

## Using these

Drop the snippet into your theme's `snippets/` directory, render it where it belongs, adjust the variables at the top of the file. None of these are runtime dependencies on Hyem. Once the file is in your theme, it's yours.

If you spot something broken or have a suggestion, open an issue. PRs welcome.

## License

MIT. See [LICENSE](LICENSE).
