# Update1

The one change made to every person in contactIds.

## Example Usage

```typescript
import { Update1 } from "bereach/models/operations";

let value: Update1 = {};
```

## Fields

| Field                                                                                                                  | Type                                                                                                                   | Required                                                                                                               | Description                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `lifecycleStage`                                                                                                       | [operations.DiscardContactsLifecycleStage1](../../models/operations/discard-contacts-lifecycle-stage1.md)              | :heavy_minus_sign:                                                                                                     | A list change: rejected removes them from the list campaignId names, contact brings them back.                         |
| `notes`                                                                                                                | *string*                                                                                                               | :heavy_minus_sign:                                                                                                     | A note kept on each person.                                                                                            |
| `outreachStatus`                                                                                                       | [operations.DiscardContactsOutreachStatus1](../../models/operations/discard-contacts-outreach-status1.md)              | :heavy_minus_sign:                                                                                                     | N/A                                                                                                                    |
| `doNotContact`                                                                                                         | *boolean*                                                                                                              | :heavy_minus_sign:                                                                                                     | True: never invite or message them, and take them out of every line waiting to send. A lasting exclusion, not a pause. |
| `tags`                                                                                                                 | *operations.DiscardContactsTagsUnion1*                                                                                 | :heavy_minus_sign:                                                                                                     | Tag operations: { add, remove } or { set }                                                                             |