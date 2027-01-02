# TestWebhookResponse

The test delivery

## Example Usage

```typescript
import { TestWebhookResponse } from "bereach/models/operations";

let value: TestWebhookResponse = {
  success: true,
  delivery: {
    id: "<id>",
    eventId: "<id>",
    type: "<value>",
    status: "pending",
    attempts: 397722,
    lastStatusCode: 767738,
    lastError: "<value>",
    nextAttemptAt: "<value>",
    deliveredAt: "<value>",
    createdAt: "1705266813905",
    payload: {
      "key": "<value>",
    },
  },
  creditsUsed: 638386,
  retryAfter: 188917,
};
```

## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `success`                                                                                  | *true*                                                                                     | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `delivery`                                                                                 | [operations.TestWebhookDelivery](../../models/operations/test-webhook-delivery.md)         | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `creditsUsed`                                                                              | *number*                                                                                   | :heavy_check_mark:                                                                         | Credits this call spent, net of anything given back, for code. 0 when nothing was charged. |
| `spent`                                                                                    | [operations.TestWebhookSpent](../../models/operations/test-webhook-spent.md)               | :heavy_minus_sign:                                                                         | What this call spent, in money.                                                            |
| `retryAfter`                                                                               | *number*                                                                                   | :heavy_check_mark:                                                                         | Seconds to wait before another call of the same type. 0 means no wait is needed.           |