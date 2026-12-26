# RecentlyAnswered

Who was already answered and when, with code recently_answered.

## Example Usage

```typescript
import { RecentlyAnswered } from "bereach/models/operations";

let value: RecentlyAnswered = {
  contactId: "<id>",
  name: "<value>",
  repliedAt: "<value>",
  answeredAt: "<value>",
  queued: true,
};
```

## Fields

| Field                                                          | Type                                                           | Required                                                       | Description                                                    |
| -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- |
| `contactId`                                                    | *string*                                                       | :heavy_check_mark:                                             | N/A                                                            |
| `name`                                                         | *string*                                                       | :heavy_check_mark:                                             | N/A                                                            |
| `repliedAt`                                                    | *string*                                                       | :heavy_check_mark:                                             | When the person last replied (ISO 8601).                       |
| `answeredAt`                                                   | *string*                                                       | :heavy_check_mark:                                             | When the other message went out or was put in line (ISO 8601). |
| `queued`                                                       | *boolean*                                                      | :heavy_check_mark:                                             | True when that other message is still waiting to go out.       |