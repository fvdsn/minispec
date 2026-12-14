# Folio Constitution

## Core Principles

### I. Respect the studio's records

Use the studio's local calendar and recorded payments for every customer
contact. A bank transfer is invisible to Folio until the bookkeeper records
it. A customer in another time zone still follows the studio's schedule.

### II. One message, one identity

Every outgoing message MUST have a stable identity before the first attempt.
Reuse its identity and contents on retries. Distinct messages about one
invoice MUST have distinct identities. Otherwise a lost response can cause
duplicate contact or suppress a legitimate follow-up.

### III. Preserve evidence of contact

Only provider acceptance counts as a sent email. Record the activity and
outgoing event in one transaction. Dispatch committed events and retain
pending ones across restarts. Corrections to the balance MUST leave the
amount shown in a previous message intact.

## Compatibility

Consumers can ignore additional fields. Removing a field or changing its
meaning requires a new event type so existing studios can keep their CRM
integrations working.

## Design Review

For each feature, check these principles before planning and after design.
Demonstrate the outcome for the studio, customer and connected CRM wherever
the feature affects them.

## Governance

Changes to these principles require an explanation of the impact on existing
studios. Use a major version for incompatible rules, a minor version for new
principles and a patch for clarifications.

**Version**: 1.0.0 | **Ratified**: 2026-01-05 | **Last Amended**: 2026-01-05
