Starting example from https://gist.github.com/ChristopherA/bffddfdf7b1502215e44cec9fb766dfd

```mermaid
stateDiagram-v2
  [*] --> Unwritten
  
  Unwritten --> Open: Open
  Unwritten --> Void: Void
  
  Open --> Void: Void
  Open --> Cancelled: Cancel
  Open --> Closed: Close
  Open --> Open: Update
  
  Closed --> Open: Open
```

```mermaid
stateDiagram-v2
  [*] --> CREATED
  
  CREATED --> FINAL_CAPTURE: Final Sale
  CREATED --> AUTHORIZED: Auth Only

  FINAL_CAPTURE --> PARTIAL_REFUND: Amt < Value
  FINAL_CAPTURE --> FULL_REFUND: Amt = Value

  PARTIAL_REFUND --> PARTIAL_REFUND: Amt < Value
  PARTIAL_REFUND --> FULL_REFUND: Amt = Value

  AUTHORIZED --> AUTHORIZED: Re-Auth
  AUTHORIZED --> FINAL_CAPTURE: Final Capture
  AUTHORIZED --> PARTIAL_CAPTURE: Not Final Capture
 ```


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

## Another State Diagram
```mermaid
stateDiagram
    direction LR
    [*] --> A
    A --> B
    B --> C
    state B {
      direction LR
      a --> b
    }
    B --> D
```

## Order Placed with PayPal Wallet
```mermaid
stateDiagram
    direction LR
    [*] --> payment
    payment --> selection
    selection --> confirmation
    state confirmation {
      pre_confirmation_check --> createOrder
      createOrder --> pre_confirmation_check
      pre_confirmation_check --> confirmPaymentChoice
    }
```