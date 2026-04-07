<keywords> 
events, event-driven, domain events, integration events, outbox pattern, sqs, messaging, cqrs, asynchronous
</keywords>

<context>
Guide to implement asynchronous communication and event-driven architecture using Domain Events (internal to the bounded context) and Integration Events (external communication) using the Outbox Pattern.
</context>

<prerequisites>
- Understand the difference between Domain Events and Integration Events.
- Understand the Outbox Pattern to guarantee at-least-once delivery without distributed transactions.
</prerequisites>

<relevant_information>
- Domain Events are handled synchronously or asynchronously within the SAME process/module to maintain eventual consistency between aggregates.
- Integration Events are published to a message broker (e.g., SQS, RabbitMQ, EventBridge) to notify OTHER modules or microservices.
</relevant_information>

<rules>
- STRICT RULE: Never publish an integration event directly to the broker inside a domain service or use case without using the Outbox Pattern.
- ALWAYS save the Outbox Event in the SAME database transaction as the Domain Entity state change.
- Event handlers must be idempotent (safe to process the same event multiple times).
</rules>

<steps_to_execute>
1. In the `domain/events` directory, define the Event payload (e.g., `UserCreatedEvent`).
2. In the Application layer (Use Case), wrap the database save operation and the outbox event save operation in a single `UnitOfWork` (transaction).
3. Create a publisher worker/cron (Infrastructure) that reads unpublished events from the Outbox table and sends them to the message broker (e.g., SQS).
4. Mark the Outbox event as published only after a successful ACK from the broker.
5. Create an Event Handler in `application/event_handlers` to consume incoming events.
</steps_to_execute>

<response_format>
Status: ✅ Completed / ⚠️ Issues Found / ❌ Failed
Events Created: [List of events]
Handlers Created: [List of handlers]
Outbox Implementation: [Description of transaction handling]
</response_format>
