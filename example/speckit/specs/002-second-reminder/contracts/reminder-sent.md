# Contract: Second reminder event

The [existing contract](../../001-invoice-reminders/contracts/reminder-sent.md)
applies unchanged. In the partial-payment case the first event remains
`evt_81` for €400. The new acceptance produces this second event.

```json
{
  "id": "evt_82",
  "type": "reminder.sent",
  "invoice_id": "INV-042",
  "sent_at": "2026-03-17T08:00:00Z",
  "amount_minor": 25000,
  "currency": "EUR"
}
```

Delivering `evt_82`, then `evt_81`, then `evt_82` again must leave two
contacts in the CRM. Deduplicating on invoice number would lose one.
