# Design

## Context

The scheduler selects overdue invoices. Before sending, a worker checks the
latest payment and pause state. A delivery record keyed by invoice and overdue
day stores the recipient, amount and provider idempotency key.

The [proposed schedule](specs/invoice-reminders/spec.md) introduces a second
delivery for the same invoice. The guarantees in `outbound-messaging` apply
to both deliveries.

## Goals / Non-Goals

**Goals**

- Distinguish a second send from a retry of the first.
- Keep each reminder's amount and webhook consistent despite later payments.

**Non-goals**

- Custom schedules, reminders beyond day 14 and changes to CRM payloads.

## Decisions

1. **Use the day-7 delivery record to establish eligibility.** The worker
   checks for provider acceptance before creating the day-14 delivery.
   Checking whether a job was queued would include emails that never went out.
2. **Reuse the existing delivery key.** Day 14 gets a new message ID and
   a fresh balance. Concurrent workers and retries reuse that day's saved
   message. An invoice-only key would suppress the second email as a duplicate.
3. **Record each acceptance once.** The first transition to sent writes
   the activity entry and webhook event in one transaction. Updating the
   first entry in place would erase the original amount.
4. **Use one rollout date for the first eligible day-7 send.** The launch
   team can preview the affected invoices and choose the date before
   enabling the change. This keeps the one-time launch decision out of
   the recurring schedule and avoids sending catch-up emails.

## Risks / Trade-offs

- **A payment arrives after selection.** Recheck the balance and pause
  state immediately before the first attempt for each scheduled day.
- **The screen and scheduler switch at different times.** Enable the new
  schedule and remove the call prompt together.

## Migration Plan

Preview the invoices that would qualify with and without pre-launch sends.
Confirm the cutoff and check the selected invoices before activation.
If delivery must stop, disable new day-14 sends and preserve completed
deliveries. Avoid showing a call prompt for invoices already contacted that day.

## Open Questions

- Should the launch cutoff include invoices whose first reminder was sent
  before launch? Both previews use the same eligibility check. The choice
  determines which invoices enter the initial rollout.
