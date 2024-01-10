The payment-module can be configured to create logs that trace its progress for debugging and/or send admin alert-emails when 'significant' conditions occur, controlled by its ***Debug Mode*** setting.

| Setting Value   | Description                                                 |
| --------------- | ----------------------------------------------------------- |
| `None`          | No trace logs are created; only *critical* alerts are sent. |
| `Alerts Only`   | No trace logs are created; all alerts are sent.             |
| `Log File`      | Trace logs are created; only *critical* alerts are sent.    |
| `Log and Email` | Trace logs are created; all alerts are sent.                |

## Alerts

The payment-module sends alert-emails to the email address defined in ***Configuration :: Email :: Email Address (Displayed to Contact you)*** when it detects *significant* conditions, as configured above.  The module considers some conditions to be ***critical*** and will always result in an email.

| Condition                            | Description                                                  |
| ------------------------------------ | ------------------------------------------------------------ |
| Configuration Automatically Disabled | If the module detects a condition that results in its [auto-disable feature](Configuring-the-Payment-Module#auto-disable-conditions), an alert-email is ***always*** sent. |
| Order Cannot be Created at PayPal    | An order could not be created at PayPal, the alert-email contains the information returned by PayPal indicating the cause of the denial. |
| Order Value Mismatch                 | The order's total amount, as calculated by the payment-module, differ from that calculated by the base Zen Cart. The order is submitted to PayPal without the amount breakdown information that's part of the Level 2/3 data. |
| Lost/Stolen Card Used                | If PayPal's response indicates that a lost, stolen or fraudulent card's use was attempted, an alert-email is ***always*** sent. |
| Unknown Denial Reason                | PayPal's response indicates that a credit-card payment was denied, but doesn't supply a recognized reason for the denial. |
| Order Requires Attention             | PayPal's response to an order's creation indicates that the order is being held for review or, during admin processing, PayPal transactions were returned by PayPal that hadn't been recorded in the site's database. |

## Logging
If configured (see above) to create debug-logs tracing its interactions with PayPal, the payment module creates log files as described below.

### Log File Naming

When the payment-module's trace logs are enabled, the module creates `.log` files in the site's `/logs` sub-directory containing information useful in debugging the module's behavior.  Different file names are used for admin vs. storefront logging.

On the storefront, the log files are named like `paypalr-c-{cid}-ffflll-yyyymmdd.log` where

- {cid} is the `customer_id` performing the checkout
- `ffflll` is the first three characters of the customer's first name followed by the first three characters of the customer's last name.
- `yyyymmdd` is the year/month/day of the activity.

In the admin, the log files are named like `paypalr-adm-a{aid}-o{oID}-yyyymmdd.log` where

- {aid} is the `admin_id` of the admin active during the activity.
- {oID} is the `orders_id` of the order being processed during the activity.
- `yyyymmdd` is the year/month/day of the activity.

### What's Not Logged
To maintain site security, the payment module's logging **never** includes:
1. A record of either the site's `Client ID` or `Client Secret` credentials.
2. A full copy of a customer's credit card number.  Only the first and last four (4) digits of a card number is recorded, e.g. `3766XXXXXXX6961`.
3. The customer's entered CVV value.