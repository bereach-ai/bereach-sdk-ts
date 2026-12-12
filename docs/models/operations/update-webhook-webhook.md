# UpdateWebhookWebhook

## Example Usage

```typescript
import { UpdateWebhookWebhook } from "bereach/models/operations";

let value: UpdateWebhookWebhook = {
  url: "https://descriptive-transom.org/",
  events: [],
  enabled: false,
  disabledReason: "<value>",
  secretHint: "<value>",
  createdAt: "1734430933049",
  updatedAt: "1735680276397",
};
```

## Fields

| Field                                                                                                                   | Type                                                                                                                    | Required                                                                                                                | Description                                                                                                             |
| ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `url`                                                                                                                   | *string*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `events`                                                                                                                | [operations.UpdateWebhookWebhookEvent](../../models/operations/update-webhook-webhook-event.md)[]                       | :heavy_check_mark:                                                                                                      | The event types sent; empty is every type.                                                                              |
| `enabled`                                                                                                               | *boolean*                                                                                                               | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `disabledReason`                                                                                                        | *string*                                                                                                                | :heavy_check_mark:                                                                                                      | Why BeReach switched the webhook off (`gone`: the address answered 410); null when on or switched off by the workspace. |
| `secretHint`                                                                                                            | *string*                                                                                                                | :heavy_check_mark:                                                                                                      | The last four characters of the signing secret, to tell which one is in use.                                            |
| `createdAt`                                                                                                             | *string*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `updatedAt`                                                                                                             | *string*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |