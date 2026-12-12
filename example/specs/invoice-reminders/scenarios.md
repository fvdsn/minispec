# Invoice reminders: scenarios

These examples cover the [reminder requirements](prd.md). Studio Lark uses
Europe/Brussels time. Its €600 invoice INV-042 is due on 3 March.

## S1-partial-payment: Follow up on the remaining balance

1. On 6 March, the bookkeeper records a €200 payment.
2. On 10 March at 09:00, Folio emails the customer about the remaining €400
   (**R2-overdue-reminder**).
3. The provider accepts the email. The owner sees a single €400 reminder in
   the invoice activity (**R3-reminder-history**).
4. On 17 March the €400 is still outstanding. Folio shows **Call customer**
   and sends no further email (**R4-call-prompt**).

## Eligibility on 10 March

Each case starts with the same €400 balance and varies the conditions for
**R1-pause-reminders** and **R2-overdue-reminder**.

| ID | Scenario | Expected |
| --- | --- | --- |
| S2-paid-before-send | The bookkeeper records the final €400 at 08:59. | No email or call prompt. |
| S3-paused-invoice | The owner pauses on 9 March and resumes on 11 March. | No email on either 10 or 11 March. |
| S4-retried-send | The provider accepts the email but its response times out. The worker retries. | The provider accepts one distinct message. Activity shows one reminder. |
