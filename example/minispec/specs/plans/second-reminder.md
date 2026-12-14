# Delivering the second invoice reminder

This plan covers the [second reminder](../future/invoice-reminders.md)
and its effect on the [invoice screen](../current/invoice-reminders/ui.md)
and [webhook subscribers](../current/webhooks.md).

## Overview

Prepare the second email and the invoice screen independently. Enable both
changes together so studios never see a prompt to call while Folio is
sending the follow-up.

## Dependencies

The launch decision affects which invoices the scheduler selects. The
email copy and screen changes can proceed before the decision. Verify
the two sends together once both paths are ready.

## Tasks

### Schedule the follow-up `T-schedule-follow-up`

Implement [`R-overdue-reminder`](../future/invoice-reminders.md#changed)
using the [day-7 delivery record](../future/invoice-reminders.md#design).
Check the four [eligibility cases](../future/invoice-reminders.md#eligibility-on-17-march)
against the scheduler.

### Update the invoice screen `T-update-invoice-screen`

Remove [`R-call-prompt`](../future/invoice-reminders.md#removed) and show
both sends. In `S-balance-changed`, the first entry must still show €400
when the second shows €250.

### Verify both contact histories `T-verify-history`

Run [`S-partial-payment`](../future/invoice-reminders.md#scenarios) through
both sends. Replay the second webhook against a sample CRM. Confirm that
invoice activity and the CRM each show exactly two reminders after the retry.

## Gates

### Confirm the launch population `G-launch-eligibility`

Before enabling second emails, resolve the [launch question](../future/invoice-reminders.md#open-questions)
and verify the selected invoices against that decision.
