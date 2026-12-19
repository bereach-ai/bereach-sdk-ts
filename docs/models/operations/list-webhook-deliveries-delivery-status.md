# ListWebhookDeliveriesDeliveryStatus

pending: not delivered yet, another attempt is due. delivered: answered with a 2xx. failed: every attempt failed.

## Example Usage

```typescript
import { ListWebhookDeliveriesDeliveryStatus } from "bereach/models/operations";

let value: ListWebhookDeliveriesDeliveryStatus = "pending";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"pending" | "delivered" | "failed" | Unrecognized<string>
```