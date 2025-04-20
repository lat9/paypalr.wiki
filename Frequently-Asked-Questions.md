## How Do I Create a PayPal Sandbox Account
Navigate to `https://developer.paypal.com` and follow the instructions there to create your `sandbox` account.  The [PayPal documentation](https://developer.paypal.com/api/rest/) of the REST API gives you additional instructions about how to create your Sandbox credentials.

## Why Aren't Recurring Payments or Card-On-File Options Provided?
Both of those payment-options are available via the PayPal REST API and are planned for future integration. See [this](https://developer.paypal.com/docs/checkout/save-payment-methods/during-purchase/orders-api/cards/) PayPal link for some of the current restrictions and account requirements.

## Why Isn't Venmo Supported?
PayPal doesn't provide a way to test Venmo in `sandbox` mode and I don't (nor do I plan to) have a Venmo account.  If an enterprising soul wants to integrate that payment method into the payment module, I'll certainly entertain a PR (Pull Request)!

## Testing In A `localhost` Environment
You can use your 'live' or 'sandbox' credentials in a `localhost` (e.g. XAMPP, WAMPP or MAMPP) environment _so long as_ you've got an SSL certificate associated with that environment.  The PayPal interface **requires** that the connection be secure for all communications.

Otherwise, the payment module will auto-disable due to its failure to communicate with PayPal and, if debug is enabled, will log something akin to
```
2024-08-11 01:33:56: () validateCredentials: Checking ().handleCurlError for curlPost (v1/oauth2/token) : CURL error ({
"errNum": -2,
"errMsg": "SSL certificate problem: unable to get local issuer certificate", 
```
## Credit Card Icons Overflow
If you've enabled more than 3 credit card types, it's likely that the fourth (and subsequent) icons will 'overflow their space':

![image](https://github.com/user-attachments/assets/a2649298-9654-42b5-aaa6-926df12b0138)

You can correct this by increasing the width of the icon-containing `div` to around `14rem` (it defaults to `11rem`) by adding that to either the site's `stylesheet.css` or `site_specific_styles.php`:
```
.ppr-button-choice label {
  width: 14rem!important;
}
```

![image](https://github.com/user-attachments/assets/a757fcbd-ebbb-4fa5-94d8-9faf9cba9e35)


See [this](https://www.zen-cart.com/showthread.php?229886-PayPal-RESTful-API-Payment-Module&p=1407142) Zen Cart support-thread posting for the report and solution.
