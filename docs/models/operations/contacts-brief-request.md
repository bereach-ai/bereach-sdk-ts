# ContactsBriefRequest

## Example Usage

```typescript
import { ContactsBriefRequest } from "bereach/models/operations";

let value: ContactsBriefRequest = {
  body: {},
};
```

## Fields

| Field                                                                                                                                                                                  | Type                                                                                                                                                                                   | Required                                                                                                                                                                               | Description                                                                                                                                                                            |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `account`                                                                                                                                                                              | *string*                                                                                                                                                                               | :heavy_minus_sign:                                                                                                                                                                     | Which of your own LinkedIn accounts acts or is read: its id from the account list, its LinkedIn profile address, or the handle in that address. Left out, the default account is used. |
| `body`                                                                                                                                                                                 | [operations.ContactsBriefRequestBody](../../models/operations/contacts-brief-request-body.md)                                                                                          | :heavy_check_mark:                                                                                                                                                                     | N/A                                                                                                                                                                                    |