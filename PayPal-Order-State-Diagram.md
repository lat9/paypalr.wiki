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