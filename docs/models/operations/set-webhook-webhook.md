# SetWebhookWebhook

## Example Usage

```typescript
import { SetWebhookWebhook } from "bereach/models/operations";

let value: SetWebhookWebhook = {
  url: "https://velvety-hyena.org",
  events: [
    "reply.received",
  ],
  enabled: false,
  disabledReason: "<value>",
  secretHint: "<value>",
  createdAt: "1717078351031",
  updatedAt: "1735688840365",
};
```

## Fields

| Field                                                                                                                   | Type                                                                                                                    | Required                                                                                                                | Description                                                                                                             |
| ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `url`                                                                                                                   | *string*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `events`                                                                                                                | [operations.SetWebhookWebhookEvent](../../models/operations/set-webhook-webhook-event.md)[]                             | :heavy_check_mark:                                                                                                      | The event types sent; empty is every type.                                                                              |
| `enabled`                                                                                                               | *boolean*                                                                                                               | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `disabledReason`                                                                                                        | *string*                                                                                                                | :heavy_check_mark:                                                                                                      | Why BeReach switched the webhook off (`gone`: the address answered 410); null when on or switched off by the workspace. |
| `secretHint`                                                                                                            | *string*                                                                                                                | :heavy_check_mark:                                                                                                      | The last four characters of the signing secret, to tell which one is in use.                                            |
| `createdAt`                                                                                                             | *string*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `updatedAt`                                                                                                             | *string*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `secret`                                                                                                                | *string*                                                                                                                | :heavy_minus_sign:                                                                                                      | The signing secret, given only when the webhook is created or its secret replaced. Keep it: it cannot be read again.    |