# Update2

## Example Usage

```typescript
import { Update2 } from "bereach/models/operations";

let value: Update2 = {
  contactId: "<id>",
};
```

## Fields

| Field                                                                                                                  | Type                                                                                                                   | Required                                                                                                               | Description                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `lifecycleStage`                                                                                                       | [operations.DiscardContactsLifecycleStage2](../../models/operations/discard-contacts-lifecycle-stage2.md)              | :heavy_minus_sign:                                                                                                     | A list change: rejected removes them from the list campaignId names, contact brings them back.                         |
| `notes`                                                                                                                | *string*                                                                                                               | :heavy_minus_sign:                                                                                                     | A note kept on each person.                                                                                            |
| `outreachStatus`                                                                                                       | [operations.DiscardContactsOutreachStatus2](../../models/operations/discard-contacts-outreach-status2.md)              | :heavy_minus_sign:                                                                                                     | N/A                                                                                                                    |
| `doNotContact`                                                                                                         | *boolean*                                                                                                              | :heavy_minus_sign:                                                                                                     | True: never invite or message them, and take them out of every line waiting to send. A lasting exclusion, not a pause. |
| `tags`                                                                                                                 | *operations.DiscardContactsTagsUnion2*                                                                                 | :heavy_minus_sign:                                                                                                     | Tag operations: { add, remove } or { set }                                                                             |
| `contactId`                                                                                                            | *string*                                                                                                               | :heavy_check_mark:                                                                                                     | N/A                                                                                                                    |