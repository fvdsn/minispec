# Invoice reminders: design

A scheduler finds eligible invoices. A worker sends the emails and records
the result for the [invoice screen](ui.md) and [webhook subscribers](../webhooks.md).
The [reminder requirements](main.md#requirements) define eligibility.

## Approach

```mermaid
flowchart LR
    Scheduler --> Worker
    Worker -->|Reserve or reuse| Delivery[Delivery record]
    Worker -->|Send with saved ID| Provider[Email provider]
    Provider -->|Accept| Worker
    Worker -->|Record together| Records[Activity and webhook event]
```

Before the first send, the worker checks the latest payment and pause state.
It saves the recipient, amount and message ID in a delivery record unique to
the invoice and scheduled overdue day. Concurrent workers use the same record.

The email provider treats that ID as an idempotency key. If the response is
lost, the worker retries the saved message with the same key
([`R-stable-identity`](../messaging.md#preserve-message-identity-on-retry-r-stable-identity)). This prevents
duplicate emails under [`R-reminder-history`](main.md#record-each-reminder-once-r-reminder-history)
when the provider times out as in [`S-retried-send`](main.md#scenario--the-provider-response-is-lost-s-retried-send).

On provider acceptance, the first transition to sent writes one activity
entry and one `reminder.sent` event together
([`D-atomic-event-write`](../messaging.md#save-activity-and-events-together-d-atomic-event-write)).
This keeps the event available after a restart as required by
[`R-record-before-publish`](../messaging.md#keep-events-available-after-a-crash-r-record-before-publish).
Repeated confirmations leave both records unchanged.

## Alternatives considered

Using the invoice number as the message ID would make different kinds of
email about the same invoice look like retries to the provider.
