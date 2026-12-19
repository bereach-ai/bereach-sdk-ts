# UpdateWebhookResponse

The webhook as it now stands

## Example Usage

```typescript
import { UpdateWebhookResponse } from "bereach/models/operations";

let value: UpdateWebhookResponse = {
  success: true,
  webhook: {
    url: "https://spanish-skeleton.name",
    events: [
      "reply.received",
    ],
    enabled: true,
    disabledReason: "<value>",
    secretHint: "<value>",
    createdAt: "1724520127710",
    updatedAt: "1735671645158",
  },
  creditsUsed: 814549,
  retryAfter: 868115,
};
```

## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `success`                                                                                  | *true*                                                                                     | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `webhook`                                                                                  | [operations.UpdateWebhookWebhook](../../models/operations/update-webhook-webhook.md)       | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `creditsUsed`                                                                              | *number*                                                                                   | :heavy_check_mark:                                                                         | Credits this call spent, net of anything given back, for code. 0 when nothing was charged. |
| `spent`                                                                                    | [operations.UpdateWebhookSpent](../../models/operations/update-webhook-spent.md)           | :heavy_minus_sign:                                                                         | What this call spent, in money.                                                            |
| `retryAfter`                                                                               | *number*                                                                                   | :heavy_check_mark:                                                                         | Seconds to wait before another call of the same type. 0 means no wait is needed.           |