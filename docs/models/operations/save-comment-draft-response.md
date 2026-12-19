# SaveCommentDraftResponse

The draft as kept

## Example Usage

```typescript
import { SaveCommentDraftResponse } from "bereach/models/operations";

let value: SaveCommentDraftResponse = {
  success: true,
  draft: {
    id: "<id>",
    postUrl: "https://greedy-video.net",
    text: "<value>",
    person: {},
    status: "approved",
    createdAt: "1704921509875",
    updatedAt: "1735675004770",
    approvedAt: "<value>",
  },
  replaced: false,
  creditsUsed: 169044,
  retryAfter: 566330,
};
```

## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `success`                                                                                  | *true*                                                                                     | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `draft`                                                                                    | [operations.SaveCommentDraftDraft](../../models/operations/save-comment-draft-draft.md)    | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `replaced`                                                                                 | *boolean*                                                                                  | :heavy_check_mark:                                                                         | True when it replaced the draft this post already had.                                     |
| `creditsUsed`                                                                              | *number*                                                                                   | :heavy_check_mark:                                                                         | Credits this call spent, net of anything given back, for code. 0 when nothing was charged. |
| `spent`                                                                                    | [operations.SaveCommentDraftSpent](../../models/operations/save-comment-draft-spent.md)    | :heavy_minus_sign:                                                                         | What this call spent, in money.                                                            |
| `retryAfter`                                                                               | *number*                                                                                   | :heavy_check_mark:                                                                         | Seconds to wait before another call of the same type. 0 means no wait is needed.           |