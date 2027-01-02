# PublicProfileNotice

Present on an API-key read after several single-profile calls in a row: POST /public/profile takes a list. Never an error.

## Example Usage

```typescript
import { PublicProfileNotice } from "bereach/models/operations";

let value: PublicProfileNotice = {
  code: "profiles_in_one_call",
  message: "<value>",
};
```

## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `code`                                                                         | [operations.PublicProfileCode](../../models/operations/public-profile-code.md) | :heavy_check_mark:                                                             | N/A                                                                            |
| `message`                                                                      | *string*                                                                       | :heavy_check_mark:                                                             | N/A                                                                            |