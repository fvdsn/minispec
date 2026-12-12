# Second invoice reminder: scenarios

These cases amend [S1-partial-payment](../../invoice-reminders/scenarios.md)
and cover the [proposed requirements](prd.md). All dates fall after launch.

## S1-partial-payment: Follow up on the remaining balance

The events through 10 March stay the same. On 17 March at 09:00 the invoice
still has €400 outstanding. Folio sends a second reminder for €400 and
shows no call prompt. The CRM receives a second [event](../../contract.md)
with the same invoice number and a new event ID.

## Eligibility on 17 March

Each row varies one detail of **S1-partial-payment**.

| ID | Scenario | Expected |
| --- | --- | --- |
| S5-paid-between | The bookkeeper records the remaining €400 on 16 March. | No second email or new reminder event. |
| S6-balance-changed | The bookkeeper records another €150 on 16 March. | The second email shows €250. The first activity entry still shows €400. |
| S7-first-skipped | Emails were paused on 10 March and resumed on 11 March. | No email on 17 March, per **R5-first-send-required**. |
| S8-second-paused | The owner pauses emails on 16 March. | No second email. The first reminder stays in the activity history. |
