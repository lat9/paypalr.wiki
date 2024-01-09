When an order is placed using the `paypalr` payment module, there will be a "_Click for Additional Payment Handling Options_" link available when viewing the order's details in your Zen Cart admin console.  Click on that link to view additional information about the payment and perform after-order operations (void, capture, refund and re-authorize) on that order.  The information shown immediately after the order is placed is slightly different, depending on your choice of the **Payment Action** when you configured the payment module.

If you chose `Auth Only`, the payment has been _authorized_ but you do not yet have those funds in your PayPal account.  The information displayed for the order looks similar to:
![image](https://github.com/lat9/paypalr/assets/2685585/02dd9f28-ba32-4c25-95d0-3497d85a9c8e)

When you choose `Final Sale`, the payment has been _captured_ and those funds are in your PayPal account.  The information displayed for the order looks similar to:
![image](https://github.com/lat9/paypalr/assets/2685585/60b02c8e-d6fa-4ae3-9121-afa6b0f23c8d)

