# FirstDmScheduledMessageWritten

## Example Usage

```typescript
import { FirstDmScheduledMessageWritten } from "bereach/models/operations";

let value: FirstDmScheduledMessageWritten = {
  kind: "written",
  scheduledMessageId: "<id>",
};
```

## Fields

| Field                                                                                             | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `kind`                                                                                            | *"written"*                                                                                       | :heavy_check_mark:                                                                                | N/A                                                                                               |
| `scheduledMessageId`                                                                              | *string*                                                                                          | :heavy_check_mark:                                                                                | N/A                                                                                               |
| `why`                                                                                             | [operations.ScheduledMessageCreateWhy1](../../models/operations/scheduled-message-create-why1.md) | :heavy_minus_sign:                                                                                | N/A                                                                                               |