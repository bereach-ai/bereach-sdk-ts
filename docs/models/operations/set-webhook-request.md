# SetWebhookRequest

## Example Usage

```typescript
import { SetWebhookRequest } from "bereach/models/operations";

let value: SetWebhookRequest = {
  url: "https://personal-grass.name",
};
```

## Fields

| Field                                                                                                             | Type                                                                                                              | Required                                                                                                          | Description                                                                                                       |
| ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `url`                                                                                                             | *string*                                                                                                          | :heavy_check_mark:                                                                                                | The public HTTPS address BeReach calls with a POST for each event.                                                |
| `events`                                                                                                          | [operations.SetWebhookEventRequest](../../models/operations/set-webhook-event-request.md)[]                       | :heavy_minus_sign:                                                                                                | The event types to receive. Left out or empty, every type is sent.                                                |
| `enabled`                                                                                                         | *boolean*                                                                                                         | :heavy_minus_sign:                                                                                                | False switches the webhook off: nothing is sent and nothing is queued until it is true again. Left out, it is on. |