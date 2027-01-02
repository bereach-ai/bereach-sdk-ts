# RotateWebhookSecretResponse

The new secret

## Example Usage

```typescript
import { RotateWebhookSecretResponse } from "bereach/models/operations";

let value: RotateWebhookSecretResponse = {
  success: true,
  webhook: {
    url: "https://nocturnal-tentacle.name/",
    events: [],
    enabled: true,
    disabledReason: "<value>",
    secretHint: "<value>",
    createdAt: "1706284565549",
    updatedAt: "1735674767483",
    secret: "<value>",
  },
  creditsUsed: 872686,
  retryAfter: 401878,
};
```

## Fields

| Field                                                                                             | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `success`                                                                                         | *true*                                                                                            | :heavy_check_mark:                                                                                | N/A                                                                                               |
| `webhook`                                                                                         | [operations.RotateWebhookSecretWebhook](../../models/operations/rotate-webhook-secret-webhook.md) | :heavy_check_mark:                                                                                | N/A                                                                                               |
| `creditsUsed`                                                                                     | *number*                                                                                          | :heavy_check_mark:                                                                                | Credits this call spent, net of anything given back, for code. 0 when nothing was charged.        |
| `spent`                                                                                           | [operations.RotateWebhookSecretSpent](../../models/operations/rotate-webhook-secret-spent.md)     | :heavy_minus_sign:                                                                                | What this call spent, in money.                                                                   |
| `retryAfter`                                                                                      | *number*                                                                                          | :heavy_check_mark:                                                                                | Seconds to wait before another call of the same type. 0 means no wait is needed.                  |