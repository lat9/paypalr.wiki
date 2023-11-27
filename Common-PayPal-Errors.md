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
