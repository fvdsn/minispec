# Contract: reminder.sent

Folio posts JSON to the studio's registered HTTPS endpoint after the email
provider accepts a reminder. This is the first contact for INV-042.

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

All six fields are required. The timestamp is the UTC acceptance time.
The integer amount is the balance shown in the email in the currency's
smallest unit. Later payments leave this snapshot unchanged.

Each send gets a distinct event ID. A consumer must deduplicate by `id`,
allow events to arrive out of order and ignore unknown fields. An invoice
can appear in more than one event.

Any HTTP 2xx response acknowledges receipt. On timeout or any other response,
Folio retries the same ID and body for up to 24 hours. Retrying an event
never resends the email. Removing a field or changing its meaning requires
a new event type.
