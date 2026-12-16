# Java Record Usage Rule

In this project, always prefer Java `record` classes over traditional mutable classes with Lombok `@Getter`/`@Setter` for data-carrying structures wherever possible.

## 1. When to Use Records (Mandatory)
Always use `record` for:
- **Request DTOs**: Create, update, filter, or query parameters that do not require mutable two-way binding.
  - Bean Validation annotations (`@NotBlank`, `@NotNull`, `@Size`, etc.) are placed directly on record components:
    ```java
    public record CreateUserRequest(
            @NotBlank String fullName,
            @NotBlank @Email String email,
            @NotBlank @Size(min = 6, max = 100) String password,
            @NotNull Role role,
            String phoneNumber
    ) {}
    ```
- **Response DTOs**: All API response payloads and representations returned to clients:
  ```java
  public record UserResponse(
          UUID id,
          String fullName,
          String email,
          Role role,
          String phoneNumber,
          String createdBy,
          String updatedBy,
          Instant createdAt,
          Instant updatedAt,
          Long version
  ) {}
  ```
- **Internal Transfer Objects & Projections**: Lightweight read-only projections, event payloads, and repository tuple records.
- **Nested Detail Records**: Such as validation errors or status objects (e.g. `FieldErrorDetail(String field, String message)`).

## 2. When NOT to Use Records (Exceptions)
Do NOT use records for:
- **JPA Entities**: Entities require mutability, proxies, no-arg constructors, and persistent identity (`@Entity`, `BaseEntity`).
- **Stateful beans or Spring components**: Service, Repository, Controller, Configuration, Component classes.
- **Structures requiring mutation**: Where in-place mutation is strictly required (prefer returning new record instances with `withX()` pattern when functional copying is appropriate).

## 3. MapStruct & Serialization Compatibility
- MapStruct natively supports mapping to and from Java records with constructor mapping.
- Jackson automatically serializes and deserializes Java records seamlessly.
