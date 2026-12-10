# Scalapay widget

> [!NOTE]
> **Not released yet — planned for version 2.4.0.** This page describes the Scalapay widget, which is not in release 2.3.0 or earlier.
> See the *Unreleased* section of the
> [CHANGELOG](https://github.com/payplug/SyliusPayPlugPlugin/blob/develop/CHANGELOG.md).

The Scalapay widget shows the customer the Scalapay installment plans for the price on the page. It
is served by Scalapay (widget v5) and displayed as provided: the plugin adds no text, style or script
around it.

| Page | Where | Amount read |
| --- | --- | --- |
| Product | Under the price, above the add-to-cart form | Unit price of the selected variant × the quantity field |
| Cart | Under the cart summary, above the checkout button | Order total |
| Checkout | Right under the Scalapay payment method card, outside it, visible before the method is selected | Order total |

## When it is shown

All the following must hold:

- a Scalapay payment method is enabled on the current channel;
- PayPlug returned a Scalapay merchant token for the account, in the mode (TEST or LIVE) the payment
  method is in. The token is stored with the PayPlug limits of the method (see
  [PPRO display eligibility](PPRO-Display-Eligibility)): nothing is entered by the merchant and
  PayPlug is not called when a page is displayed. When PayPlug returns no usable token, the widget is
  not shown and a warning is logged on the `payplug` channel at each refresh of the limits;
- the page is turned on in the **Scalapay widget** block of the Scalapay payment method page (the
  widget is off on every page until the merchant turns it on);
- the channel base currency is the euro and prices are displayed in euros;
- the amount is within the Scalapay range of the payment method (PayPlug limits narrowed by the
  merchant), and the billing country, when the cart has one, is accepted. The product and cart widgets
  follow a variant, quantity or coupon change. On the product page the range is checked against the
  unit price × the quantity, so the widget appears or disappears as the quantity crosses the minimum or
  the maximum.

## Product page: unit price × quantity

The product page has no amount selector to set. The displayed price is the unit price, which does
not change with the quantity, so the plugin computes the amount itself:

- the server renders the widget hidden, with the unit price and the minimum and maximum of the
  Scalapay range (in cents) on a wrapper element;
- the `scalapay-product-widget` Stimulus controller reads the quantity from the field whose `id`
  contains `cartItem_quantity` (1 when the page has no such field), sets the `amount` attribute of
  the widget to unit price × quantity (a decimal in euros, with the `amount-separator` of the tag),
  and shows the widget only when that amount is within the range. An empty, zero or invalid quantity
  hides it. The amount follows the quantity as it is typed and is recomputed when the variant changes;
- the controller is registered in `assets/controllers.json` of the plugin. A shop that lists the
  plugin controllers in its own `assets/shop/controllers.json` must add `scalapay-product-widget`
  there (see `UPGRADE.md`), otherwise the product widget is never shown.

The widget tag carries an `amount-selectors` that matches no element
(`[data-payplug-scalapay-no-amount-node]`), on purpose: Scalapay requires the attribute, and reads
`amount` when its selectors find nothing. Because of this, the browser console of a product page
shows the widget message `None of the amountSelectors resolved to a valid amount`. It is expected
and has no effect on the display.

A custom theme needs nothing for the price, but the controller finds the quantity through the
`cartItem_quantity` id of the Sylius 2 add-to-cart form: a theme that renames it shows the unit
price only.

## Amount selectors (cart and checkout)

On the cart and checkout pages, the widget reads the amount from the element matching the CSS
selector set for the page. The defaults match the Sylius 2 default shop theme:

| Page | Default |
| --- | --- |
| Cart | `[data-live-name-value="sylius_shop:cart:summary"] .h5.text-end` |
| Checkout | `#sylius-shop-checkout-summary-order-total` |

With another theme, set the selector of the element that shows the order total, and check it in the
browser console with `document.querySelector('<selector>')`. A selector can use ids, classes,
attributes, combinators, pseudo-classes and selector lists; markup, `{`, `}`, `;`, `\` and `/` are
refused.

## Language and environment

- `locale` is the shop language when Scalapay supports it (`en`, `it`, `fr`, `es`, `de`, `pt`),
  English otherwise.
- `amount-separator` is the decimal separator of the prices Sylius prints for the shop locale.
- `environment` follows the PayPlug platform the plugin is connected to, in TEST and LIVE mode alike:
  the merchant token PayPlug returns is a Scalapay production token on the PayPlug production
  platform and a Scalapay integration token on any other platform. The platform is read from
  `%payplug.oauth_base_url%` (environment variable `PAYPLUG_OAUTH_BASE_URL`, whose default value
  is the production platform of PayPlug):

  | `PAYPLUG_OAUTH_BASE_URL` | `environment` attribute |
  | --- | --- |
  | not set, or the production platform URL (case and trailing slash ignored) | left out |
  | any other URL | `environment="integration"` |

  A shop connected to the QA platform of PayPlug must set `PAYPLUG_OAUTH_BASE_URL` to the OAuth URL
  of that platform, which the PayPlug login needs anyway; otherwise the widget is rendered for the
  Scalapay production environment and finds no configuration for the QA token.

## Script loading

The version 5 widget script of Scalapay (`templates/shop/scalapay/script.html.twig`) is loaded once,
in the `sylius_shop.base.head` hook, on these three pages only. A shop layout that does not render
the `head` hook of `@SyliusShop/shared/layout/base.html.twig` must load it itself, and a Content
Security Policy must allow the host that script is served from.

## Checking a page

In the browser inspector, the page has one `<script type="module">` in `<head>` that loads the
version 5 widget script of Scalapay, and a `<scalapay-widget>` element with a non-empty `merchant-token`. When nothing
appears, the widget explains why in the browser console (for example, a cart or checkout selector
matching no element). On the product page, the message about a selector that matches no element is
normal (see above).
