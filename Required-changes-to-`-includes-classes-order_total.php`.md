If you are running a Zen Cart version prior to v2.0.0, there are four (4) notifications that you'll need to add to `/includes/classes/order_total.php`.  Without these changes, the payment module will automatically disable itself on its first storefront use:

- Two (2) in that file's `process` method (lines 68 and 73):

https://github.com/lat9/paypalr/blob/ed5da64247ffc4072a4af025b52c4c97b9d91978/includes/classes/order_total.php#L63-L89

- Two (2) in that file's `pre_confirmation_check` method (lines 194 and 198):

https://github.com/lat9/paypalr/blob/ed5da64247ffc4072a4af025b52c4c97b9d91978/includes/classes/order_total.php#L189-L208