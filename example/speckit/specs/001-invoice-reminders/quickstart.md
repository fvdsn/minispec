# Quickstart: Invoice reminders

In the fictional Folio checkout, use an isolated PostgreSQL test database
and fake email and CRM endpoints. The tests control the studio clock.

```sh
python -m pip install -e '.[test]'
python -m pytest tests/test_invoice_reminders.py tests/test_webhooks.py
```

1. Issue INV-042 for €600 due 3 March 2026 in Europe/Brussels. Record €200 on 6 March. At 09:00 on 10 March expect one email for €400.
2. Drop the first provider response and retry. Confirm a single accepted message and one activity entry. Restart before dispatch, then acknowledge the [event](contracts/reminder-sent.md) on its second delivery. Expect one CRM contact.
3. On 17 March verify the [invoice view](contracts/invoice-detail.md). Record the remaining €400. The history stays and both actions disappear.
4. Reset the invoice and pause from 9 to 11 March. Expect no reminder on either 10 or 11 March. Repeat with final payment at 08:59 on 10 March and expect no follow-up at all.
