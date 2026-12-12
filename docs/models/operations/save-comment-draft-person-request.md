# SaveCommentDraftPersonRequest

Who wrote the post, when known.

## Example Usage

```typescript
import { SaveCommentDraftPersonRequest } from "bereach/models/operations";

let value: SaveCommentDraftPersonRequest = {};
```

## Fields

| Field                                      | Type                                       | Required                                   | Description                                |
| ------------------------------------------ | ------------------------------------------ | ------------------------------------------ | ------------------------------------------ |
| `name`                                     | *string*                                   | :heavy_minus_sign:                         | The post's author, as the user calls them. |
| `profileUrl`                               | *string*                                   | :heavy_minus_sign:                         | The author's profile address.              |