# ListCommentDraftsResponse

The comment drafts

## Example Usage

```typescript
import { ListCommentDraftsResponse } from "bereach/models/operations";

let value: ListCommentDraftsResponse = {
  success: true,
  drafts: [],
  total: 605539,
  creditsUsed: 305059,
  retryAfter: 798014,
};
```

## Fields

| Field                                                                                       | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `success`                                                                                   | *true*                                                                                      | :heavy_check_mark:                                                                          | N/A                                                                                         |
| `drafts`                                                                                    | [operations.ListCommentDraftsDraft](../../models/operations/list-comment-drafts-draft.md)[] | :heavy_check_mark:                                                                          | N/A                                                                                         |
| `total`                                                                                     | *number*                                                                                    | :heavy_check_mark:                                                                          | How many are kept with this status, all of them.                                            |
| `creditsUsed`                                                                               | *number*                                                                                    | :heavy_check_mark:                                                                          | Credits this call spent, net of anything given back, for code. 0 when nothing was charged.  |
| `spent`                                                                                     | [operations.ListCommentDraftsSpent](../../models/operations/list-comment-drafts-spent.md)   | :heavy_minus_sign:                                                                          | What this call spent, in money.                                                             |
| `retryAfter`                                                                                | *number*                                                                                    | :heavy_check_mark:                                                                          | Seconds to wait before another call of the same type. 0 means no wait is needed.            |