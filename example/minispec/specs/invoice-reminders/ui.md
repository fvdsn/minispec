# Invoice reminders: UI

The studio manages [automatic reminders](spec.md#requirements) from the invoice itself.

## Navigation

Open **Invoices**, select an invoice number and scroll to **Reminders**.

## U1-invoice-detail: Invoice detail

This is the owner's view on 17 March in [S1-partial-payment](spec.md#scenarios).

```text
INV-042                              €400 outstanding
Due 3 March                           [Call customer]

Reminders                              [Pause emails]
10 Mar 09:00   Sent to accounts@example.org      €400
```

- **Pause emails** changes to **Resume emails** while paused
  (**R1-pause-reminders**).
- **Call customer** opens the customer's contact details (**R4-call-prompt**).
- Paid invoices keep the activity history and hide both actions.
