# Upgrading

What to do when moving to a new version. The full list, including changes for developers who extend
the plugin, is in [UPGRADE.md](https://github.com/payplug/SyliusPayPlugPlugin/blob/develop/UPGRADE.md)
and the [CHANGELOG](https://github.com/payplug/SyliusPayPlugPlugin/blob/develop/CHANGELOG.md).

> [!NOTE]
> **Not released yet — planned for version 2.4.0.** The steps below apply when upgrading to 2.4.0.

## To 2.4.0

1. **Update the plugin and run the migrations**, as in [Installation](Installation):

   ```bash
   composer update payplug/sylius-payplug-plugin
   bin/console doctrine:migrations:migrate
   ```

2. **Run once** the command that stores the Payplug limits of Bancontact, Wero and Scalapay:

   ```bash
   bin/console payplug:ppro:refresh
   ```

   Until then these methods are still filtered live from your Payplug account, and a Scalapay method
   saved before the upgrade shows no [widget](Scalapay-Widget). Payment methods not yet connected to
   a Payplug account are skipped. The command exits non-zero if a connected one could not be
   refreshed (see the `payplug` log channel): run it again once Payplug is reachable.
3. **Your Scalapay minimum and maximum are kept.** They become the merchant range of the new
   [PPRO display eligibility](PPRO-Display-Eligibility), adjusted to the Payplug limits if they no
   longer fit.
4. **The Scalapay widget is off** until you turn a page on, in the *Scalapay widget* block of the
   payment method. A custom theme that shows the price elsewhere than the Sylius 2 default theme must
   set its own amount selectors there.
5. **Admin assets**: if your application lists the plugin's controllers in its own
   `assets/admin/controllers.json`, add `ppro-eligibility` (`"enabled": true, "fetch": "lazy"`) under
   `@payplug/sylius-payplug-plugin`, then rebuild. Without it the live form validation does not run
   (the save is still validated on the server).
6. **Test environments**: set `PAYPLUG_HOSTED_FIELDS_SDK_URL` and `PAYPLUG_OAUTH_BASE_URL` to your
   platform's addresses. They default to production. See [Hosted Fields](Hosted-Fields#sdk-url-and-testing).

7. **If your theme overrides a checkout template or script**, check these three, which changed in 2.4.0
   (details in [Checkout changes](Payment-Methods#checkout-changes-in-240)):
   - `shop/integrated/index.html.twig` and `integrated-payment_controller.js` (Integrated Payment):
     the initialisation now needs a token that the template gives to the script. Until your override
     sends it, card payment on that theme fails with a 403.
   - `shop/select_payment/_apple_pay.html.twig` (Apple Pay): the routes take the order token
     (`{'tokenValue': order.tokenValue}`) instead of its id, or the page fails to render.
   - `shop/select_payment/_oney.html.twig` (Oney): pass
     `errorMessage: 'sylius.ui.unexpected_error_occurred'|trans` to the `oney-payment` controller, and
     translate `payplug_sylius_payplug_plugin.form.complete_info.email_unavailable` in any locale other
     than en, fr and it.

   The exact snippets are in [UPGRADE.md](https://github.com/payplug/SyliusPayPlugPlugin/blob/master/UPGRADE.md).

### Behaviour changes to know about

- **The Apple Pay routes accept POST only.** A GET (a script, a monitor, a bookmarked URL) now gets a
  405 and changes nothing. The plugin's own script already uses POST.
- **The Integrated Payment initialisation accepts POST only** and refuses an order that is already
  paid or whose payment can no longer be paid (403 / 409 / 503, see
  [Troubleshooting](Troubleshooting#integrated-payment-fails-or-shows-an-error)).
- **The Oney missing-information popin only answers for the visitor's own order**, and refuses an email
  already used by another customer with an account.
- **Oney refunds** follow the Payplug API refund window instead of a fixed 48 hours — see
  [Refunds](Refunds).
- **Several gateways of one type** may now be enabled, as long as their channels do not overlap — see
  [Multiple channels and accounts](Multiple-Channels-and-Accounts).
- **Payum support and Sylius 1.x support are dropped**; authentication is OAuth2 only (no secret key).
  Merchants must contact Payplug support to switch to the new authentication.
- The leftover Payum code is deprecated and removed in early 2027. If you never imported
  `config/services/gateway.xml` in your application, nothing affects you.

### If you extend the plugin

Several constructors and interfaces changed (for example `PayPlugApiClientFactoryInterface::create()`
is replaced by `createForPaymentMethod()`, and `findOneByGatewayName()` is deprecated). Read the
*Breaking changes* table of the CHANGELOG before upgrading.
