You can customize the display of the payment-module's selection fields in a couple of ways.

## Overriding the Selection's CSS

The payment module provides two _default_ CSS files, one that's been validated with the built-in `responsive_classic` template and one validated with the [ZCA Bootstrap Template](https://www.zen-cart.com/downloads.php?do=file&id=2191): `paypalr.css` and `paypalr_bootstrap.css`.  Both of these _default_ CSS files are distributed in the zip-file's `/includes/modules/payment/paypal/PayPalRestful` directory.

If you want to change the layout (at your own risk) or the coloring of the 'paypal' vs. 'card' active selection, copy the file from that _default_ directory to your active template's `/css` directory and make your changes there.  The payment module looks first for the appropriate CSS file in the active template directory and loads its default if not found.

The CSS selector that controls the inactive-selection coloring is (note that the padding is slightly different between the two CSS file versions):
```
.ppr-button-choice input[type="radio"]+label {
    border: 2px solid #d3d3d3;
}
```

... and the selector that controls the active-selection coloring is:
```
.ppr-button-choice input[type="radio"]:checked+label {
    border: 2px solid #696969;
}
```

## Choose a Different "PayPal" Button Color

If the default PayPal button's color doesn't work with your template's coloring scheme, no problem.  There are a variety of button colors available from PayPal.  Just create a file named `/includes/languages/english/modules/payment/YOUR_TEMPLATE/lang.paypalr.php` that contains:

```php
<?php
/**
 * Language definitions for the paypalr (PayPal Restful Api) payment module.
 *
 * Last updated: v1.0.0
 */
$define = [
    // -----
    // Buttons on checkout_payment page; see https://www.paypal.com/bm/webapps/mpp/logo-center for additional information.
    //
    'MODULE_PAYMENT_PAYPALR_BUTTON_COLOR' => 'WHITE',   //- One of WHITE, YELLOW, GREY or BLUE; defaults to YELLOW.
];
return $define;

```

Unless you want to customize some of the other language constants, that's all you need in that file.  Here's what the various button-colorings look like:

| 'MODULE_PAYMENT_PAYPALR_BUTTON_COLOR' Value | Button |
| ------------------------------------------- | ------ |
| YELLOW (the default)                        |  ![image](https://www.paypalobjects.com/digitalassets/c/website/marketing/apac/C2/logos-buttons/optimize/44_Yellow_PayPal_Pill_Button.png) |
| WHITE                                       |  ![image](https://www.paypalobjects.com/webstatic/mktg/Logo/pp-logo-150px.png) |
| GREY                                        |  ![image](https://www.paypalobjects.com/digitalassets/c/website/marketing/apac/C2/logos-buttons/optimize/44_Grey_PayPal_Pill_Button.png) |
| BLUE                                        |  ![image](https://www.paypalobjects.com/digitalassets/c/website/marketing/apac/C2/logos-buttons/optimize/44_Blue_PayPal_Pill_Button.png) |

## Enabling Credit Card Payments

To enable your customers to pay with credit cards, you'll need first to enable that operation in the payment-module's configuration (**Accept Credit Cards?**).  In addition, you must also have _at least one_ credit card type enabled via _**Configuration :: Credit Cards**_ that is accepted by PayPal.  If no acceptable credit card types are enabled via that configuration section, the credit card payment isn't offered by the payment-module!

PayPal's credit-card processing accepts these credit cards; the images used by the `paypalr` payment-module are located in the `/includes/modules/payment/paypal/PayPalRestful/images` directory.
| Credit Card | Image Name | Image |
| ---- | ---- | ---- |
| American Express | american_express.png | ![american_express](https://github.com/lat9/paypalr/assets/2685585/01d49734-811b-42f0-a573-e460a6c36f82) |
| Discover | discover.png | ![discover](https://github.com/lat9/paypalr/assets/2685585/e2e07c3f-2037-48bc-bc91-7e1775fbaf97) |
| JCB | jcb.png | ![jcb](https://github.com/lat9/paypalr/assets/2685585/53892154-10d0-446f-9f97-ac098bacf9f5) |
| Maestro | maestro.png | ![maestro](https://github.com/lat9/paypalr/assets/2685585/bc524395-56ea-44c8-90bc-59eb725d0914) |
| MasterCard | mastercard.png | ![mastercard](https://github.com/lat9/paypalr/assets/2685585/09a77f7b-0ff4-42e4-b275-91659b2c0107) |
| SOLO | solo.png | ![solo](https://github.com/lat9/paypalr/assets/2685585/d2f732c3-7f16-4681-8477-02381e1d345b) |
| VISA | visa.png | ![visa](https://github.com/lat9/paypalr/assets/2685585/ec891cdc-671f-4e12-a936-67e185fe6bb6) |






