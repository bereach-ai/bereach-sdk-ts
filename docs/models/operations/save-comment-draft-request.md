# SaveCommentDraftRequest

## Example Usage

```typescript
import { SaveCommentDraftRequest } from "bereach/models/operations";

let value: SaveCommentDraftRequest = {
  postUrl: "https://hurtful-bathhouse.name",
  text: "<value>",
};
```

## Fields

| Field                                                                                                    | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `postUrl`                                                                                                | *string*                                                                                                 | :heavy_check_mark:                                                                                       | The address of the post the comment goes under.                                                          |
| `text`                                                                                                   | *string*                                                                                                 | :heavy_check_mark:                                                                                       | The comment's words, as they will be posted.                                                             |
| `person`                                                                                                 | [operations.SaveCommentDraftPersonRequest](../../models/operations/save-comment-draft-person-request.md) | :heavy_minus_sign:                                                                                       | Who wrote the post, when known.                                                                          |