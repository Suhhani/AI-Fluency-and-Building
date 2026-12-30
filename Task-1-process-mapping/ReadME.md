# Task 01 – Map a Real Workflow

## Objective

Understand a business process by identifying the people, tools and hand-offs involved at each stage.

## Selected Workflow

Online shopping order – from product selection to successful delivery confirmation.

I chose this workflow because online shopping is familiar, but completing a single order requires coordination between several teams and systems.



## People and Tools

| Person or System   | Responsibility             | Tool |

| Customer           | Place order and            | Shopping app |
                       confirm receipt 
| Payment provider   | Verify payment             | Payment gateway |
| Order management   | Manage order status        | OMS |
  system 
| Inventory system   | Check and reserve stock    | Inventory software |
| Warehouse staff    | Pick the ordered product   | WMS and scanner |
| Packing staff      | Pack and label the parcel  | Label printer |
| Courier staff      | Collect and transport parcel | Shipping system |
| Delivery hub staff | Sort and assign shipments  | Logistics system |
| Delivery partner   | Deliver and record receipt | Delivery app and 
                                                    GPS |
## Exception Handling

- Failed payment: The customer can retry or cancel.
- Product unavailable: The order is cancelled and a refund is initiated.
- Customer unavailable: Delivery is rescheduled.

## Key Observation

The process does not end when the parcel reaches the customer. Proof of delivery must be recorded, the order status must be updated and the customer must receive confirmation.

A missed hand-off at any stage can lead to delays or incorrect order information.

## Scope

This map represents a typical prepaid online shopping order. It is not based on the internal operations of a specific retailer.

## References

- [Camunda – BPMN learning resource](https://camunda.com/)
- [Draw.io](https://app.diagrams.net/)