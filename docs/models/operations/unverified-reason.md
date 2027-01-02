# UnverifiedReason

On a row with an email and verified null, why it is not confirmed. catch_all: the company's mail server accepts every address, so no check can confirm one mailbox. undecided: the check answered without deciding. not_checked: the check could not be made this time; asking for this person again checks it, free. null on every other row.

## Example Usage

```typescript
import { UnverifiedReason } from "bereach/models/operations";

let value: UnverifiedReason = "undecided";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"catch_all" | "undecided" | "not_checked" | Unrecognized<string>
```