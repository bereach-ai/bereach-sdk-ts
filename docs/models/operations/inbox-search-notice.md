# InboxSearchNotice

Present on an API-key inbox read while the workspace has no webhook switched on. Never an error.

## Example Usage

```typescript
import { InboxSearchNotice } from "bereach/models/operations";

let value: InboxSearchNotice = {
  code: "webhooks_available",
  message: "<value>",
  docs: "https://glass-handover.name/",
  pollIntervalSeconds: 624059,
};
```

## Fields

| Field                                                                                                          | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `code`                                                                                                         | [operations.InboxSearchCodeWebhooksAvailable](../../models/operations/inbox-search-code-webhooks-available.md) | :heavy_check_mark:                                                                                             | N/A                                                                                                            |
| `message`                                                                                                      | *string*                                                                                                       | :heavy_check_mark:                                                                                             | A sentence for a person: the workspace webhook replaces polling the inbox.                                     |
| `docs`                                                                                                         | *string*                                                                                                       | :heavy_check_mark:                                                                                             | The webhooks section of the API reference.                                                                     |
| `pollIntervalSeconds`                                                                                          | *number*                                                                                                       | :heavy_check_mark:                                                                                             | The shortest useful wait between two inbox reads, in seconds.                                                  |