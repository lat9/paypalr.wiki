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

Another starting point, from the same mermaid docs:
## [Sequence Diagram](https://mermaid-js.github.io/mermaid/#/sequenceDiagram)
```mermaid
sequenceDiagram
    participant Alice
    participant John

    rect rgb(191, 223, 255)
    note right of Alice: Alice calls John.
    Alice->>+John: Hello John, how are you?
    rect rgb(200, 150, 255)
    Alice->>+John: John, can you hear me?
    John-->>-Alice: Hi Alice, I can hear you!
    end
    John-->>-Alice: I feel great!
    end
    Alice ->>+ John: Did you want to go to the game tonight?
    John -->>- Alice: Yeah! See you there.
```

```mermaid
sequenceDiagram
    participant paypalr
    participant PayPal
    participant webhook

    rect rgb(191, 223, 255)
    paypalr->>+PayPal: createOrder request
    PayPal-->>-paypalr: createOrder response
    paypalr->>+PayPal: confirmPaymentChoice request
    PayPal-->>-webhook: return_url = 'return'
    webhook-->>+paypalr: Customer has chosen payment method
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