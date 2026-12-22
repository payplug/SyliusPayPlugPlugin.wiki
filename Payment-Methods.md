# Payment methods

The options each gateway type offers, in the payment method's edit screen. Creating the method and
connecting the account is covered on [Configuration](Configuration).

Every gateway has the **LIVE Mode** checkbox ([LIVE or TEST](Configuration#3-live-or-test)); the
sections below list what comes on top.

---

## Payplug (card)

| Option | What it does |
|---|---|
| **Enable One click** | Shoppers can save a card and reuse it. They manage saved cards from their account area. Needs the feature enabled on your Payplug account. |
| **Enable deferred capture** | Authorize at checkout, capture later. See [Deferred capture](Deferred-Capture). |
| **Display mode** | How the card form appears. See below. |

### Card display modes

A three-way radio choice, per payment method:

| Mode | The shopper… | Notes |
|---|---|---|
| **Enable redirected payment** (default) | leaves for a Payplug-hosted page and comes back | Works in any currency |
| **Enable payment integrated** | stays on your checkout, card fields embedded | **EUR only**: Sylius refuses to save the method if any selected channel's base currency is not EUR. Needs the feature enabled on your account |
| **Advanced (beta) Hosted Fields** | stays on your checkout, fields hosted by Payplug | Needs an **Account ID** and a webhook receiver — see [Hosted Fields](Hosted-Fields) |

## Oney by Payplug

| Option | What it does |
|---|---|
| **The fees are** | **For you** — you absorb the financing fees. **Split between you and your customers** — the customer sees the cost in their schedule. |

Oney shows the shopper a simulated payment schedule at checkout. Two limits apply beyond the usual
amount range:

- a cart of **999 items or more** cannot be paid with Oney;
- a payment can be **refunded** only inside the window PayPlug reports for it (from 2.4.0; before,
  a fixed 48 hours after the last transaction). See [Refunds](Refunds).

## Scalapay by PayPlug

| Option | What it does |
|---|---|
| **Cart amount** — minimum / maximum | Narrows the range Scalapay is offered in. Leave empty to use the limits authorized by Payplug. |
| **Billing countries** | Narrows the countries Scalapay is offered for, among those Payplug allows. |

The values are in EUR and can only tighten your account's limits, never widen them — the form
rejects a range outside what Payplug authorizes. (Before 2.4.0 only the minimum and maximum amount
existed, as Scalapay-only fields.)

Scalapay also has an installment **widget** for the product page, the cart and the checkout: see
[Scalapay widget](Scalapay-Widget). How Bancontact, Wero and Scalapay are filtered by amount and
billing country is described on [PPRO display eligibility](PPRO-Display-Eligibility).

## Bancontact and Wero

| Option | What it does |
|---|---|
| **Cart amount** — minimum / maximum | Narrows the range the method is offered in, in EUR, inside the PayPlug limits. Leave empty to use the PayPlug limits. |
| **Billing countries** | Narrows the countries the method is offered for, among those PayPlug allows. At least one must stay selected. |

Available from 2.4.0 — see [PPRO display eligibility](PPRO-Display-Eligibility). Both are EUR only.

## Apple Pay, American Express

No options beyond **LIVE Mode**. Both are EUR only.

---

## What the shopper actually sees

A configured payment method is not automatically offered. What each method allows — currencies,
minimum and maximum amounts, accepted billing countries — is read from your Payplug account at
checkout, not configured here. The plugin hides a method when:

- the order's **currency** is not one your account advertises for that method;
- the order **total** falls outside the minimum or maximum your account sets for that currency
  (or, for Bancontact, Wero and Scalapay, outside the range you configured above);
- the **billing country** is not among those the method accepts.

So a method that disappears for one cart and appears for another is usually working as intended. If
it never appears, check the account first — see [Troubleshooting](Troubleshooting).
