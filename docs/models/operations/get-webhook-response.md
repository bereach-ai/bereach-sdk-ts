# GetWebhookResponse

The webhook, or null

## Example Usage

```typescript
import { GetWebhookResponse } from "bereach/models/operations";

let value: GetWebhookResponse = {
  success: true,
  webhook: {
    url: "https://impure-contrail.biz/",
    events: [
      "invitation.accepted",
    ],
    enabled: true,
    disabledReason: "<value>",
    secretHint: "<value>",
    createdAt: "1707548528119",
    updatedAt: "1735638713281",
  },
  creditsUsed: 769171,
  retryAfter: 25414,
};
```

## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `success`                                                                                  | *true*                                                                                     | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `webhook`                                                                                  | [operations.GetWebhookWebhook](../../models/operations/get-webhook-webhook.md)             | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `creditsUsed`                                                                              | *number*                                                                                   | :heavy_check_mark:                                                                         | Credits this call spent, net of anything given back, for code. 0 when nothing was charged. |
| `spent`                                                                                    | [operations.GetWebhookSpent](../../models/operations/get-webhook-spent.md)                 | :heavy_minus_sign:                                                                         | What this call spent, in money.                                                            |
| `retryAfter`                                                                               | *number*                                                                                   | :heavy_check_mark:                                                                         | Seconds to wait before another call of the same type. 0 means no wait is needed.           |