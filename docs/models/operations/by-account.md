# ByAccount

## Example Usage

```typescript
import { ByAccount } from "bereach/models/operations";

let value: ByAccount = {
  account: "06194049",
  last7Days: {
    invited: 534441,
    accepted: 841517,
    acceptanceRate: 137863,
    firstMessages: 856699,
    replied: 343628,
    replyRate: 818323,
  },
  last30Days: {
    invited: 836705,
    accepted: 546865,
    acceptanceRate: 427508,
    firstMessages: 600782,
    replied: 624669,
    replyRate: null,
  },
  allTime: {
    invited: 776288,
    accepted: 673985,
    acceptanceRate: 656627,
    firstMessages: 632705,
    replied: 562260,
    replyRate: 418949,
  },
};
```

## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `account`                                                                           | *string*                                                                            | :heavy_check_mark:                                                                  | N/A                                                                                 |
| `last7Days`                                                                         | [operations.ByAccountLast7Days](../../models/operations/by-account-last7-days.md)   | :heavy_check_mark:                                                                  | N/A                                                                                 |
| `last30Days`                                                                        | [operations.ByAccountLast30Days](../../models/operations/by-account-last30-days.md) | :heavy_check_mark:                                                                  | N/A                                                                                 |
| `allTime`                                                                           | [operations.ByAccountAllTime](../../models/operations/by-account-all-time.md)       | :heavy_check_mark:                                                                  | N/A                                                                                 |