<keywords> 
repository pattern, data access, database mapper, prisma, gorm, infrastructure, clean architecture, dependency inversion
</keywords>

<context>
Guide to implement the Data Access layer using the Repository Pattern and Mappers. This ensures the Domain layer is completely isolated from Infrastructure details (like ORM annotations, Prisma, GORM, or SQL queries).
</context>

<prerequisites>
- Understand the Clean Architecture layers defined in `architecture-patterns.md`.
- Identify the target ORM or Database technology being used in the Infrastructure layer.
</prerequisites>

<relevant_information>
- Domain Layer: Contains the Repository Interface (`I[Entity]Repository`).
- Infrastructure Layer: Contains the Concrete Repository (`[Database][Entity]Repository`) and the Mapper (`[Entity][Database]Mapper`).
</relevant_information>

<rules>
- STRICT RULE: The Domain layer must NEVER import ORM types, decorators, or database-specific libraries.
- ALWAYS use a Mapper class/function in the Infrastructure layer to convert a Database Entity/Model into a Rich Domain Entity, and vice-versa.
- Repositories should only deal with Domain Entities as input and output.
</rules>

<steps_to_execute>
1. In the `domain` directory, define the interface `I[Entity]Repository` with methods like `findById`, `save`, `delete`.
2. In the `infrastructure` directory, create the Mapper (e.g., `UserPrismaMapper`) with methods `toDomain(dbEntity)` and `toPersistence(domainEntity)`.
3. In the `infrastructure` directory, create the concrete implementation (e.g., `PrismaUserRepository`) that implements `I[Entity]Repository`.
4. Inject the ORM client into the concrete repository.
5. Implement the interface methods using the ORM client and the Mapper to translate data before returning it to the Application layer.
</steps_to_execute>

<response_format>
Status: ✅ Completed / ⚠️ Issues Found / ❌ Failed
Generated Interfaces: [List of created interfaces]
Generated Implementations: [List of created classes/mappers]
</response_format>
