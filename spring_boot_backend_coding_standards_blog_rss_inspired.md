# Spring Boot Backend Coding Standards & Rules

This document extracts **reusable Spring Boot rules and best practices** derived from the Blog and RSS modules. You can directly apply these rules to **any future project**, regardless of domain.

---

## 1. Mandatory Layered Architecture

### 1.1 Controller Layer (HTTP Layer)
**Purpose:** Handle HTTP communication only.

**Rules:**
- Must contain **NO business logic**
- Must NOT:
  - Call repositories directly
  - Contain loops, conditionals, or calculations
  - Parse RSS or external data
  - Perform validations manually
- Allowed responsibilities:
  - Handle `@RequestBody`, `@PathVariable`, `@RequestParam`
  - Call service methods
  - Return `ResponseEntity<?>`

**Golden Rule:**
> A controller should be readable in under **30 seconds**.

---

### 1.2 Service Layer (Business Layer)
**Purpose:** Contain ALL business logic.

**Rules:**
- Must:
  - Handle validations and decision-making
  - Convert Request DTOs → Entities
  - Convert Entities → Response DTOs
  - Handle pagination, filtering, and sorting
  - Coordinate multiple repositories if needed
  - Fetch, parse, and transform external data (e.g., RSS)

- Must NOT:
  - Use HTTP-specific annotations (`@RequestBody`, `@PathVariable`)
  - Return `ResponseEntity`

**Best Practice:**
- One service = one domain responsibility
- Keep methods small and descriptive

---

### 1.3 Repository Layer (Data Access Layer)
**Purpose:** Database interaction only.

**Rules:**
- Extend Spring Data JPA repositories
- Allowed:
  - Query methods
  - JPQL / native queries

- Must NOT:
  - Contain business logic
  - Use DTOs
  - Perform validations

---

### 1.4 Entity Layer (Persistence Model)
**Purpose:** Represent database tables.

**Rules:**
- Use proper JPA annotations
- Define relationships clearly (`@OneToMany`, `@ManyToOne`)
- Must NOT:
  - Be exposed directly via API responses
  - Contain business logic

---

## 2. DTO Rules (STRICT)

### 2.1 Request DTOs
**Purpose:** Validate and receive API input.

**Rules:**
- Separate DTOs for each use case
- Use Bean Validation annotations:
  - `@NotBlank`
  - `@NotNull`
  - `@Size`
- No JPA annotations

---

### 2.2 Response DTOs
**Purpose:** Shape API output.

**Rules:**
- Return ONLY response DTOs from APIs
- Never return entities
- Include only necessary fields

---

## 3. External Data / RSS / API Integration Rules

**Rules:**
- External data fetching MUST be in service layer or a dedicated helper service
- Controllers must never parse or fetch external data
- External logic must be:
  - Reusable
  - Testable
  - Isolated from HTTP layer

**Recommended:**
- Create dedicated services like `RssService`, `ExternalApiService`

---

## 4. Exception Handling Standards

### 4.1 Custom Exceptions

**Rules:**
- Create domain-specific exceptions
  - `ResourceNotFoundException`
  - `ExternalServiceException`
- Never throw generic `RuntimeException`

---

### 4.2 Global Exception Handling

**Rules:**
- Use `@RestControllerAdvice`
- Controllers must NOT use try-catch
- Map exceptions to proper HTTP responses

---

## 5. Dead Code & Code Smell Rules

**Identify and Remove:**
- Unused imports, methods, and classes
- Duplicate logic across services
- Old code kept "just in case"
- Over-engineered abstractions

**Rule:**
> If code is not used, not tested, and not planned → REMOVE IT.

---

## 6. Clean Code & SOLID Principles

### Naming
- Classes: `BlogService`, `RssFeedService`
- Methods: `createBlog()`, `fetchLatestFeeds()`
- Variables: clear and intention-revealing

### Method Rules
- One method = one responsibility
- Avoid long methods (>30 lines)

### Duplication
- Extract shared logic into helper/services
- Avoid copy-paste between modules

---

## 7. Validation Rules

**Rules:**
- Input validation → Request DTOs
- Business validation → Service layer
- No validation in controllers

---

## 8. Project Structure (STANDARD)

```
controller
service
repository
entity
dto
 ├── request
 └── response
exception
```

---

## 9. API Design Best Practices

- Use RESTful naming conventions
- Proper HTTP status codes
- Consistent response structure
- Pagination for list endpoints

---

## 10. Final Golden Rules

1. Controllers are **thin**
2. Services contain **all logic**
3. Entities never leave backend
4. DTOs are mandatory
5. One responsibility per class
6. Global exception handling only
7. Remove unused code aggressively

---

This document can be reused as a **baseline standard** for all future Spring Boot backend projects.

