# Folio webhooks

Folio posts JSON events to the studio's registered HTTPS endpoint. A CRM can
use `reminder.sent` to record a [sent reminder](glossary.md#sent-reminder)
in the customer's contact history.

## Interfaces

### Structure

The [partial payment example](invoice-reminders/main.md#scenarios) produces this
event on 10 March.

```json
{
  "id": "evt_81",
  "type": "reminder.sent",
  "invoice_id": "INV-042",
  "sent_at": "2026-03-10T08:00:00Z",
  "amount_minor": 40000,
  "currency": "EUR"
}
```

`sent_at` is the provider's acceptance time in UTC. `amount_minor` is the
balance shown in the email, in the currency's smallest unit. Later payments
do not change the event.

### Behaviour

Each sent reminder has a [distinct event ID](messaging.md#preserve-message-identity-on-retry-r-stable-identity).
Deliveries may repeat or arrive out of order. Deduplicate by `id`.
An invoice can appear in multiple events.

### Errors

Any HTTP 2xx response acknowledges delivery. On a timeout or other response,
Folio retries the same event for up to 24 hours. A webhook retry never
resends the customer email.

### Compatibility

Consumers should ignore unknown fields. Removing a field or changing its
meaning requires a new event type.
