# SaveCommentDraftDraft

## Example Usage

```typescript
import { SaveCommentDraftDraft } from "bereach/models/operations";

let value: SaveCommentDraftDraft = {
  id: "<id>",
  postUrl: "https://wordy-descendant.net/",
  text: "<value>",
  person: {},
  status: "approved",
  createdAt: "1732750614758",
  updatedAt: "1735678094270",
  approvedAt: "<value>",
};
```

## Fields

| Field                                                                                                   | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                    | *string*                                                                                                | :heavy_check_mark:                                                                                      | The draft's id, the one approve and delete take. One draft per post.                                    |
| `postUrl`                                                                                               | *string*                                                                                                | :heavy_check_mark:                                                                                      | N/A                                                                                                     |
| `text`                                                                                                  | *string*                                                                                                | :heavy_check_mark:                                                                                      | N/A                                                                                                     |
| `person`                                                                                                | [operations.SaveCommentDraftDraftPerson](../../models/operations/save-comment-draft-draft-person.md)    | :heavy_check_mark:                                                                                      | N/A                                                                                                     |
| `status`                                                                                                | [operations.SaveCommentDraftStatus](../../models/operations/save-comment-draft-status.md)               | :heavy_check_mark:                                                                                      | draft: waiting for the user's approval. approved: the user approved it, to post from their own browser. |
| `createdAt`                                                                                             | *string*                                                                                                | :heavy_check_mark:                                                                                      | N/A                                                                                                     |
| `updatedAt`                                                                                             | *string*                                                                                                | :heavy_check_mark:                                                                                      | N/A                                                                                                     |
| `approvedAt`                                                                                            | *string*                                                                                                | :heavy_check_mark:                                                                                      | N/A                                                                                                     |