# google-consent-mode

Two snippets that bridge Shopify's Customer Privacy API to Google Consent Mode v2. Together they give advanced consent mode behaviour - cookieless pings to Google before consent, full tracking after - for any Google tags running outside the Google channel app.

## When you'd use this

- You have Google tags loaded outside the Google channel app (custom GTM container, manually added Google Ads tag etc.)
- You want Google Ads modelling and audience features in the EEA/UK, which require Consent Mode v2 since March 2024

## What the two files do

- `google-consent-defaults.liquid` - sets all Google consent params to denied before any Google tag loads. Goes right after the opening `<head>` tag in `theme.liquid`
- `google-consent-listener.liquid` - listens for Shopify Customer Privacy API events and updates Google's consent state. Goes after `{{ content_for_header }}`

Both are needed. Defaults without listener stay stuck at denied; listener without defaults has nothing to flip.

## Install

1. Drop both files into your theme's `snippets/` directory.
2. In `theme.liquid`:

```liquid
<head>
  {% render 'google-consent-defaults' %}

  {{ content_for_header }}

  {% render 'google-consent-listener' %}
  ...
</head>
```

3. Make sure Shopify's native cookie banner is enabled (Settings > Customer Privacy > Cookie banner) so the Customer Privacy API has consent state to relay.

## What it does at runtime

1. Page loads. Defaults snippet fires (placed right after `<head>` opens): Google consent params set to denied, `ads_data_redaction` and `url_passthrough` set to true. Any Google tag that subsequently loads fires in restricted/cookieless mode.
2. After `{{ content_for_header }}`, the listener loads. It checks `Shopify.customerPrivacy.currentVisitorConsent()` for returning visitors who already consented and updates Google consent if so. It also attaches a listener for `visitorConsentCollected` events.
3. If/when the visitor accepts cookies, Shopify fires `visitorConsentCollected`. The listener reads the new state and calls `gtag('consent', 'update', ...)`. If marketing was granted, also flips `ads_data_redaction` and `url_passthrough` to false so Google can use the data fully.

## Notes

- The listener handles a timing race where `Shopify.customerPrivacy` isn't ready immediately after `loadFeatures` returns. It polls with a 100ms interval until the API is available
- Returning visitors don't trigger `visitorConsentCollected` (Shopify only fires on consent change). The listener checks current state on load to handle this
- Mapping: Shopify's `marketing` -> Google's `ad_personalization`, `ad_storage`, `ad_user_data`. `analytics` -> `analytics_storage`. `preferences` -> `personalization_storage`
