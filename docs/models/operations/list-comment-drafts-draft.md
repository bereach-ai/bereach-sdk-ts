# ListCommentDraftsDraft

## Example Usage

```typescript
import { ListCommentDraftsDraft } from "bereach/models/operations";

let value: ListCommentDraftsDraft = {
  id: "<id>",
  postUrl: "https://international-bump.com",
  text: "<value>",
  person: {},
  status: "approved",
  createdAt: "1710819491096",
  updatedAt: "1735641475712",
  approvedAt: "<value>",
};
```

## Fields

| Field                                                                                                   | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                    | *string*                                                                                                | :heavy_check_mark:                                                                                      | The draft's id, the one approve and delete take. One draft per post.                                    |
| `postUrl`                                                                                               | *string*                                                                                                | :heavy_check_mark:                                                                                      | N/A                                                                                                     |
| `text`                                                                                                  | *string*                                                                                                | :heavy_check_mark:                                                                                      | N/A                                                                                                     |
| `person`                                                                                                | [operations.ListCommentDraftsPerson](../../models/operations/list-comment-drafts-person.md)             | :heavy_check_mark:                                                                                      | N/A                                                                                                     |
| `status`                                                                                                | [operations.ListCommentDraftsDraftStatus](../../models/operations/list-comment-drafts-draft-status.md)  | :heavy_check_mark:                                                                                      | draft: waiting for the user's approval. approved: the user approved it, to post from their own browser. |
| `createdAt`                                                                                             | *string*                                                                                                | :heavy_check_mark:                                                                                      | N/A                                                                                                     |
| `updatedAt`                                                                                             | *string*                                                                                                | :heavy_check_mark:                                                                                      | N/A                                                                                                     |
| `approvedAt`                                                                                            | *string*                                                                                                | :heavy_check_mark:                                                                                      | N/A                                                                                                     |