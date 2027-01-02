# ConnectProfileList

Only present on a dryRun response: which list this call would actually target, and its real current state.

## Example Usage

```typescript
import { ConnectProfileList } from "bereach/models/operations";

let value: ConnectProfileList = {
  name: "<value>",
  isNew: true,
  totalMembers: 1340.32,
};
```

## Fields

| Field                                                                                                                                     | Type                                                                                                                                      | Required                                                                                                                                  | Description                                                                                                                               |
| ----------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `name`                                                                                                                                    | *string*                                                                                                                                  | :heavy_check_mark:                                                                                                                        | N/A                                                                                                                                       |
| `isNew`                                                                                                                                   | *boolean*                                                                                                                                 | :heavy_check_mark:                                                                                                                        | True if this account has no invitation line of this name yet and a real call would start one. An invitation line is not a list of people. |
| `totalMembers`                                                                                                                            | *number*                                                                                                                                  | :heavy_check_mark:                                                                                                                        | How many people are already in this invitation line, before this call.                                                                    |