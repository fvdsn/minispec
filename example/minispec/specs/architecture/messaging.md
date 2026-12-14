# Messaging: architecture

These rules apply to outgoing invoice emails, [reminders](../invoice-reminders/design.md)
and [webhooks](../contract.md). A timeout can leave the sender unsure whether
the recipient accepted a message.

## A1-stable-identity: Reuse the message ID on retry

Assign an ID to the logical message before the first attempt. Keep the ID
and payload together across retries so the receiver can recognise a duplicate.
Two distinct messages about the same invoice need different IDs.

## A2-record-before-publish: Save events with the change they describe

Write the event and the corresponding activity entry in one database
transaction. Dispatch webhooks from committed events. A crash between
recording an activity and contacting the CRM must leave the event available
for delivery.
