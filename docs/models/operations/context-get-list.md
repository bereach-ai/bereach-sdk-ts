# ContextGetList

## Example Usage

```typescript
import { ContextGetList } from "bereach/models/operations";

let value: ContextGetList = {
  id: "<id>",
  name: "<value>",
  people: 438082,
  toInvite: 862418,
  toWrite: 686321,
  invited: 814695,
  accepted: 607195,
  firstMessages: 61884,
  replied: 271746,
};
```

## Fields

| Field                                                              | Type                                                               | Required                                                           | Description                                                        |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `id`                                                               | *string*                                                           | :heavy_check_mark:                                                 | N/A                                                                |
| `name`                                                             | *string*                                                           | :heavy_check_mark:                                                 | N/A                                                                |
| `people`                                                           | *number*                                                           | :heavy_check_mark:                                                 | People in it, not counting removed.                                |
| `toInvite`                                                         | *number*                                                           | :heavy_check_mark:                                                 | Not invited and not in the invitation line.                        |
| `toWrite`                                                          | *number*                                                           | :heavy_check_mark:                                                 | Connected, an older connection too, with no first message written. |
| `invited`                                                          | *number*                                                           | :heavy_check_mark:                                                 | People an invitation went out to, withdrawn or not.                |
| `accepted`                                                         | *number*                                                           | :heavy_check_mark:                                                 | Of invited, who accepted.                                          |
| `firstMessages`                                                    | *number*                                                           | :heavy_check_mark:                                                 | People a first message was sent to.                                |
| `replied`                                                          | *number*                                                           | :heavy_check_mark:                                                 | Of firstMessages, who answered.                                    |