# ContextGetResponse

Session snapshot

## Example Usage

```typescript
import { ContextGetResponse } from "bereach/models/operations";

let value: ContextGetResponse = {
  pipeline: {
    "key": 168068,
  },
  contexts: [
    {
      type: "<value>",
      label: "<value>",
      content: "<value>",
      scope: "<value>",
    },
  ],
  pendingDrafts: 890607,
  failedDrafts: 331104,
  accounts: [
    {
      id: "<id>",
      name: "<value>",
      plan: "<value>",
      headline: "<value>",
      status: "connected",
      isUnlimited: false,
      simulateWrites: false,
      isCurrent: true,
    },
  ],
  lists: [],
  recentEvents: [
    {
      id: "<id>",
      type: "credential:llm_error",
      summary: "<value>",
      metadata: {},
      timestamp: 1769.75,
    },
  ],
};
```

## Fields

| Field                                                                                                                                                                     | Type                                                                                                                                                                      | Required                                                                                                                                                                  | Description                                                                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `pipeline`                                                                                                                                                                | Record<string, *number*>                                                                                                                                                  | :heavy_check_mark:                                                                                                                                                        | The people of the live lists, each counted once: `contact` in a list, `rejected` removed from every list they were in, `total` both. `lead` and `qualified` are always 0. |
| `contexts`                                                                                                                                                                | [operations.Context](../../models/operations/context.md)[]                                                                                                                | :heavy_check_mark:                                                                                                                                                        | N/A                                                                                                                                                                       |
| `pendingDrafts`                                                                                                                                                           | *number*                                                                                                                                                                  | :heavy_check_mark:                                                                                                                                                        | N/A                                                                                                                                                                       |
| `failedDrafts`                                                                                                                                                            | *number*                                                                                                                                                                  | :heavy_check_mark:                                                                                                                                                        | N/A                                                                                                                                                                       |
| `accounts`                                                                                                                                                                | [operations.ContextGetAccount](../../models/operations/context-get-account.md)[]                                                                                          | :heavy_check_mark:                                                                                                                                                        | N/A                                                                                                                                                                       |
| `lists`                                                                                                                                                                   | [operations.ContextGetList](../../models/operations/context-get-list.md)[]                                                                                                | :heavy_check_mark:                                                                                                                                                        | The lists people were last added to, each with where its people stand.                                                                                                    |
| `listsTotal`                                                                                                                                                              | *number*                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                        | Present when lists names only the first of them: how many lists there are.                                                                                                |
| `recentEvents`                                                                                                                                                            | [operations.RecentEvent](../../models/operations/recent-event.md)[]                                                                                                       | :heavy_check_mark:                                                                                                                                                        | N/A                                                                                                                                                                       |