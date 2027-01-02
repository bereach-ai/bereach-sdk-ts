# GetConnectionStatusResults

Only when asked with trend true: invitations and first messages that went out in the last 7 days, the last 30 days and in all, and how many were accepted or answered.

## Example Usage

```typescript
import { GetConnectionStatusResults } from "bereach/models/operations";

let value: GetConnectionStatusResults = {
  reading: "<value>",
  last7Days: {
    invited: 405667,
    accepted: 50287,
    acceptanceRate: 47384,
    firstMessages: 5985,
    replied: 888664,
    replyRate: 929290,
  },
  last30Days: {
    invited: 686229,
    accepted: 117239,
    acceptanceRate: 369080,
    firstMessages: 44758,
    replied: 800501,
    replyRate: 406553,
  },
  allTime: {
    invited: 825337,
    accepted: 377155,
    acceptanceRate: 334868,
    firstMessages: 751576,
    replied: 362564,
    replyRate: 120336,
  },
};
```

## Fields

| Field                                                           | Type                                                            | Required                                                        | Description                                                     |
| --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| `reading`                                                       | *string*                                                        | :heavy_check_mark:                                              | One sentence on how to read the counts                          |
| `last7Days`                                                     | [operations.Last7Days](../../models/operations/last7-days.md)   | :heavy_check_mark:                                              | N/A                                                             |
| `last30Days`                                                    | [operations.Last30Days](../../models/operations/last30-days.md) | :heavy_check_mark:                                              | N/A                                                             |
| `allTime`                                                       | [operations.AllTime](../../models/operations/all-time.md)       | :heavy_check_mark:                                              | N/A                                                             |
| `byAccount`                                                     | [operations.ByAccount](../../models/operations/by-account.md)[] | :heavy_minus_sign:                                              | Each account's own results, when there are several              |