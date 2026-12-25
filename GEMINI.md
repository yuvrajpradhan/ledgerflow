# LedgerFlow Engineering Standards

## Tech Stack
- Java 21, Spring Boot 3.x, Maven, PostgreSQL, Redis, Apache Kafka, JUnit 5, Mockito, Testcontainers.

## Non-Negotiable Financial Rules
1. Use `BigDecimal` (with explicit scale and `RoundingMode.HALF_EVEN`) for all monetary values. Never use `double` or `float`.
2. Double-entry accounting: every completed transaction must produce balanced debit and credit ledger postings summing to zero.
3. Never allow negative wallet balances unless explicitly permitted by account rules.
4. All money transfers must execute inside a single ACID database transaction with pessimistic or optimistic locking.
5. Enforce idempotency keys on all state-mutating financial endpoints so retries never double-charge.
6. Persist outbox events in the exact same database transaction as the ledger mutation (Transactional Outbox Pattern).
7. Never hardcode credentials, tokens, or secrets.

## Workflow Rules
- Implement ONLY the single GitHub Issue assigned in the prompt.
- Write unit/integration tests for every new class and ensure `mvn -B test` passes before finishing.
