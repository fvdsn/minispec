# Tasks

## 1. Reminder schedule

- [ ] 1.1 Select invoices on local day 14 at 09:00 using the launch cutoff and the accepted day-7 delivery. Test both sides of the cutoff and exclude skipped or unconfirmed first reminders.
- [ ] 1.2 Recheck payment and pause state in the worker. Test that paying in full or pausing after selection prevents the second email and event, with no catch-up on resume.
- [ ] 1.3 Compose the follow-up using the invoice number and latest balance. Test that a €150 payment after the €400 reminder produces a €250 follow-up.

## 2. Delivery and invoice activity

- [ ] 2.1 Save the day-14 delivery under its own message ID. Simulate concurrent workers and a lost provider response, and verify one distinct email per scheduled day.
- [ ] 2.2 Record each accepted send with its own activity entry and event. Test repeated confirmations and verify the original €400 entry survives alongside the €250 entry.
- [ ] 2.3 Remove **Call customer** when the new schedule is enabled. Check the invoice screen with emails both paused and enabled, including access to the customer's contact details.

## 3. Integration and rollout

- [ ] 3.1 Run INV-042 through both sends and replay the second webhook. Verify the CRM shows two distinct events and the retry sends no additional email.
- [ ] 3.2 Preview eligible invoices with and without pre-launch sends. Confirm the cutoff with the studio and verify the selected invoices match that decision before enabling the schedule and screen change together.
