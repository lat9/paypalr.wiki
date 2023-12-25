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