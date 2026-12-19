# SetWebhookResponse

The webhook is saved. `webhook.secret` is present only when it was just created.

## Example Usage

```typescript
import { SetWebhookResponse } from "bereach/models/operations";

let value: SetWebhookResponse = {
  success: true,
  webhook: {
    url: "https://foolhardy-sesame.name",
    events: [],
    enabled: true,
    disabledReason: null,
    secretHint: "<value>",
    createdAt: "1724973699143",
    updatedAt: "1735662950377",
  },
  creditsUsed: 507634,
  retryAfter: 447637,
};
```

## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `success`                                                                                  | *true*                                                                                     | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `webhook`                                                                                  | [operations.SetWebhookWebhook](../../models/operations/set-webhook-webhook.md)             | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `creditsUsed`                                                                              | *number*                                                                                   | :heavy_check_mark:                                                                         | Credits this call spent, net of anything given back, for code. 0 when nothing was charged. |
| `spent`                                                                                    | [operations.SetWebhookSpent](../../models/operations/set-webhook-spent.md)                 | :heavy_minus_sign:                                                                         | What this call spent, in money.                                                            |
| `retryAfter`                                                                               | *number*                                                                                   | :heavy_check_mark:                                                                         | Seconds to wait before another call of the same type. 0 means no wait is needed.           |