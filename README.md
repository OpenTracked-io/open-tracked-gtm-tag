# Open Tracked tag template for Google Tag Manager

Installs the [Open Tracked](https://opentracked.io) pixel and sends ecommerce and lead events to your Open Tracked account. You need an Open Tracked account and its **Pixel ID**.

Documentation: https://docs.opentracked.io/google-tag-manager

## Set up

1. Find your Pixel ID in Open Tracked under **Settings, Pixel and install**. It looks like `OT-K7M9QR23` (older ones start with `os_`).
2. In Tag Manager, create a **Constant** variable called `Open Tracked Pixel ID` with that value.
3. Add a tag from this template. Set **What should this tag do?** to **Install the pixel**, put `{{Open Tracked Pixel ID}}` in **Pixel ID**, and fire it on **All Pages**.
4. Add one more tag for each event you want to send (for example **Purchase** on your order confirmation page). Every tag has its own **Pixel ID** field, so each one works on its own and no tag depends on the order they fire in.
5. Press **Preview**, load your site, and check the **Live view** in Open Tracked.

If your site already pushes GA4 ecommerce events to the dataLayer (`view_item`, `add_to_cart`, `begin_checkout`, `purchase` and so on), the pixel reads them by itself and you only need the install tag. If you send those events with tags from this template instead, untick **Also read GA4 ecommerce events from the dataLayer** on the install tag so nothing is counted twice.

## Events

| Tag type | Sends |
|---|---|
| Install the pixel | Loads the pixel. Page views, including single page app navigation, are sent automatically. |
| Product view, Add to cart, Remove from cart | The product fields (below). Product view and Add to cart also take a value and currency, and Add to cart takes items. |
| Collection view | Optional collection name. |
| Begin checkout, Add payment info | Value, currency, product fields and items. Begin checkout also takes customer details. |
| Purchase | **Order ID** (required), value, currency, items and customer details. The same order sent twice is counted once. |
| Search | Search term. |
| Sign up, Lead, Subscribe | Customer details. Lead also takes a value. |
| Custom event | A name of your own, an optional value and extra properties. |
| Identify visitor | Email, name or phone, attached to this visitor's later events. |

**Product details** are fields in the tag, so you do not create properties by hand: **Content ID(s)** (one, or several separated by commas), **Content name**, **Content type** (`product` or `product_group`), **Content category** and **Variant ID**. Together with **Value** and **Currency** they cover what a Meta ViewContent, AddToCart or Purchase event normally needs.

**Items** can come from a variable that holds a list (for example `ecommerce.items`) or from the table in the tag. **Extra properties** are up to 25 name and value pairs.

## UTM, click IDs and cookies: nothing to set up

The pixel collects these by itself, so the tag has no fields or cookie variables for them:

- UTM parameters (source, medium, campaign, content, term) for the visit and the last 30 days,
- ad click IDs: `gclid`, `gbraid`, `wbraid`, `fbclid`, `ttclid`, `msclkid` and others,
- Meta's `_fbp` and `_fbc` (the pixel builds them if the Meta pixel did not),
- the Google Analytics client and session IDs.

They are attached to purchase, lead and checkout events, so a sale can be matched to the ad that earned it.

## What data is sent, and where

Everything goes to Open Tracked (`app.opentracked.io`) and nowhere else. The tag loads one script from `https://app.opentracked.io/os.js`. That script:

- stores a random visitor ID and a session ID in the visitor's browser (first-party cookies and local storage named `_os_*`),
- sends the page address, referrer, UTM and ad click IDs, and the event details you set in the tag.

Customer details (email, name, phone) are sent only if you fill those fields in. They are optional and empty by default.

## Consent

By default the tag waits for **analytics_storage** consent. Until it is granted, nothing is loaded and nothing is sent. If your container does not use Consent Mode, the setting counts as granted. You can switch the check off under **Privacy and debugging** if you handle consent some other way. The visitor can also opt out with `localStorage.setItem('os_optout','1')`.

## Permissions the template asks for

| Permission | Why |
|---|---|
| Injects scripts: `https://app.opentracked.io/os.js*` | Loads the pixel. Nothing else is loaded. |
| Accesses globals: `opentracked`, `opentracked.q`, `opentracked.k`, `opentrackedConfig` | Sends events to the pixel and checks that it is not loaded twice. |
| Reads consent: `analytics_storage` | Waits for consent. |
| Logs to console (debug only) | Shows what the tag does in Preview mode. |

## Support

support.openserver@gmail.com, or https://docs.opentracked.io.

## License

Apache License 2.0. See [LICENSE](LICENSE).
