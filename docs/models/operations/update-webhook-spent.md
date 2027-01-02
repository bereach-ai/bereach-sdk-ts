# UpdateWebhookSpent

What this call spent, in money.

## Example Usage

```typescript
import { UpdateWebhookSpent } from "bereach/models/operations";

let value: UpdateWebhookSpent = {
  amount: 6038.97,
  currency: "EUR",
  text: "<value>",
};
```

## Fields

| Field                                                                                  | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `amount`                                                                               | *number*                                                                               | :heavy_check_mark:                                                                     | The money spent.                                                                       |
| `currency`                                                                             | [operations.UpdateWebhookCurrency](../../models/operations/update-webhook-currency.md) | :heavy_check_mark:                                                                     | N/A                                                                                    |
| `text`                                                                                 | *string*                                                                               | :heavy_check_mark:                                                                     | The amount as a person reads it, with its currency.                                    |