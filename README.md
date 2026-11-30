# Profit Calculation Variable Template for Server GTM

Use this server GTM variable template to make your existing profit variable more accurate. Most profit setups only look at the product margin from a feed, such as the Stape POAS Data Feed, Stape Store Margin Lookup or TAGGRS. This template takes that value and also deducts what an order really costs you: your shipping cost per country, payment fees per payment method, and other costs such as a returns provision or packaging. It also takes tax off the shipping charged and converts the order currency to the currency of your costs.

The template never falls back to the order value. When your profit variable is empty, for example because a product is missing from the feed, it returns `undefined` (or `0`, or an estimate with an average margin), so revenue is never reported as profit in Google Ads or Meta.

## How it calculates

| Your variable returns | Profit |
|---|---|
| Product margin | margin + shipping charged − shipping cost − payment fee − other costs |
| Cost of goods | (order value − tax − shipping charged) − cost of goods + shipping charged − shipping cost − payment fee − other costs |

Shipping charged is taken net of tax. Choose **Not part of the profit** if you do not want it counted as revenue. With cost of goods as input, discounts are included automatically because the margin comes from the order itself.

## Installation

1. Download [`template.tpl`](template.tpl).
2. In your server GTM container, go to **Templates**, then **Variable Templates**, then **New**.
3. Open the menu in the top right, click **Import**, and select `template.tpl`.
4. Click **Save**.
5. Create a new variable of type **Profit Calculation** and select your existing profit variable under **Existing profit variable**.
6. Use the new variable as the conversion value in your Google Ads profit conversion tag, as `net_value` or a custom `Profit` event in Meta, or as a `profit` parameter in GA4.

## Block the profit tags when there is no profit

When the conversion value is empty, the Google Ads conversion tag sends the event `value` instead, which is the revenue. Add a condition to the trigger of your profit tags so they only fire when the variable holds a number:

```
{{Profit Calculation}}  matches RegEx  ^[0-9]+(\.[0-9]+)?$
```

Check the same in your input variable: in the Stape Store Margin Lookup, keep **Use Item Price as fallback if the Item Margin is not found in the Product Feed** off, or the margin of an unknown product is its full price.

## Settings

| Field | Default | Description |
|---|---|---|
| Existing profit variable | | The variable you already use for profit. Asynchronous variables are supported. Must be in the currency of your costs. |
| This variable returns | Product margin | Product margin or cost of goods, both excl. tax. |
| When the profit variable is empty | Return undefined | Return `undefined`, return `0`, or estimate with an average margin (% of net product revenue). |
| Treat 0 as empty | On | Most lookup variables return `0` when no product was found. |
| Order value, Tax, Shipping charged, Order currency | Event data | Leave empty to read `value`, `tax`, `shipping` and `currency` from the event data. |
| Shipping charged includes tax | On | Takes the tax share of the order off the shipping charged. |
| Treat the shipping charged as | Revenue | Revenue, or not part of the profit. |
| Currency table | | Order currency and factor, for example `CHF` and `1.07`. Applied to order value, tax and shipping charged. |
| Shipping cost per order | | A fixed amount or variable. Overrides the country table. |
| Shipping cost per country | | Country and your own shipping cost per order. `*` covers all other countries. |
| Fee per payment method | | Payment method, fee in % of the order value and a fixed fee. `*` covers all other methods. |
| Other costs | | A percentage of the net product revenue and a fixed cost per order. |
| Never return a negative value | On | Google Ads and Meta do not accept negative conversion values. |
| Round to 2 decimals | On | |
| Log the calculation | Off | Writes every step to the console in preview mode. |

Countries, currencies and payment methods are matched case insensitive. Shipping country and payment method are not in the standard GA4 event data, so send them from your web container or webhook, for example as `shipping_country` and `payment_type`.

## Companion templates

- [Shopify Custom Pixel](https://github.com/lucnugteren/shopify_custom_pixel) for a GTM dataLayer in Shopify checkout.
- [Purchase Count tag template](https://github.com/lucnugteren/gtm_web_tag_template_purchase_count) for new vs. returning customers in Google Ads.
- [User ID tag template](https://github.com/lucnugteren/gtm_web_tag_template_user_id) for external ID matching in Meta.
- [Restore GCLID tag template](https://github.com/lucnugteren/gtm_web_tag_template_restore_gclid) for Safari-stripped click IDs.
- [Identity Graph tag template](https://github.com/lucnugteren/gtm_server_tag_template_identity_graph) for a first-party user ID and touchpoints per channel in server GTM.
- [Attribution Weight variable template](https://github.com/lucnugteren/gtm_server_variable_template_attribution_weight) to send each ad platform only its own share of a conversion.

More at [lucnugteren.com/resources](https://lucnugteren.com/resources).
