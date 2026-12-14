# Data model: Second invoice reminder

Reuse the [original records](../001-invoice-reminders/data-model.md).
The launch setting holds an enabled flag and the earliest eligible local
date of first acceptance. Enabling requires a cutoff.

| Invoice | Scheduled day | Message ID | Accepted locally | Amount | Event ID |
| --- | --- | --- | --- | --- | --- |
| INV-042 | 7 | msg_41 | 10 Mar 09:00 | €400 | evt_81 |
| INV-042 | 14 | msg_42 | 17 Mar 09:00 | €250 | evt_82 |

The second row assumes a €150 payment on 16 March.

1. Select invoices due for day 14 at 09:00 with an accepted first delivery inside the launch window.
2. Before reserving the new delivery, recheck eligibility against the current invoice. Skip paid or paused invoices. Leave day 7 intact.
3. Concurrent attempts use the same invoice and day key. A retry of an existing delivery reuses its saved ID and payload.
4. On first acceptance, commit one activity entry and event together. Duplicate confirmations leave both rows unchanged.
