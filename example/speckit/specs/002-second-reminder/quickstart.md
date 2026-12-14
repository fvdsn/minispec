# Quickstart: Second invoice reminder

These commands target the fictional Folio checkout. Use the isolated
database, clock and fake destinations from the [original setup](../001-invoice-reminders/quickstart.md).

```sh
python -m pip install -e '.[test]'
python -m pytest tests/test_invoice_reminders.py tests/test_webhooks.py
```

Run the [original cases](../001-invoice-reminders/quickstart.md) with the
new schedule disabled. Confirm that the day-14 prompt still appears.

## Day-14 acceptance cases

For each row, start afresh with INV-042 due 3 March 2026 in Brussels for
€600 and €200 recorded on 6 March. Enable follow-ups with a cutoff of
1 March. Accept the first email at 09:00 on 10 March unless skipped.
Advance to 09:00 on 17 March. **Call customer** must be absent in every row.

| Change to the fixture | Second email | Accepted contacts |
| --- | --- | --- |
| None | €400 | 2 |
| Pay €400 on 16 March | None | 1 |
| Pay €150 on 16 March | €250 | 2 |
| Pause on 9 March, resume on 11 March | None | 0 |
| Pause on 16 March | None | 1 |

For the €250 case, drop the provider response, retry and replay the
[second event](contracts/reminder-sent.md). Compare the CRM and the
[invoice screen](contracts/invoice-detail.md). Each should show €400 and
€250 once. Also try an unconfirmed first send and a final payment between
selection and delivery. Neither permits a second email.

## Launch preview

Reset to the unchanged case with the first email accepted on 10 March.
In the test database, preview the two choices for a 12 March launch.

```sh
python manage.py preview_reminders --on 2026-03-17 --first-since 2026-03-10
python manage.py preview_reminders --on 2026-03-17 --first-since 2026-03-12
```

Only the first preview should list INV-042. Neither may send an email.
Record the chosen cutoff before turning on the schedule and screen change together.
