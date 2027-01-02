# ReviewCommentDraftsResponse

What changed

## Example Usage

```typescript
import { ReviewCommentDraftsResponse } from "bereach/models/operations";

let value: ReviewCommentDraftsResponse = {
  success: true,
  approved: [],
  deleted: [],
  notFound: [],
  creditsUsed: 946962,
  retryAfter: 733864,
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `success`                                                                                     | *true*                                                                                        | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `approved`                                                                                    | *string*[]                                                                                    | :heavy_check_mark:                                                                            | Ids now approved.                                                                             |
| `deleted`                                                                                     | *string*[]                                                                                    | :heavy_check_mark:                                                                            | Ids removed.                                                                                  |
| `notFound`                                                                                    | *string*[]                                                                                    | :heavy_check_mark:                                                                            | Ids that match no draft kept.                                                                 |
| `creditsUsed`                                                                                 | *number*                                                                                      | :heavy_check_mark:                                                                            | Credits this call spent, net of anything given back, for code. 0 when nothing was charged.    |
| `spent`                                                                                       | [operations.ReviewCommentDraftsSpent](../../models/operations/review-comment-drafts-spent.md) | :heavy_minus_sign:                                                                            | What this call spent, in money.                                                               |
| `retryAfter`                                                                                  | *number*                                                                                      | :heavy_check_mark:                                                                            | Seconds to wait before another call of the same type. 0 means no wait is needed.              |