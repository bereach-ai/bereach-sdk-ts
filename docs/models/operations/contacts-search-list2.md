# ContactsSearchList2

## Example Usage

```typescript
import { ContactsSearchList2 } from "bereach/models/operations";

let value: ContactsSearchList2 = {
  id: "<id>",
  name: "<value>",
  people: 485941,
  toInvite: 592894,
  toWrite: 758750,
  invited: 134952,
  accepted: 934190,
  firstMessages: 570914,
  replied: 990648,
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