# Refunds

Refunds are issued from the Sylius back office, through
[Sylius Refund Plugin](https://github.com/Sylius/RefundPlugin); the Payplug plugin sends the
money back through Payplug.

## Before you can refund

- The gateway must be listed in `sylius_refund.supported_gateways`
  ([Installation, step 4](Installation#4-declare-payplug-as-a-refundable-gateway)). A payment
  made through a gateway missing there cannot be refunded through Payplug, and nothing warns you
  at install time.
- **[wkhtmltopdf](https://wkhtmltopdf.org/)** must be installed: the Refund Plugin needs it to
  generate credit memos.

## Rules

| Rule | Detail |
|---|---|
| Full or partial | Both are supported |
| Minimum amount | **€0.10** per refund request |
| Oney | Refunded as soon as the Payplug API reports the payment as refundable. Outside that window the back office states the date and time from which the refund is possible, or at which the refund period ended. *(From 2.4.0; before, a fixed 48 hours after the last transaction.)* |
| Hosted Fields | A payment that Payplug created without a payment reference is refused with a clear message in the back office, and nothing is sent to Payplug |
| Deferred capture | Cancel *before* capturing; once part is captured, refund the captured part — see [Deferred capture](Deferred-Capture) |

## Several accounts

Each refund goes through the connection of the payment method that took the payment, so in a
[multi-account setup](Multiple-Channels-and-Accounts) a refund always returns through the account
that was paid. Do not disconnect or disable a payment method that still has refunds to make.

## If a refund fails

See [Troubleshooting](Troubleshooting#a-refund-fails).
