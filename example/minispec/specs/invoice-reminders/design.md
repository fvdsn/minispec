# Invoice reminders: design

A scheduler finds eligible invoices. A worker sends the emails and records
the result for the [invoice screen](ui.md) and [webhook subscribers](../contract.md).
The [reminder requirements](spec.md#requirements) define eligibility.

## Approach

Before the first send, the worker checks the latest payment and pause state.
It saves the recipient, amount and message ID in a delivery record unique to
the invoice and scheduled overdue day. Concurrent workers use the same record.

The email provider treats that ID as an idempotency key. If the response is
lost, the worker retries the saved message with the same key
([A1-stable-identity](../architecture/messaging.md)). This covers
[S4-retried-send](spec.md#scenario-s4-retried-send).

On provider acceptance, the first transition to sent writes one activity
entry and one `reminder.sent` event together
([A2-record-before-publish](../architecture/messaging.md)). Repeated
confirmations leave both unchanged.

## Alternatives considered

Using the invoice number as the message ID would make different kinds of
email about the same invoice look like retries to the provider.
