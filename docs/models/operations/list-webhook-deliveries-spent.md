# ListWebhookDeliveriesSpent

What this call spent, in money.

## Example Usage

```typescript
import { ListWebhookDeliveriesSpent } from "bereach/models/operations";

let value: ListWebhookDeliveriesSpent = {
  amount: 733.96,
  currency: "EUR",
  text: "<value>",
};
```

## Fields

| Field                                                                                                   | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `amount`                                                                                                | *number*                                                                                                | :heavy_check_mark:                                                                                      | The money spent.                                                                                        |
| `currency`                                                                                              | [operations.ListWebhookDeliveriesCurrency](../../models/operations/list-webhook-deliveries-currency.md) | :heavy_check_mark:                                                                                      | N/A                                                                                                     |
| `text`                                                                                                  | *string*                                                                                                | :heavy_check_mark:                                                                                      | The amount as a person reads it, with its currency.                                                     |