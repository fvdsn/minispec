# Research: Second invoice reminder

## Evidence of the first send

**Decision** — Require a recorded provider acceptance for day 7 when day 14
falls due. A queued job may still fail. Inferring a send from invoice age
would also include invoices paused on day 7.

## Delivery identity

**Decision** — Reuse the [existing delivery key](../001-invoice-reminders/data-model.md)
with overdue day 14. It already distinguishes two messages and groups
retries of each. Updating the day-7 record would overwrite the amount the
customer first saw. A separate follow-up table would duplicate retry handling.

## Launch window

**Decision** — Use an inclusive earliest first-send date in studio local time.
Preview eligible invoices for both possible launch populations. The team
chooses the date before enabling the feature.

For a 12 March launch, a cutoff of 12 March excludes INV-042's 10 March
send. A cutoff of 10 March includes it. Neither option sends missed emails
for past day-14 dates. A hard-coded launch date would decide this policy
before the studio has seen its effect.
