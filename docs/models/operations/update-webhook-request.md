# UpdateWebhookRequest

## Example Usage

```typescript
import { UpdateWebhookRequest } from "bereach/models/operations";

let value: UpdateWebhookRequest = {};
```

## Fields

| Field                                                                                             | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `url`                                                                                             | *string*                                                                                          | :heavy_minus_sign:                                                                                | A new address. The secret stays the same.                                                         |
| `events`                                                                                          | [operations.UpdateWebhookEventRequest](../../models/operations/update-webhook-event-request.md)[] | :heavy_minus_sign:                                                                                | The event types to receive; empty is every type.                                                  |
| `enabled`                                                                                         | *boolean*                                                                                         | :heavy_minus_sign:                                                                                | The off switch: false stops every event for the workspace, true starts them again.                |