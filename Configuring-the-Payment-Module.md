Once you've copied all the payment-module's files to your site's file-system and [created your PayPal REST credentials](../wiki/Creating-PayPal-Credentials), log into your admin and navigate to _**Modules :: Payment**_ to install the PayPal Checkout (RESTful) module.  The module provides the following configuration settings:

| Name                                   | Description                                                  |
| -------------------------------------- | ------------------------------------------------------------ |
| Module Version                         | Displays currently-installed version of the payment-module (read-only). |
| Enable this Payment module?            | Choose `True` to enable the module fully (both storefront and admin), `False` to disable the module fully (the default) or `Retired` to enable the module _only _during admin processing.  Use the _**Retired**_ setting if you are planning to remove this payment module but still have administrative actions to perform against orders placed with this module.. The payment module will _automatically disable itself_ if it finds itself in an unsupported configuration; see [this](#auto-disable-conditions) section for additional information. |
| Store (Brand) Name at PayPal           | The name of your store as it should appear on the PayPal login page. If blank, your store name will be used. |
| Store (Sub-Brand) Identifier at PayPal | On customer credit card statements, your company name will show as `PAYPAL*(yourname)*(your-sub-brand-name)` (max 22 letters for (yourname)*(your-sub-brand-name)). You can add the sub-brand-name here if you want to differentiate purchases from this store vs any other PayPal sales you make. Okay to leave blank. |
| Payment Action                         | How do you want to obtain payment? Choose one of `Auth Only (All Txns)`, `Final Sale` (default) or `Auth Only (Card Only)`. v1.1.0 introduced the `Auth Only (Card Only)` setting and renamed the `Auth Only` choice to `Auth Only (All Txns)`. When choosing `Auth Only (Card Only)`, PayPal Wallet transactions are handled as a `Final Sale`. |
| Trigger 3D Secure on Every Txn?        | Choose `true` to trigger 3D Secure for **every** transaction, regardless of SCA requirements. **Default: false**. Added in v1.1.0 |
| Accept Credit Cards?                   | Should the payment-module accept credit-card payments? If running **live** transactions, your storefront **must** be configured to use `https` protocol for the card-payments to be accepted! You can disable (the default) or enable card-payments for **_all_** customers and can also limit card-payments _only to account-holders_ (non-guest checkout). |
| PayLater Messaging                     | On which pages should PayPal PayLater messaging be displayed? (It will automatically not be displayed in regions where it is not available; only available in USD, GBP, EUR, AUD.) it will show the lower installment-based pricing for the presented product or cart amount. This may accelerate buying decisions. To disable, leave all unticked. <b>Default: Checkout, Shopping Cart, Product Pages</b>. Added in v1.3.0. |
| Sort order of display                  | Indicate the numeric sort-order in which the module should be displayed. |
| Payment Zone                           | If a zone is selected, the payment-module is enabled on the storefront for only that zone. |
| Environment                            | Choose whether the payment-module is operating in the 'live' (default) or 'sandbox' PayPal environment. |
| Client ID (live)                       | The Client ID from your PayPal API Signature settings under *API Access* for your **live** site. Required when using the **live** environment.<sup>1</sup> |
| Client Secret (live)                   | The Client Secret from your PayPal API Signature settings under *API Access* for your **live** site. Required when using the **live** environment.<sup>1</sup> |
| Client ID (sandbox)                    | The Client ID from your PayPal API Signature settings under *API Access* for your **sandbox** site. Required when using the **sandbox** environment.<sup>1</sup> |
| Client Secret (sandbox)                | The Client Secret from your PayPal API Signature settings under *API Access* for your **sandbox** site. Required when using the **sandbox** environment.<sup>1</sup> |
| Transaction Currency                   | Choose the currency in which orders' values are sent to PayPal. |
| Fall-back Currency                     | If the Transaction Currency is set to _Selected Currency_, what currency should be used as a fall-back when the customer's selected currency is not supported by PayPal? Choose either `USD` or `GBP`. |
| Completed Order Status                 | Set the status of orders successfully paid with this payment module to this value. |
| Set Unpaid Order Status                | Set the status of unpaid orders made with this payment module to this value. |
| Set Refunded Order Status              | Set the status of fully-refunded orders made with this payment module to this value. |
| Set Voided Order Status                | Set the status of voided orders made with this payment module to this value. |
| Set Held Order Status                  | Set the status of orders that are held for review to this value. |
| List handling-fee Order-Totals         | Identify, using a comma-separated list (intervening spaces are OK), any order-total modules &mdash; _other than_ `ot_loworderfee` &mdash; that add a _handling-fee_ element to an order. Leave the setting as an empty string if there are none (the default). |
| List insurance Order-Totals            | Identify, using a comma-separated list (intervening spaces are OK), any order-total modules that add an _insurance_ element to an order. Leave the setting as an empty string if there are none (the default). |
| List discount Order-Totals             | Identify, using a comma-separated list (intervening spaces are OK), any order-total modules — _other than_ `ot_coupon`, `ot_gv` and `ot_group_pricing` — that add a _discount_ element to an order. Leave the setting as an empty string if there are none (the default). |
| Debug Mode                             | Would you like to enable debug mode? A complete detailed log of failed transactions will be emailed to the store owner. Choose either `None` (only critical alerts are emailed, the default), `Alerts Only` to email all alerts without logging, `Log File` to log transactions to a file or `Log and Email` to log transactions to a file and email all alerts. See [this](../wiki/Email-Alerts-and-Logs) wiki page for additional information. |

<sup>1</sup>The _**Client ID/Secret**_ credentials must be entered and considered valid by PayPal for the payment module to be enabled.  If you've set the _**Environment**_ to `live`, set the 'live' credentials; for `sandbox`, set the 'sandbox' credentials.  Both can be set, but only the credentials associated with the active _**Environment**_ are used at any one time.

## Auto-Disable Conditions

Under certain configuration discrepancies, the payment module is inoperable and will automatically disable itself.  An unconditional alert-email is sent to the store owner's email address to identify the issue, if the issue is detected during storefront operation.  You'll need to go back to the payment-module's configuration to re-enable if one of these conditions is reported.

### Missing `CURL` PHP Extension

The payment-module uses PHP's CURL functions to communicate with PayPal.  If that PHP extension isn't loaded, the module cannot operate.

### Missing or Invalid Client ID or Client Secret

The PayPal credentials for the *environment* you're using (**live** or **sandbox**) must be set in the payment module's configuration and PayPal must recognize those credentials as valid for the payment-module to communicate with PayPal.

### Missing Required Observer

If the payment-module's auto-loaded observer (`/includes/classes/observers/auto.paypalrestful.php`) isn't loaded, the payment module cannot create the amount-breakdown required for Level 2/3 data when submitting the order to PayPal.

### Missing Required Notifications

For the payment module to properly calculate the amount-breakdown sent to PayPal, the above observer must be loaded and the required notifications from the `order_total.php` class (introduced in Zen Cart 2.0.0) must be present.  If the observer hasn't received those required notifications, the payment module is automatically disabled.

### Missing Root-Directory Files

Starting with v1.3.1 of the payment module, during the admin's _**Modules :: Payment**_ tool's processing, the payment module automatically copies its required root-directory files (`ppr_listener.php` and `ppr_webhook.php`) from its distribution sub-directory (`/includes/modules/payment/paypal/PayPalRestful`). If a file-system permissions error prevents that copying &mdash; so that the files aren't successfully copied &mdash; the payment module is automatically disabled.