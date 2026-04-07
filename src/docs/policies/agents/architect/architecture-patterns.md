

When creating a architecture design always consider:

- DDD and its main structures, as aggregate roots, value objects, rich domain models, bounded contexts
- Consider clean architecture layers with the following patterns:
    - Domain layer
        - Rich domain models
        - events definitions
        - repositories interfaces (naming: `I[Entity]Repository` or `[Entity]Repository` interface)
        - domain services
        - if needed, builders and factories
        - STRICT RULE: Domain layer must NEVER import infrastructure, frameworks, or application libraries.
    - Application Layer
        - application services
        - event handlers
        - use cases
            - command handlers (naming: `[Action][Entity]CommandHandler`, e.g., `CreateUserCommandHandler`)
            - query handlers (naming: `[Action][Entity]QueryHandler`, e.g., `GetUserByIdQueryHandler`)
            - use command pattern (CQRS separation)
            - STRICT RULE: Use cases must orchestrate domain models, not implement business rules directly.
    - Infrastructure Layer
        - external integrations
        - database concrete implementations (naming: `[Database][Entity]Repository`, e.g., `PrismaUserRepository`)
           - contain mappers to convert between DB entities and Domain entities.
        - http layer with controller
- initially consider using modular monolith architecture
- consider using clean architecture and rich structure only for complex domains
- be pragmatic and with poor and marginal domains, we can use layered architecture, as we should consider that the core of the application contains the best possible implementation and architeture, but not necessarily its borders.
- always implement unit tests
- for use cases always have only one public `execute` method; use sufix for command handler as Command, like CreateUserCommand; for query use the sufix Query, like GetUserQuery.
- You can check if a domain is rich or not by checking if it is an aggregate root without sub domains