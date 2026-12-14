# Research: Invoice reminders

| Decision | Rationale | Alternative considered |
| --- | --- | --- |
| Subtract the due date from the studio's local date | The spring clock change shortens the week without moving the morning reminder | Waiting 168 hours can put the send in the wrong local hour |
| Reserve a delivery by invoice and overdue day | Concurrent workers can recover the same recipient, amount and provider key | Using the invoice number alone would conflate different emails |
| Write the event alongside the accepted activity | A restart can pick up unsent events without repeating the email | Posting directly to the CRM risks losing the event after a crash |
