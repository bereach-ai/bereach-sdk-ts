# Result

## Example Usage

```typescript
import { Result } from "bereach/models/operations";

let value: Result = {
  invitationId: "<id>",
  status: "waiting",
};
```

## Fields

| Field                                                                                        | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `invitationId`                                                                               | *string*                                                                                     | :heavy_check_mark:                                                                           | N/A                                                                                          |
| `status`                                                                                     | [operations.WithdrawInvitationStatus](../../models/operations/withdraw-invitation-status.md) | :heavy_check_mark:                                                                           | N/A                                                                                          |
| `reason`                                                                                     | *string*                                                                                     | :heavy_minus_sign:                                                                           | N/A                                                                                          |