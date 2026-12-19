# InboxUnreadCountNotice

Present on an API-key inbox read while the workspace has no webhook switched on. Never an error.

## Example Usage

```typescript
import { InboxUnreadCountNotice } from "bereach/models/operations";

let value: InboxUnreadCountNotice = {
  code: "webhooks_available",
  message: "<value>",
  docs: "https://menacing-bookend.com",
  pollIntervalSeconds: 629296,
};
```

## Fields

| Field                                                                                                                     | Type                                                                                                                      | Required                                                                                                                  | Description                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `code`                                                                                                                    | [operations.InboxUnreadCountCodeWebhooksAvailable](../../models/operations/inbox-unread-count-code-webhooks-available.md) | :heavy_check_mark:                                                                                                        | N/A                                                                                                                       |
| `message`                                                                                                                 | *string*                                                                                                                  | :heavy_check_mark:                                                                                                        | A sentence for a person: the workspace webhook replaces polling the inbox.                                                |
| `docs`                                                                                                                    | *string*                                                                                                                  | :heavy_check_mark:                                                                                                        | The webhooks section of the API reference.                                                                                |
| `pollIntervalSeconds`                                                                                                     | *number*                                                                                                                  | :heavy_check_mark:                                                                                                        | The shortest useful wait between two inbox reads, in seconds.                                                             |