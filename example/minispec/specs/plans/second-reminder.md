# Second invoice reminder: plan

Deliver the [second reminder](../changes/second-reminder/spec.md) using the
proposed [delivery design](../changes/second-reminder/spec.md#design) and existing
[webhook contract](../contract.md).

## Overview

Prepare the second email and the invoice screen independently. Enable both
changes together so studios never see a prompt to call while Folio is
sending the follow-up.

## Dependencies

The decision about invoices already overdue at launch affects which invoices
the scheduler selects. The email copy and screen changes can proceed without it.

## Tasks

- Add the day-14 eligibility check. Verify the four
  [eligibility cases](../changes/second-reminder/spec.md#eligibility-on-17-march) against the scheduler.
- Show both sends in the activity history and remove the call prompt.
  Check that recording a payment leaves earlier entries intact.
- Replay the second webhook against a sample CRM. Confirm the customer
  history contains two reminders after the retry.

## Gates

Before enabling second emails, resolve the [launch question](../changes/second-reminder/spec.md#open-questions)
and verify the selected invoices against that decision.
