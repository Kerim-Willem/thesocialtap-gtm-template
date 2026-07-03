# The Social Tap — Google Tag Manager Template

Official GTM tag template for [The Social Tap](https://thesocialtap.app):
server-side conversion tracking for Facebook/Meta, Google Ads, Microsoft
Ads, TikTok and GA4 from a single tag.

## Install

**From the Community Template Gallery** (recommended):

1. In Google Tag Manager, open **Templates** and click **Search Gallery**
   under Tag Templates.
2. Search for **The Social Tap** and add the template to your workspace.
3. Create a new tag, pick **The Social Tap** as the tag type.

**Manual import**: download `template.tpl` from this repository and import it
via Templates > Tag Templates > New > Import.

## Configure

1. **Base tag**: create one tag with Event = `PageView`, fill in your
   **Website ID** (dashboard > Installation) and fire it on
   **Initialization - All Pages**. This loads the tracking script and tracks
   page views.
2. **Conversion tags**: create a tag per conversion (e.g. `Purchase`,
   `Lead`), fire it on your existing GTM triggers, and optionally map
   **Value/Currency** and **Custom parameters** from dataLayer variables.
3. **User data**: map plain email/phone/name variables; the tracking script
   hashes them (SHA-256) in the browser before anything is stored or sent.

Any number of tags share one script load: the first tag injects
`t.js`, all tags push commands onto a queue that the script drains.

## Custom tracking domains

The gallery version of this template only permits loading from
`api.thesocialtap.app`. If you use a first-party tracking domain configured
in The Social Tap, import the template manually and add your domain to the
`inject_script` permission, then fill in **Advanced > Custom tracking
domain**.

## Tip: dataLayer bridge

If your site already pushes GA4 e-commerce events (`purchase`,
`add_to_cart`, ...) to the dataLayer, you can skip per-conversion tags
entirely: enable **dataLayer bridge** in The Social Tap (Configuration >
General) and the tracking script maps those pushes automatically.

## Testing

Use GTM **Preview** mode: fire the tag and check the events arrive under
Events in your The Social Tap dashboard (and on the Test Events page per ad
platform). The template ships with unit tests (Tests tab in the template
editor).

## Documentation & support

- Guide: https://thesocialtap.app/guides/gtm
- Dashboard: https://thesocialtap.app
- License: Apache-2.0
