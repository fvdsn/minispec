# Invoice reminders: UI

The studio manages [automatic reminders](main.md#requirements) from the invoice itself.

## Navigation

Open **Invoices**, select an invoice number and scroll to **Reminders**.

## Invoice detail

This is the owner's view on 17 March in [`S-partial-payment`](main.md#follow-up-on-a-partial-payment-s-partial-payment).

```text
INV-042                              €400 outstanding
Due 3 March                           [Call customer]

Reminders                              [Pause emails]
10 Mar 09:00   Sent to accounts@example.org      €400
```

- **Pause emails** changes to **Resume emails** while paused
  ([`R-pause-reminders`](main.md#pause-emails-for-one-invoice-r-pause-reminders)).
- **Call customer** opens the customer's contact details
  ([`R-call-prompt`](main.md#prompt-the-owner-to-call-on-day-14-r-call-prompt)).
- Paid invoices keep the activity history and hide both actions.
