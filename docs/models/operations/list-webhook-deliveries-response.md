# ListWebhookDeliveriesResponse

The deliveries

## Example Usage

```typescript
import { ListWebhookDeliveriesResponse } from "bereach/models/operations";

let value: ListWebhookDeliveriesResponse = {
  success: true,
  deliveries: [
    {
      id: "<id>",
      eventId: "<id>",
      type: "<value>",
      status: "pending",
      attempts: 769674,
      lastStatusCode: 978524,
      lastError: null,
      nextAttemptAt: "<value>",
      deliveredAt: "<value>",
      createdAt: "1721411282505",
      payload: {
        "key": "<value>",
      },
    },
  ],
  nextBefore: "<value>",
  creditsUsed: 611383,
  retryAfter: 576737,
};
```

## Fields

| Field                                                                                                     | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `success`                                                                                                 | *true*                                                                                                    | :heavy_check_mark:                                                                                        | N/A                                                                                                       |
| `deliveries`                                                                                              | [operations.ListWebhookDeliveriesDelivery](../../models/operations/list-webhook-deliveries-delivery.md)[] | :heavy_check_mark:                                                                                        | N/A                                                                                                       |
| `nextBefore`                                                                                              | *string*                                                                                                  | :heavy_check_mark:                                                                                        | N/A                                                                                                       |
| `creditsUsed`                                                                                             | *number*                                                                                                  | :heavy_check_mark:                                                                                        | Credits this call spent, net of anything given back, for code. 0 when nothing was charged.                |
| `spent`                                                                                                   | [operations.ListWebhookDeliveriesSpent](../../models/operations/list-webhook-deliveries-spent.md)         | :heavy_minus_sign:                                                                                        | What this call spent, in money.                                                                           |
| `retryAfter`                                                                                              | *number*                                                                                                  | :heavy_check_mark:                                                                                        | Seconds to wait before another call of the same type. 0 means no wait is needed.                          |