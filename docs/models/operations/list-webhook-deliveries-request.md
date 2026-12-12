# ListWebhookDeliveriesRequest

## Example Usage

```typescript
import { ListWebhookDeliveriesRequest } from "bereach/models/operations";

let value: ListWebhookDeliveriesRequest = {};
```

## Fields

| Field                                                                                                                     | Type                                                                                                                      | Required                                                                                                                  | Description                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `status`                                                                                                                  | [operations.ListWebhookDeliveriesQueryParamStatus](../../models/operations/list-webhook-deliveries-query-param-status.md) | :heavy_minus_sign:                                                                                                        | Only the deliveries in this state.                                                                                        |
| `limit`                                                                                                                   | *number*                                                                                                                  | :heavy_minus_sign:                                                                                                        | How many, newest first. 50 when left out.                                                                                 |
| `before`                                                                                                                  | *string*                                                                                                                  | :heavy_minus_sign:                                                                                                        | The `createdAt` of the last delivery of the previous page, to read the next one.                                          |