# Data model: Invoice reminders

| Record | Fields and rules |
| --- | --- |
| Studio | Time zone and optional CRM endpoint |
| Invoice | Studio, number, recipient, total in minor units, currency, due date and pause flag |
| Payment | Invoice, recorded amount and recording time. A zero remaining balance marks the invoice paid |
| Delivery | Unique invoice and scheduled overdue day, recipient, amount, currency, message ID and optional acceptance time |
| Activity | One entry per accepted delivery, displaying its immutable snapshot |
| Outbound event | Unique event ID, delivery, JSON snapshot, creation time, attempt times and acknowledgement state |

A worker rechecks the invoice before reserving a delivery. A skipped send
creates no activity. A pending delivery retains its payload and identity
across retries. On the first transition to accepted, commit its activity
and event together. Subsequent confirmations change neither.

Dispatch only committed events. Acknowledgement ends retries. An event
still unacknowledged after 24 hours expires.
