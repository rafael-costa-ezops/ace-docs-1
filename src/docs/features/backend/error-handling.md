<keywords> 
error handling, exceptions, http status, domain exceptions, validation, clean architecture, boundaries
</keywords>

<context>
Standard procedure for Error Handling across different architectural layers. Ensures that domain logic does not leak infrastructure details (like HTTP status codes) and provides consistent error responses to clients.
</context>

<prerequisites>
- Understand the boundary between Domain/Application layers and the Infrastructure (HTTP/Controllers) layer.
</prerequisites>

<relevant_information>
- Domain Exceptions: Custom error classes representing business rule violations (e.g., `UserAlreadyExistsError`, `InsufficientBalanceError`).
- HTTP Exceptions: Errors mapped to HTTP status codes (e.g., 400 Bad Request, 404 Not Found, 409 Conflict).
</relevant_information>

<rules>
- STRICT RULE: The Domain and Application layers MUST NEVER throw HTTP-specific exceptions (like `HttpException(400)`). They must throw Domain Exceptions.
- The Infrastructure layer (Controllers, HTTP Middlewares, or Exception Filters) is exclusively responsible for catching Domain Exceptions and mapping them to the appropriate HTTP Status Code.
- Never expose sensitive internal data or raw database errors in API responses.
</rules>

<steps_to_execute>
1. Define custom Domain Exception classes in the `domain/exceptions` directory.
2. Throw these domain exceptions inside Domain Entities or Application Use Cases when a business rule fails.
3. In the Infrastructure layer (Controller or Global Error Handler), catch the error.
4. Use a mapping logic (e.g., `switch` statement or an Error Registry) to translate `UserAlreadyExistsError` into a `409 Conflict` HTTP response.
5. Format the final JSON error payload safely for the client.
</steps_to_execute>

<response_format>
Status: ✅ Completed / ⚠️ Issues Found / ❌ Failed
Domain Exceptions Created: [List of custom errors]
HTTP Mapping Handled: [Yes/No]
</response_format>
