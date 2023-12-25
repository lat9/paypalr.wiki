## PayPal Wallet Flow
```mermaid
sequenceDiagram
    participant paypalr
    participant PayPal
    participant webhook

    rect rgb(191, 223, 255)
    Note over paypalr,PayPal: Zen Cart Checkout, Confirmation Phase
    paypalr->>+PayPal: createOrder(paypal) request
    PayPal-->>-paypalr: createOrder(paypal) response
    paypalr->>+PayPal: confirmPaymentChoice request
    PayPal-->>-webhook: return_url = 'return'
    activate webhook
    webhook-->>-paypalr: Customer has chosen payment method
    end
    rect rgb(152, 251, 152)
    Note over paypalr,PayPal: Zen Cart Checkout, Process Phase
    paypalr->>+PayPal: authorizeOrder/captureOrder request
    PayPal-->>-paypalr: authorizeOrder/captureOrder response
    end
```

## PayPal Credit-Card Flow (no 3DS)
```mermaid
sequenceDiagram
    participant paypalr
    participant PayPal
    participant webhook

    rect rgb(191, 223, 255)
    Note over paypalr,PayPal: Zen Cart Checkout, Confirmation Phase
    paypalr->>+PayPal: createOrder(paypal) request
    PayPal-->>-paypalr: createOrder(paypal) response
    end
    rect rgb(152, 251, 152)
    Note over paypalr,PayPal: Zen Cart Checkout, Process Phase
    paypalr->>+PayPal: createOrder(card) request
    PayPal-->>-paypalr: createOrder(card) response
    end
```

## PayPal Credit-Card Flow (3DS required)
```mermaid
sequenceDiagram
    participant paypalr
    participant PayPal
    participant 3DS
    participant webhook

    rect rgb(191, 223, 255)
    Note over paypalr,PayPal: Zen Cart Checkout, Confirmation Phase
    paypalr->>+PayPal: createOrder(paypal) request
    PayPal-->>-paypalr: createOrder(paypal) response
    end
    rect rgb(152, 251, 152)
    Note over paypalr,PayPal: Zen Cart Checkout, Process Phase
    paypalr->>+PayPal: createOrder(card) request
    PayPal-->>-paypalr: createOrder(card) response
    paypalr->>+3DS: 3DS Authorization request
    activate 3DS
    3DS-->>+webhook: return_url = '3ds_return'
    deactivate 3DS
    activate webhook
    webhook-->>-paypalr: Successful 3DS response
    paypalr->>+PayPal: authorizeOrder/captureOrder request
    PayPal-->>-paypalr: authorizeOrder/captureOrder response
    end
```
