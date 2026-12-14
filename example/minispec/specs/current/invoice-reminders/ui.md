# Invoice reminders: UI

The studio manages [automatic reminders](main.md) from the invoice itself.

## Navigation

Open **Invoices**, select an invoice number and scroll to **Reminders**.

## Invoice detail

This is the owner's view on 17 March in [`S-partial-payment`](main.md).

```text
INV-042                              €400 outstanding
Due 3 March                           [Call customer]

Reminders                              [Pause emails]
10 Mar 09:00   Sent to accounts@example.org      €400
```

- **Pause emails** changes to **Resume emails** while paused
  ([`R-pause-reminders`](main.md)).
- **Call customer** opens the customer's contact details
  ([`R-call-prompt`](main.md)).
- Paid invoices keep the activity history and hide both actions.
