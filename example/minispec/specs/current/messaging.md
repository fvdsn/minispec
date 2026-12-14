# Outbound messaging

These rules apply to outgoing invoice emails, [reminders](invoice-reminders/design.md)
and [webhooks](webhooks.md). A timeout can leave the sender unsure whether
the recipient accepted a message.

## Requirements

### Preserve message identity on retry `R-stable-identity`

Retries must carry the original message ID and payload so receivers can
recognise duplicates. Distinct messages about one invoice need different IDs.

### Keep events available after a crash `R-record-before-publish`

Only publish events for recorded activity. If Folio crashes after recording
an activity but before contacting the CRM, the event must remain available
for delivery after restart.

## Design

Assign the message ID and save the payload before the first send. If the
response is lost, the worker can retry the exact message.

### Save activity and events together `D-atomic-event-write`

Write the activity entry and its event in one database transaction.
Dispatch webhooks from committed events so a crash cannot leave a recorded
activity without its event.
