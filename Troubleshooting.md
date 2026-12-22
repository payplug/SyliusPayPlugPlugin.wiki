# Troubleshooting

Symptoms, in the order worth checking them.

## A payment method never appears at checkout

The plugin asks your Payplug account what each method allows, and hides it when the cart does not
fit. Check, in this order:

1. **Is the method enabled**, and linked to the channel the shopper is on?
2. **Does the method's gateway have a connected account?** Open it: *No PayPlug account connected
   yet* means it was never authorized — see [Connect your Payplug account](Configuration#2-connect-your-payplug-account).
3. **Was it disabled by the validation banner?** — see
   [When something is misconfigured](Configuration#when-something-is-misconfigured).
4. **Does the account allow it?** The method must be activated on your Payplug account, for the
   order's **currency**, the order **total**, and the shopper's **billing country**.
   See [What the shopper actually sees](Payment-Methods#what-the-shopper-actually-sees).
5. **Is the channel's base currency EUR**, for the EUR-only methods?

A method that appears for one cart and not another is usually working as intended.

## The form refuses a channel

*"Channel X is already linked to the enabled payment method Y."* A channel can be linked to only one
enabled method of a given gateway type. Disable Y, or remove the channel from one of the two — see
[Multiple channels and accounts](Multiple-Channels-and-Accounts#the-one-rule).

## An order stays in `new` and the money was taken

The notification from Payplug did not arrive or was not processed.

- Run `bin/console payplug:update-payment-state` — see
  [When a notification is lost](Webhooks-and-Logging#when-a-notification-is-lost).
- Check the shop is reachable from the internet over HTTPS.
- For **Hosted Fields**, check the receiver `https://your-shop.example.com/payplug/v2/ipn` is
  registered for your merchant account — see [Hosted Fields](Hosted-Fields).
- Read the `payplug` log channel — see [Logging](Webhooks-and-Logging#logging).

## Saving a Hosted Fields method fails

*"Advanced features require an Account ID, please contact your Account Manager."* — fill in the
**Account ID** your account manager gave you. See [Hosted Fields](Hosted-Fields#what-you-need).

## A refund fails

- Is the gateway listed in `sylius_refund.supported_gateways`?
  ([Installation, step 4](Installation#4-declare-payplug-as-a-refundable-gateway))
- Is the amount at least **€0.10**?
- **Oney**: is the payment inside its refund window? The back-office message gives the date and time
  from which it can be refunded, or at which the period ended. (Before 2.4.0: has 48 hours elapsed
  since the last transaction?)
- **Hosted Fields**: the back office states when Payplug created the payment without a payment
  reference; nothing is sent to Payplug.
- Is the payment method still connected? A disconnected method cannot refund. See
  [Refunds](Refunds).

## Integrated Payment fails or shows an error

Since 2.4.0 the initialisation answers with a JSON status, and the shopper sees an error message
instead of an endless loader:

| Status | `error` | Meaning |
|---|---|---|
| 403 | `invalid_csrf_token` | The token the page gives to the script is missing, expired or belongs to another order. On a custom theme, the template or script override does not send it — see [Upgrading](Upgrading). |
| 405 | | The route was called with GET. It accepts POST only. |
| 409 | `order_already_paid` | The order is already paid. |
| 409 | `payment_not_payable` | The last payment is no longer new, or its Payplug payment is already paid or authorized. |
| 503 | `payment_status_unavailable` | Payplug could not tell the status of the existing payment. Retry. |

Nothing is created at Payplug and nothing is changed on any of these.

## Apple Pay returns 405

The Apple Pay routes accept POST only since 2.4.0. A script, theme or monitor calling them with GET
must switch to POST — and a monitor should not call them at all, as they change the order.

## The Oney popin shows an error

Since 2.4.0 the missing-information popin answers only for the visitor's own order: a `403` means the
logged-in visitor does not own it, and an anonymous visitor is sent to the login page. A `422` on the
email field means that email belongs to another customer with an account.

## A deferred payment cannot be captured

See [When Payplug refuses](Deferred-Capture#when-payplug-refuses): the authorization may have
lapsed, the amount may exceed what remains, or another operation is in progress.

## Connected account reads "Re-authenticate to display the connected account"

The method was connected before the plugin began recording the account. Payments keep working;
tick **Force OAuth reconnection** and **Update** to fill it in.

## Still stuck

Open an issue on [GitHub](https://github.com/payplug/SyliusPayPlugPlugin/issues), or contact your
Payplug account manager for anything about the account itself — activating a payment method, its
limits, a test environment.
