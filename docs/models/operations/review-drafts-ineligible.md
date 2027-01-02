# ReviewDraftsIneligible

Ids that were not in draft, with the status they were in; an edit with blank text is never applied.

## Example Usage

```typescript
import { ReviewDraftsIneligible } from "bereach/models/operations";

let value: ReviewDraftsIneligible = {
  approved: [],
  rejected: [
    {
      id: "<id>",
      currentStatus: null,
    },
  ],
  edited: [],
};
```

## Fields

| Field                                                        | Type                                                         | Required                                                     | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `approved`                                                   | [operations.Approved](../../models/operations/approved.md)[] | :heavy_check_mark:                                           | N/A                                                          |
| `rejected`                                                   | [operations.Rejected](../../models/operations/rejected.md)[] | :heavy_check_mark:                                           | N/A                                                          |
| `edited`                                                     | [operations.Edited](../../models/operations/edited.md)[]     | :heavy_check_mark:                                           | N/A                                                          |