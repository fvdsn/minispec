# Webhooks Specification

## Purpose

A studio's CRM can use webhook events to track customer contact without
access to Folio's internal delivery records.

## Requirements

### Requirement: Sent reminder event
Folio SHALL POST a JSON `reminder.sent` event to the studio's registered HTTPS endpoint for each provider-accepted reminder. The event SHALL include a unique event ID, the invoice ID, the UTC acceptance time, and the balance shown in the email in minor currency units with its currency code. Subsequent payments SHALL leave the event unchanged.

#### Scenario: Studio Lark receives the day 7 event
- **WHEN** the provider accepts the INV-042 reminder for €400 at 09:00 in Brussels on 10 March 2026
- **THEN** the CRM receives an event with the following fields

```json
{
  "id": "evt_81",
  "type": "reminder.sent",
  "invoice_id": "INV-042",
  "sent_at": "2026-03-10T08:00:00Z",
  "amount_minor": 40000,
  "currency": "EUR"
}
```

### Requirement: Webhook delivery and retries
Folio SHALL accept any HTTP 2xx acknowledgement and retry timeouts or other responses for up to 24 hours using the [same ID and payload](../outbound-messaging/spec.md). Webhook retries SHALL never resend the email. Consumers MUST tolerate out-of-order delivery and deduplicate by event ID.

#### Scenario: CRM loses its acknowledgement
- **GIVEN** the CRM recorded evt_81 but Folio did not receive its response
- **WHEN** the CRM receives evt_81 again and responds with HTTP 204
- **THEN** the CRM retains one entry and Folio stops retrying that event
- **AND** the customer receives no extra email

### Requirement: Event compatibility
Consumers SHALL ignore unknown fields. Folio SHALL use a new event type if a field is removed or its meaning changes.

#### Scenario: An optional field is added
- **WHEN** a consumer receives a reminder.sent event with an unfamiliar field
- **THEN** it processes the known fields as before
