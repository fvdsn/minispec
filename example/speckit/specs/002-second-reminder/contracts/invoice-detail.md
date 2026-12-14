# Invoice detail after activation

The [original screen](../../001-invoice-reminders/contracts/invoice-detail.md)
loses **Call customer** for every invoice, even if a second email is skipped.
Contact details remain accessible from the customer record.

After a €150 payment on 16 March and acceptance on 17 March, the owner sees
the two original amounts.

```text
INV-042                              €250 outstanding
Due 3 March

Reminders                              [Pause emails]
10 Mar 09:00   Sent to accounts@example.org      €400
17 Mar 09:00   Sent to accounts@example.org      €250
```

A paused invoice shows **Resume emails**. Settlement hides the toggle and
leaves both entries visible.
