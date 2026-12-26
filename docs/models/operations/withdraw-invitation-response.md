# WithdrawInvitationResponse

Invitation withdrawn

## Example Usage

```typescript
import { WithdrawInvitationResponse } from "bereach/models/operations";

let value: WithdrawInvitationResponse = {
  success: true,
  message: "<value>",
  creditsUsed: 212992,
  retryAfter: 374320,
};
```

## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `success`                                                                                  | *true*                                                                                     | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `message`                                                                                  | *string*                                                                                   | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `invitationId`                                                                             | *string*                                                                                   | :heavy_minus_sign:                                                                         | With one invitationId: the one withdrawn                                                   |
| `withdrawn`                                                                                | *number*                                                                                   | :heavy_minus_sign:                                                                         | With invitations: how many were withdrawn                                                  |
| `notPending`                                                                               | *number*                                                                                   | :heavy_minus_sign:                                                                         | With invitations: already withdrawn, accepted or declined                                  |
| `refused`                                                                                  | *number*                                                                                   | :heavy_minus_sign:                                                                         | With invitations: not withdrawn, the row says why                                          |
| `waiting`                                                                                  | *number*                                                                                   | :heavy_minus_sign:                                                                         | With invitations: not tried, send them again later                                         |
| `results`                                                                                  | [operations.Result](../../models/operations/result.md)[]                                   | :heavy_minus_sign:                                                                         | With invitations: one row for each, a repeated id once                                     |
| `creditsUsed`                                                                              | *number*                                                                                   | :heavy_check_mark:                                                                         | Credits this call spent, net of anything given back, for code. 0 when nothing was charged. |
| `spent`                                                                                    | [operations.WithdrawInvitationSpent](../../models/operations/withdraw-invitation-spent.md) | :heavy_minus_sign:                                                                         | What this call spent, in money.                                                            |
| `retryAfter`                                                                               | *number*                                                                                   | :heavy_check_mark:                                                                         | Seconds to wait before another call of the same type. 0 means no wait is needed.           |