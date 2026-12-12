# PublicFindPostsUnverified

Present when no post found passed the check of who posted: its author's public page did not show the company or location asked, named here.

## Example Usage

```typescript
import { PublicFindPostsUnverified } from "bereach/models/operations";

let value: PublicFindPostsUnverified = "company";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"company" | "location" | Unrecognized<string>
```