<keywords> 
domain driven design, ddd, aggregate root, value object, rich domain, anemic domain, encapsulation, business rules
</keywords>

<context>
Guide for designing Rich Domain Models. This ensures that business rules and validations are encapsulated inside the entities, preventing anemic domains (entities with only data and no behavior).
</context>

<prerequisites>
- Identify if the domain is complex (requires full DDD with rich models) or marginal (can be anemic/CRUD).
</prerequisites>

<relevant_information>
- Aggregate Root: The main entity that guarantees the consistency of its children.
- Value Object: An immutable object without a unique identity (e.g., Address, Money, Email).
</relevant_information>

<rules>
- STRICT RULE: Rich Domain entities must NOT have public setters (e.g., `user.status = "ACTIVE"` is forbidden).
- State mutations must occur through business-intention methods (e.g., `user.activate()`).
- Entities must always be in a valid state. Validate invariants inside the constructor or factory method.
- Use Value Objects for properties that have their own validation rules (e.g., `EmailAddress` instead of a primitive `string`).
</rules>

<steps_to_execute>
1. Identify the Aggregate Root for the feature.
2. Create the class in the `domain` directory.
3. Make properties `private` or `readonly` (in TS) or unexported (in Go, using lowercase).
4. Create a static Factory method (e.g., `create(...)`) or a constructor to instantiate valid objects.
5. Add behavior-rich methods to handle state changes and throw Domain Exceptions if rules are violated.
</steps_to_execute>

<response_format>
Status: ✅ Completed / ⚠️ Issues Found / ❌ Failed
Aggregate Roots: [List of created roots]
Value Objects: [List of created value objects]
Business Rules Encapsulated: [Brief description]
</response_format>
