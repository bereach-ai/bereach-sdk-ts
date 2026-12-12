# ReviewCommentDraftsSpent

What this call spent, in money.

## Example Usage

```typescript
import { ReviewCommentDraftsSpent } from "bereach/models/operations";

let value: ReviewCommentDraftsSpent = {
  amount: 9459.98,
  currency: "USD",
  text: "<value>",
};
```

## Fields

| Field                                                                                               | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `amount`                                                                                            | *number*                                                                                            | :heavy_check_mark:                                                                                  | The money spent.                                                                                    |
| `currency`                                                                                          | [operations.ReviewCommentDraftsCurrency](../../models/operations/review-comment-drafts-currency.md) | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `text`                                                                                              | *string*                                                                                            | :heavy_check_mark:                                                                                  | The amount as a person reads it, with its currency.                                                 |