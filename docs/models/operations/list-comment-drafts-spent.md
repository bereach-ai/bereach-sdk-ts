# ListCommentDraftsSpent

What this call spent, in money.

## Example Usage

```typescript
import { ListCommentDraftsSpent } from "bereach/models/operations";

let value: ListCommentDraftsSpent = {
  amount: 1413.41,
  currency: "USD",
  text: "<value>",
};
```

## Fields

| Field                                                                                           | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `amount`                                                                                        | *number*                                                                                        | :heavy_check_mark:                                                                              | The money spent.                                                                                |
| `currency`                                                                                      | [operations.ListCommentDraftsCurrency](../../models/operations/list-comment-drafts-currency.md) | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `text`                                                                                          | *string*                                                                                        | :heavy_check_mark:                                                                              | The amount as a person reads it, with its currency.                                             |