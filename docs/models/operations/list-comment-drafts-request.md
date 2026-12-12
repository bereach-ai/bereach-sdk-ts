# ListCommentDraftsRequest

## Example Usage

```typescript
import { ListCommentDraftsRequest } from "bereach/models/operations";

let value: ListCommentDraftsRequest = {};
```

## Fields

| Field                                                                                                             | Type                                                                                                              | Required                                                                                                          | Description                                                                                                       |
| ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `status`                                                                                                          | [operations.ListCommentDraftsQueryParamStatus](../../models/operations/list-comment-drafts-query-param-status.md) | :heavy_minus_sign:                                                                                                | Only drafts waiting for approval, or only approved ones.                                                          |
| `limit`                                                                                                           | *number*                                                                                                          | :heavy_minus_sign:                                                                                                | How many to return, newest first.                                                                                 |