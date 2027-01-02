# TellTeamRequest

## Example Usage

```typescript
import { TellTeamRequest } from "bereach/models/operations";

let value: TellTeamRequest = {
  about: "complaint",
  words: "<value>",
};
```

## Fields

| Field                                                    | Type                                                     | Required                                                 | Description                                              |
| -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- |
| `about`                                                  | [operations.About](../../models/operations/about.md)     | :heavy_check_mark:                                       | What the request is about.                               |
| `words`                                                  | *string*                                                 | :heavy_check_mark:                                       | The user's request in their own words, as they wrote it. |