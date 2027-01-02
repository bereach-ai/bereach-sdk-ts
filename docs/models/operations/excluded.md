# Excluded

With excludeCompanies: what was excluded and what it stopped.

## Example Usage

```typescript
import { Excluded } from "bereach/models/operations";

let value: Excluded = {
  added: 271495,
  already: 504197,
  unreadable: [
    "<value 1>",
    "<value 2>",
  ],
  companies: [
    {
      id: "<id>",
      name: "<value>",
    },
  ],
  stopped: {
    drafts: 990236,
    invites: 813446,
    messages: 505374,
  },
};
```

## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `added`                                                                                    | *number*                                                                                   | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `already`                                                                                  | *number*                                                                                   | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `unreadable`                                                                               | *string*[]                                                                                 | :heavy_check_mark:                                                                         | Companies given that could not be read.                                                    |
| `companies`                                                                                | [operations.DiscardContactsCompany](../../models/operations/discard-contacts-company.md)[] | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `stopped`                                                                                  | [operations.DiscardContactsStopped](../../models/operations/discard-contacts-stopped.md)   | :heavy_check_mark:                                                                         | N/A                                                                                        |