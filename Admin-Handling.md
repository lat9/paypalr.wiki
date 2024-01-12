When an order is placed using the `paypalr` payment module, there will be a "_Click for Additional Payment Handling Options_" link available when viewing the order's details in your Zen Cart admin console.  Click on that link to view additional information about the payment and perform after-order operations (void, capture, refund and re-authorize) on that order.  The information shown immediately after the order is placed is slightly different, depending on your choice of the **Payment Action** when you configured the payment module.

If you chose `Auth Only`, the payment has been _authorized_ but you do not yet have those funds in your PayPal account.  The information displayed for the order looks similar to:
![image](https://github.com/lat9/paypalr/assets/2685585/02dd9f28-ba32-4c25-95d0-3497d85a9c8e)

When you choose `Final Sale`, the payment has been _captured_ and those funds are in your PayPal account.  The information displayed for the order looks similar to:
![image](https://github.com/lat9/paypalr/assets/2685585/60b02c8e-d6fa-4ae3-9121-afa6b0f23c8d)

## View Transaction Details
Click the `Details` button associated with the order's primary transaction to view some additional details regarding the information sent to and returned from PayPal.  A modal pop-up is displayed:

![image](https://github.com/lat9/paypalr/assets/2685585/47a84b27-1590-4ec7-8311-27aa8ec20b0a)

## Re-Authorize a Transaction
When an order's payment is initially _authorized_, you might want to re-authorize that transaction.  A couple of scenarios come to mind:
1. You are about to capture the funds for the transaction and want to ensure that the customer's funds are still available.
2. You don't know the actual shipping cost for the order when the order is placed.  You can re-authorize the transaction for up to 115% of the order's original value (not to exceed $75 USD).  This increased authorization is allowed _one time_ during the transaction's 30-day settlement period.

Regardless the reason that you want to re-authorize the transaction, PayPal imposes an `honor period` of three days between authorizations.  If you attempt to re-authorize a transaction during this `honor period`, the associated modal pop-up will let you know and prohibit the PayPal action:

![image](https://github.com/lat9/paypalr/assets/2685585/67d768c3-b823-4de4-8b02-3c1e424f03d1)

Otherwise, the pop-up's initial display contains an input field where you can enter the amount to re-authorize.  Click the `Re-Authorize` button to cause the `Confirm` button to show, then click the `Confirm` button to confirm the action.  You can press the `Close` button at any time to cancel the operation.

| Initial Display | After Clicking `Re-Authorize` |
| ---- | ---- |
| ![image](https://github.com/lat9/paypalr/assets/2685585/f8ffa0da-35c0-4cab-91b1-d27da852439a) | ![image](https://github.com/lat9/paypalr/assets/2685585/e17d5a1d-b8bc-4a73-9ef6-f8c768e49268) |

## Void an Authorization
There are a couple of scenarios in which you might want to void an _authorized_ transaction:
1. The ordered product is discontinued, so the order cannot be fulfilled.
2. The customer ordered two products.  One is discontinued, but the customer agrees to receive the other product.  In this case, you have _captured_ the funds required to deliver that product to the customer and want to remove the 'hold' on the remainder of the funds that is currently present on the customer's account.

Note that a _void_ is irreversible; once an authorization is voided, no additional funds can be captured for the transaction!  You do have the capability to _refund_ all or part of any funds previously _captured_.  When you click the `Void` button associated with the order's _authorization_, an initial pop-up is displayed in which you can copy and paste (as confirmation) the authorization's transaction ID and enter any message to the customer.  Click the `Void` button to cause the `Confirm` button to be displayed, then click the `Confirm` button to confirm the action.  You can click the `Close` button at any time to cancel the action.

| Initial Display | After Clicking `Void` |
| ---- | ---- |
| ![image](https://github.com/lat9/paypalr/assets/2685585/acdd4a38-b203-4f0d-b861-c184e71362ad) | ![image](https://github.com/lat9/paypalr/assets/2685585/0acdf1f5-d731-4619-a127-8c4e237f3110) |

## Capture an Authorized Payment
When an order's payment is initially _authorized_, you will _eventually_ want to capture the funds for that transaction! You can perform _multiple_ captures on an authorized transaction, up to the amount currently authorized.

If you have already captured the full amount authorized or indicated that a previous capture is the final one, the pop-up lets you know that no further captures are available:

![image](https://github.com/lat9/paypalr/assets/2685585/4af00aae-e7e0-4bd5-8447-8b3243ff8427)

Otherwise, the pop-up's initial display contains a form that allows you to:
1. Enter the amount to be captured.  The value entered is limited to the **Remaining to Capture** amount!
2. _Optionally_, indicate that all the remaining funds are to be captured; just tick the associated checkbox.
3. Enter a note to the customer.  The note will be included in any email sent by PayPal and will be recorded as part of the order's status-history if you confirm the capture.
4. _Optionally_, indicate that this is a final capture &mdash; i.e. you will not be performing additional captures for the associated authorization.

Click the `Capture` button to cause the `Confirm` button to show, then click the `Confirm` button to confirm the action.  You can press the `Close` button at any time to cancel the operation.

| Initial Display | After Clicking `Capture` |
| ---- | ---- |
| ![image](https://github.com/lat9/paypalr/assets/2685585/a45aef90-0da3-4167-b356-7b73aaeef0cc) | ![image](https://github.com/lat9/paypalr/assets/2685585/5afbfdb0-caac-44e8-8e4f-93e481401300) |

## Refunding Captured Funds
When all or part of an order's authorized funds have been captured, there are circumstances when a refund is in order.  Funds have been captured if you've configured `paypalr` to perform a **Final Sale** on order completion or if the module's configuration is **Auth Only** and you've captured funds after order placement.  Each individual `capture` is separately refunded; here's an example screenshot of an order that was
1. Originally authorized for $59.99.
2. Re-authorized for $68.98 (the maximum amount).
3. Partially captured $28.98
4. Remaining captured $40.00 (now the full amount).

Note how each separate capture has its own `Refund`.

![image](https://github.com/lat9/paypalr/assets/2685585/9bf96d7a-133f-4b1c-9891-ab47da275325)

The _Refund_ pop-up's initial display contains a form that allows you to:
1. Enter the amount to be refunded.  The value entered is limited to the **Remaining to Refund** amount!
2. _Optionally_, indicate that all the remaining funds are to be refunded; just tick the associated checkbox.
3. Enter a note to the customer.  The note will be included in any email sent by PayPal and will be recorded as part of the order's status-history if you confirm the refund.

Click the `Refund` button to cause the `Confirm` button to show, then click the `Confirm` button to confirm the action.  You can press the `Close` button at any time to cancel the operation.

| Initial Display | After Clicking `Refund` |
| ---- | ---- |
| ![image](https://github.com/lat9/paypalr/assets/2685585/7026b3ff-6c6c-4e16-aabf-7a6a952de8bf) | ![image](https://github.com/lat9/paypalr/assets/2685585/f7a6924c-c908-4af2-ab85-9f511c6d8ac7) |

