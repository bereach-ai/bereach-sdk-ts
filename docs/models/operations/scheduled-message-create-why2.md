# ScheduledMessageCreateWhy2

## Example Usage

```typescript
import { ScheduledMessageCreateWhy2 } from "bereach/models/operations";

let value: ScheduledMessageCreateWhy2 = {
  status: "blocked",
  detail: "<value>",
  position: 597512,
  opensAt: "<value>",
  clearsItself: true,
  fixUrl: "https://blushing-flood.info",
  kind: "<value>",
};
```

## Fields

| Field                                                                                                      | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `status`                                                                                                   | [operations.FirstDmScheduledMessageStatus2](../../models/operations/first-dm-scheduled-message-status2.md) | :heavy_check_mark:                                                                                         | N/A                                                                                                        |
| `detail`                                                                                                   | *string*                                                                                                   | :heavy_check_mark:                                                                                         | Why it has not gone yet, in plain words.                                                                   |
| `position`                                                                                                 | *number*                                                                                                   | :heavy_check_mark:                                                                                         | 1-based place in line when ready; null while set aside.                                                    |
| `opensAt`                                                                                                  | *string*                                                                                                   | :heavy_check_mark:                                                                                         | For `window`, when sending hours reopen; for `accepted`, when the pause before the first message lifts.    |
| `clearsItself`                                                                                             | *boolean*                                                                                                  | :heavy_check_mark:                                                                                         | N/A                                                                                                        |
| `fixUrl`                                                                                                   | *string*                                                                                                   | :heavy_check_mark:                                                                                         | N/A                                                                                                        |
| `kind`                                                                                                     | *string*                                                                                                   | :heavy_check_mark:                                                                                         | N/A                                                                                                        |
| `waitsUntil`                                                                                               | *string*                                                                                                   | :heavy_minus_sign:                                                                                         | A follow-up set for a day (YYYY-MM-DD, the owner's): not before it, dropped if they reply.                 |