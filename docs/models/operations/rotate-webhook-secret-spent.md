# RotateWebhookSecretSpent

What this call spent, in money.

## Example Usage

```typescript
import { RotateWebhookSecretSpent } from "bereach/models/operations";

let value: RotateWebhookSecretSpent = {
  amount: 9045.89,
  currency: "USD",
  text: "<value>",
};
```

## Fields

| Field                                                                                               | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `amount`                                                                                            | *number*                                                                                            | :heavy_check_mark:                                                                                  | The money spent.                                                                                    |
| `currency`                                                                                          | [operations.RotateWebhookSecretCurrency](../../models/operations/rotate-webhook-secret-currency.md) | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `text`                                                                                              | *string*                                                                                            | :heavy_check_mark:                                                                                  | The amount as a person reads it, with its currency.                                                 |