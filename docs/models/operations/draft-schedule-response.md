# DraftScheduleResponse

Messages put in line

## Example Usage

```typescript
import { DraftScheduleResponse } from "bereach/models/operations";

let value: DraftScheduleResponse = {
  success: true,
  scheduled: 850026,
  queued: 710988,
  requeued: 835698,
  alreadyQueued: 250951,
  skipped: [],
  invitesQueued: 603545,
  accounts: [
    "<value 1>",
  ],
  edited: 116558,
  notEdited: [],
  creditsUsed: 92245,
  retryAfter: 85981,
};
```

## Fields

| Field                                                                                                                | Type                                                                                                                 | Required                                                                                                             | Description                                                                                                          |
| -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `success`                                                                                                            | *true*                                                                                                               | :heavy_check_mark:                                                                                                   | N/A                                                                                                                  |
| `scheduled`                                                                                                          | *number*                                                                                                             | :heavy_check_mark:                                                                                                   | Total now in line: messages queued, put back, or already there.                                                      |
| `queued`                                                                                                             | *number*                                                                                                             | :heavy_check_mark:                                                                                                   | Messages that entered the line.                                                                                      |
| `requeued`                                                                                                           | *number*                                                                                                             | :heavy_check_mark:                                                                                                   | Messages that could not be sent before and are back in line.                                                         |
| `alreadyQueued`                                                                                                      | *number*                                                                                                             | :heavy_check_mark:                                                                                                   | Messages that were already in line.                                                                                  |
| `bumped`                                                                                                             | *number*                                                                                                             | :heavy_minus_sign:                                                                                                   | Among alreadyQueued, messages moved to the front.                                                                    |
| `skipped`                                                                                                            | [operations.DraftScheduleSkipped](../../models/operations/draft-schedule-skipped.md)[]                               | :heavy_check_mark:                                                                                                   | Rows the line would not take, each with the reason.                                                                  |
| `invitesQueued`                                                                                                      | *number*                                                                                                             | :heavy_check_mark:                                                                                                   | Invitations put in line for people not connected yet.                                                                |
| `accounts`                                                                                                           | *string*[]                                                                                                           | :heavy_check_mark:                                                                                                   | The connected accounts whose lines gained a message.                                                                 |
| `note`                                                                                                               | *string*                                                                                                             | :heavy_minus_sign:                                                                                                   | Present when a send time was passed: it was ignored, and this says why.                                              |
| `edited`                                                                                                             | *number*                                                                                                             | :heavy_check_mark:                                                                                                   | Messages whose words were changed.                                                                                   |
| `notEdited`                                                                                                          | [operations.NotEdited](../../models/operations/not-edited.md)[]                                                      | :heavy_check_mark:                                                                                                   | Edits not applied, with the status the message was in: only a draft's words change, and blank text is never applied. |
| `creditsUsed`                                                                                                        | *number*                                                                                                             | :heavy_check_mark:                                                                                                   | Credits this call spent, net of anything given back, for code. 0 when nothing was charged.                           |
| `spent`                                                                                                              | [operations.DraftScheduleSpent](../../models/operations/draft-schedule-spent.md)                                     | :heavy_minus_sign:                                                                                                   | What this call spent, in money.                                                                                      |
| `retryAfter`                                                                                                         | *number*                                                                                                             | :heavy_check_mark:                                                                                                   | Seconds to wait before another call of the same type. 0 means no wait is needed.                                     |