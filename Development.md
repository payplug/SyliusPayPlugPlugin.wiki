# Development

For contributors to the plugin. Merchants installing it do not need this page.

## Assets

The front-end code lives in `assets/` and is delivered as [Symfony UX](https://symfony.com/bundles/StimulusBundle/current/index.html)
Stimulus controllers, declared in `assets/package.json` and `assets/controllers.json`:

| Folder | Content |
|---|---|
| `assets/shop/controllers/` | Checkout controllers: Oney, integrated payment, Hosted Fields, Apple Pay, payment logos |
| `assets/shop/dist/` | The stylesheets the shop controllers import |
| `assets/admin/controllers/` | Admin controllers, such as the live validation of the [PPRO eligibility](PPRO-Display-Eligibility) form |

The plugin no longer has its own bundler: the controllers are compiled by the application's own
asset pipeline (Webpack Encore or Symfony AssetMapper). After changing a controller, rebuild the
application's assets.

If your application lists the plugin's controllers in its own `assets/admin/controllers.json`, a new
controller must be added there, or it never runs.

### Tests

```bash
(cd assets && yarn test)
```

Runs the Node tests of the admin controllers (`node --test`).

### Installing the assets

```bash
bin/console assets:install --symlink
# or, with a theme
bin/console sylius:theme:assets:install --symlink
```

To make it fully compatible with [Sylius Bootstrap Theme](https://github.com/Sylius/BootstrapTheme),
add these lines to the theme's main entrypoint (such as `app.js`):

```js
const $ = require('jquery');
global.$ = global.jQuery = $;
```
