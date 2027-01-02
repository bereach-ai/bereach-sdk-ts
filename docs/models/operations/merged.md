# Merged

On a merge: from, the name of the list merged in, now archived and holding nobody; peopleAdded, how many people the other list gained; alreadyIn, how many of its people the other list already held.

## Example Usage

```typescript
import { Merged } from "bereach/models/operations";

let value: Merged = {
  from: "<value>",
  peopleAdded: 684091,
  alreadyIn: 559603,
};
```

## Fields

| Field              | Type               | Required           | Description        |
| ------------------ | ------------------ | ------------------ | ------------------ |
| `from`             | *string*           | :heavy_check_mark: | N/A                |
| `peopleAdded`      | *number*           | :heavy_check_mark: | N/A                |
| `alreadyIn`        | *number*           | :heavy_check_mark: | N/A                |