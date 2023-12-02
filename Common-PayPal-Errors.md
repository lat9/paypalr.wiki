Capturing for posterity a collection of common PayPal errors and how to detect them
- Unsupported Currency Submitted
```
 "errNum": 422, "errMsg": "", "curlErrno": 0, "name": "UNPROCESSABLE_ENTITY", "message": "The requested action could not be performed, semantically incorrect, or failed business validation.", "details": [ { "issue": "CURRENCY_NOT_SUPPORTED", "description": "Currency code is not currently supported. Please refer https:\/\/developer.paypal.com\/docs\/integration\/direct\/rest\/currency-codes\/ for list of supported currency codes." } ] }
```

- Totals don't add-up
```
    "errNum": 422,
    "errMsg": "",
    "curlErrno": 0,
    "name": "UNPROCESSABLE_ENTITY",
    "message": "The requested action could not be performed, semantically incorrect, or failed business validation.",
    "details": [
        {
            "field": "\/purchase_units\/@reference_id=='default'\/amount\/value",
            "value": "63.43",
            "issue": "AMOUNT_MISMATCH",
            "description": "Should equal item_total + tax_total + shipping + handling + insurance - shipping_discount - discount."
        }
    ]
```

- Getting `PERMISSION_DENIED` when trying to retrieve transaction status, need to enable "Transaction search" in the PayPal API settings:
![image](https://github.com/lat9/paypalr/assets/2685585/76939edb-51b1-47ea-a5f6-cc77b10ae324)

- Only one re-authorization is allowed days 4-29 after an original AUTHORIZE:
```
{
    "errNum": 422,
    "errMsg": "",
    "curlErrno": 0,
    "name": "UNPROCESSABLE_ENTITY",
    "message": "The requested action could not be performed, semantically incorrect, or failed business validation.",
    "details": [
        {
            "issue": "REAUTHORIZATION_TOO_SOON",
            "description": "A reauthorization is only allowed once from Day 4 to Day 29 since the date of the original authorization."
        }
    ]
}
```
