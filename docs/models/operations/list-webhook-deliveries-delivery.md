# ListWebhookDeliveriesDelivery

## Example Usage

```typescript
import { ListWebhookDeliveriesDelivery } from "bereach/models/operations";

let value: ListWebhookDeliveriesDelivery = {
  id: "<id>",
  eventId: "<id>",
  type: "<value>",
  status: "delivered",
  attempts: 569013,
  lastStatusCode: 614901,
  lastError: "<value>",
  nextAttemptAt: "<value>",
  deliveredAt: "<value>",
  createdAt: "1713536402103",
  payload: {
    "key": "<value>",
    "key1": "<value>",
  },
};
```

## Fields

| Field                                                                                                                | Type                                                                                                                 | Required                                                                                                             | Description                                                                                                          |
| -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                                 | *string*                                                                                                             | :heavy_check_mark:                                                                                                   | N/A                                                                                                                  |
| `eventId`                                                                                                            | *string*                                                                                                             | :heavy_check_mark:                                                                                                   | The event's id, the `webhook-id` header and the body's `id`: the same on every attempt, to deduplicate on.           |
| `type`                                                                                                               | *string*                                                                                                             | :heavy_check_mark:                                                                                                   | N/A                                                                                                                  |
| `status`                                                                                                             | [operations.ListWebhookDeliveriesDeliveryStatus](../../models/operations/list-webhook-deliveries-delivery-status.md) | :heavy_check_mark:                                                                                                   | pending: not delivered yet, another attempt is due. delivered: answered with a 2xx. failed: every attempt failed.    |
| `attempts`                                                                                                           | *number*                                                                                                             | :heavy_check_mark:                                                                                                   | N/A                                                                                                                  |
| `lastStatusCode`                                                                                                     | *number*                                                                                                             | :heavy_check_mark:                                                                                                   | N/A                                                                                                                  |
| `lastError`                                                                                                          | *string*                                                                                                             | :heavy_check_mark:                                                                                                   | A short code for the last failure: `timeout`, `network_error`, `unsafe_address`, or `http_` and the status.          |
| `nextAttemptAt`                                                                                                      | *string*                                                                                                             | :heavy_check_mark:                                                                                                   | N/A                                                                                                                  |
| `deliveredAt`                                                                                                        | *string*                                                                                                             | :heavy_check_mark:                                                                                                   | N/A                                                                                                                  |
| `createdAt`                                                                                                          | *string*                                                                                                             | :heavy_check_mark:                                                                                                   | N/A                                                                                                                  |
| `payload`                                                                                                            | Record<string, *any*>                                                                                                | :heavy_check_mark:                                                                                                   | The exact body sent.                                                                                                 |