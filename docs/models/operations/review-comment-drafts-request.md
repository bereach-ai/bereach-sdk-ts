# ReviewCommentDraftsRequest

## Example Usage

```typescript
import { ReviewCommentDraftsRequest } from "bereach/models/operations";

let value: ReviewCommentDraftsRequest = {};
```

## Fields

| Field                                           | Type                                            | Required                                        | Description                                     |
| ----------------------------------------------- | ----------------------------------------------- | ----------------------------------------------- | ----------------------------------------------- |
| `approve`                                       | *string*[]                                      | :heavy_minus_sign:                              | Ids of drafts the user approved.                |
| `delete`                                        | *string*[]                                      | :heavy_minus_sign:                              | Ids of drafts to remove, a posted one included. |