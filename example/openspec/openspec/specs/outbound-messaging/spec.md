# Outbound Messaging Specification

## Purpose

Invoice emails, reminders and webhooks need predictable delivery when a
connection fails after the recipient has already accepted a message.

## Requirements

### Requirement: Stable message identity
Folio SHALL use the same message ID and payload on every retry of a logical message and distinct IDs for different messages about the same invoice.

#### Scenario: Email acceptance response is lost
- **GIVEN** the provider accepted a reminder but the response timed out
- **WHEN** Folio retries that delivery
- **THEN** the provider recognises the original ID and accepts only one distinct message
- **AND** the invoice shows a single reminder entry

### Requirement: Durable event publication
Folio SHALL commit the activity entry and its outbound event atomically. Only committed events SHALL be dispatched, and a pending event SHALL survive a crash.

#### Scenario: Crash before webhook dispatch
- **GIVEN** a reminder is recorded as sent
- **WHEN** Folio restarts before contacting the studio's CRM
- **THEN** the event remains available for delivery
- **AND** the activity entry is not duplicated
