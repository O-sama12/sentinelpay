# SentinelPay

**A hybrid payment-processing and real-time fraud-detection system built with Java, C, and C++.**

SentinelPay aims to combine the backend capabilities of Spring Boot with the performance of native C and C++ modules to build a payment-processing system with real-time fraud detection.

## Tech Stack

- **Java 21** — Core backend and transaction orchestration
- **Spring Boot 4.2.0** — REST API development
- **C (C17)** — Cryptographic and tokenization module
- **C++ (C++20)** — Fraud detection and risk-scoring engine
- **CMake** — Native build system
- **PostgreSQL** — Transaction and ledger persistence (planned)
- **Docker** — Containerization (planned)

## Development Progress

### Day 1 — Spring Boot Foundation

- Generated the Spring Boot project using Spring Initializr.
- Configured the project to use Java 21 and Maven.
- Added the initial application configuration using `application.yml`.
- Created the `HealthController` REST endpoint.
- Verified the application using `curl`.

**Implemented endpoint:**

```http
GET /api/v1/health
```

**Expected response:**

```json
{
  "application": "SentinelPay",
  "status": "UP"
}
```

### Day 2 — Native Development Foundation

- Verified the GCC, G++, CMake, and Make toolchains.
- Created separate directories for the C crypto module and C++ fraud engine.
- Added initial C and C++ programs.
- Configured the root and module-level `CMakeLists.txt` files.
- Successfully compiled and executed both native programs.

**Current native modules:**

- `crypto_demo` — C module initialization.
- `fraud_demo` — C++ module initialization.

## Upcoming Development Roadmap

### Day 3 — Native Core Implementation

- Implement the initial C tokenization interface using dummy payment data.
- Implement a basic C++ transaction risk-scoring function.
- Understand how the two native modules expose functionality.

### Day 4 — Native Testing and Shared Libraries

- Introduce unit testing for the C and C++ modules.
- Configure CMake to build shared libraries.
- Prepare the native modules for JVM integration.

### Day 5 — Payment API Development

- Design the payment request and response models.
- Implement initial payment-processing endpoints.
- Add request validation and error handling.

### Day 6 — Database Integration

- Configure PostgreSQL.
- Design the initial transaction data model.
- Implement basic transaction persistence.

### Day 7 — Java and Native Integration

- Explore Java Native Interface (JNI) or Java's Foreign Function & Memory API.
- Connect the Spring Boot application with the native C and C++ libraries.
- Pass transaction data to the native modules.

### Day 8 — Security and Transaction Management

- Introduce authentication and authorization.
- Implement transaction integrity checks.
- Develop the initial ledger workflow.

### Day 9 — Containerization and Performance Testing

- Containerize the application using Docker.
- Configure the multi-language runtime.
- Perform API and load testing.
- Measure transaction-processing and fraud-scoring performance.

## Project Status

<code>🚧 Under active development</code>

SentinelPay is an educational engineering project. It is not intended to process real payment-card data or handle production transactions.
