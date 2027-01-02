# PublicFindPeopleEmployer

The person's current employer, from that company's own record, when one was read for them.

## Example Usage

```typescript
import { PublicFindPeopleEmployer } from "bereach/models/operations";

let value: PublicFindPeopleEmployer = {
  name: "<value>",
  employees: 470.71,
  industry: "<value>",
  hq: {
    city: "Krystalberg",
    postcode: "36100",
    country: "United Kingdom",
  },
  linkedinUrl: "https://wavy-pendant.net",
  website: "<value>",
  readAt: "<value>",
};
```

## Fields

| Field                                                                             | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `name`                                                                            | *string*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |
| `employees`                                                                       | *number*                                                                          | :heavy_check_mark:                                                                | How many people the company employs, by its own record.                           |
| `industry`                                                                        | *string*                                                                          | :heavy_check_mark:                                                                | What kind of company it is, by its own record.                                    |
| `hq`                                                                              | [operations.PublicFindPeopleHq](../../models/operations/public-find-people-hq.md) | :heavy_check_mark:                                                                | Where its headquarters are.                                                       |
| `founded`                                                                         | *number*                                                                          | :heavy_minus_sign:                                                                | The year it was founded.                                                          |
| `linkedinUrl`                                                                     | *string*                                                                          | :heavy_check_mark:                                                                | The company's own page, when known.                                               |
| `website`                                                                         | *string*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |
| `readAt`                                                                          | *string*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |