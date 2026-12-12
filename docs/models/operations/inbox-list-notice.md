# InboxListNotice

Present on an API-key inbox read while the workspace has no webhook switched on. Never an error.

## Example Usage

```typescript
import { InboxListNotice } from "bereach/models/operations";

let value: InboxListNotice = {
  code: "webhooks_available",
  message: "<value>",
  docs: "https://wrong-jogging.name/",
  pollIntervalSeconds: 177605,
};
```

## Fields

| Field                                                                                                      | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `code`                                                                                                     | [operations.InboxListCodeWebhooksAvailable](../../models/operations/inbox-list-code-webhooks-available.md) | :heavy_check_mark:                                                                                         | N/A                                                                                                        |
| `message`                                                                                                  | *string*                                                                                                   | :heavy_check_mark:                                                                                         | A sentence for a person: the workspace webhook replaces polling the inbox.                                 |
| `docs`                                                                                                     | *string*                                                                                                   | :heavy_check_mark:                                                                                         | The webhooks section of the API reference.                                                                 |
| `pollIntervalSeconds`                                                                                      | *number*                                                                                                   | :heavy_check_mark:                                                                                         | The shortest useful wait between two inbox reads, in seconds.                                              |