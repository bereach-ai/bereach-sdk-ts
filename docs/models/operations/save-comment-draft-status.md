# SaveCommentDraftStatus

draft: waiting for the user's approval. approved: the user approved it, to post from their own browser.

## Example Usage

```typescript
import { SaveCommentDraftStatus } from "bereach/models/operations";

let value: SaveCommentDraftStatus = "approved";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"draft" | "approved" | Unrecognized<string>
```