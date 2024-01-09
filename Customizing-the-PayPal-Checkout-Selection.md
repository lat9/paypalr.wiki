You can customize the display of the payment-module's selection fields in a couple of ways.

## Overriding the Selection's CSS

If you want to change the layout (at your own risk) or the coloring of the 'paypal' vs. 'card' active selection, copy `/includes/modules/payment/paypal/PayPalRestful/paypalr.css` to your active template's `/css` directory and make your changes there.  The payment module looks first for that file in the active template directory and loads its default if not found.

## Choose a Different Color "PayPal" Button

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
| YELLOW (the default)                        |  ![image](https://github.com/lat9/paypalr/assets/2685585/64f93c1d-887c-4566-9be9-0b3a5f6bb46f) |
| WHITE                                       |  ![image](https://github.com/lat9/paypalr/assets/2685585/5f10b8f7-fdff-488c-be7d-db71efa4e5ea) |
| GREY                                        |  ![image](https://github.com/lat9/paypalr/assets/2685585/be518f4a-16d0-4f1f-b481-fa61e5d6bb0d) |
| BLUE                                        |  ![image](https://github.com/lat9/paypalr/assets/2685585/2301bdcf-9e17-4ce5-a85a-b2446b9761db) |

