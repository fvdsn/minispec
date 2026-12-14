# Proposal

## Why

Studio Lark wants to give customers one more chance to pay by email before
deciding whether to call. Today Folio prompts a call on day 14 even when
an automatic follow-up would be enough.

## What Changes

- Send a second reminder on overdue day 14 only if the first was accepted
  for delivery and the invoice is still unpaid and unpaused.
- Use the balance at the time of each send. Preserve the first entry in
  invoice activity when the second appears.
- Remove the **Call customer** prompt so the studio isn't encouraged to
  contact the customer twice on the same day.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `invoice-reminders`: Extend the email schedule, require a sent first
  reminder and retire the call prompt.

## Impact

The scheduler, email copy and invoice detail screen change together.
Studios may receive two distinct `reminder.sent` events for one invoice.
The `webhooks` capability already supports this.
Payment recording and the provider integration stay unchanged.
