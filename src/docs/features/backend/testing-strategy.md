<keywords> 
testing, unit tests, integration tests, mocks, stubs, test coverage, tdd, clean architecture, spec
</keywords>

<context>
Standard guide for creating automated tests for the backend. Focuses on isolating the Domain and Application layers using unit tests and mocks, ensuring business rules are tested quickly and reliably.
</context>

<prerequisites>
- Testing framework knowledge (e.g., Jest/Vitest for TypeScript, `testing` package for Go).
- Mocking libraries knowledge.
</prerequisites>

<relevant_information>
- Target layers for Unit Tests: Domain (Entities, Value Objects) and Application (Use Cases, Command/Query Handlers).
- Naming convention: `*.spec.ts` (TypeScript) or `*_test.go` (Go) placed next to the file being tested.
</relevant_information>

<rules>
- STRICT RULE: Unit tests for Domain and Application layers MUST NOT connect to a real database, external API, or message broker.
- ALWAYS use Dependency Injection to pass Mocks/Stubs of Infrastructure interfaces (e.g., `IUserRepository`) into Use Cases.
- Test only the single public `execute` method in Command/Query handlers.
</rules>

<steps_to_execute>
1. Create the test file following the naming convention next to the implementation.
2. Setup the test suite/function.
3. Instantiate Mock objects for all required Repositories and Gateways.
4. Inject the Mocks into the Use Case or Domain Service.
5. Call the method being tested (e.g., `execute`).
6. Assert the expected output and verify if the correct Mock methods were called with expected parameters.
</steps_to_execute>

<response_format>
Status: ✅ Completed / ⚠️ Issues Found / ❌ Failed
Tested Class/Function: [Name]
Coverage Details: [Happy paths and Edge cases covered]
</response_format>
