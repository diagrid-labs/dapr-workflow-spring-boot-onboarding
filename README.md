> **Archived.** This repo is no longer maintained.
> Use [dapr-workflow-spring-boot-4-onboarding](https://github.com/diagrid-labs/dapr-workflow-spring-boot-4-onboarding) instead.

# Dapr Workflow onboarding for Spring Boot

Onboarding example showing how to build a Dapr Workflow application with Spring Boot and the Dapr Java SDK Spring Boot starter. It targets Java developers learning Dapr Workflows and is intended to be used alongside Dapr University or a Dapr Workshop lesson.

## Prerequisites

- Java 21
- Maven (the project includes the Maven Wrapper, `./mvnw`)
- Dapr CLI installed and initialized (`dapr init`)
- Docker (for the Testcontainers-based PostgreSQL state store used in tests)

## Run locally

1. Build and run the tests:
   ```
   ./mvnw verify
   ```
2. Start the app with a Dapr sidecar:
   ```
   dapr run --app-id workflows --app-port 8080 -- ./mvnw spring-boot:run
   ```
3. Trigger a workflow via the app's REST endpoints and watch the logs to confirm activities execute and the workflow completes.

## Project structure

- `pom.xml` — Maven build using `spring-boot-starter-parent` 3.5.9 and `dapr-spring-boot-starter` 1.17.0-rc-1.
- `src/main/java/io/...` — workflow, activity, and controller sources.
- `src/main/resources/application.properties` — Spring configuration.
- `src/test/` — Testcontainers-based integration tests.

## Related

- [Dapr Java SDK — Spring Boot starter](https://docs.dapr.io/developing-applications/sdks/java/spring-boot/)
- [Dapr Workflow docs](https://docs.dapr.io/developing-applications/building-blocks/workflow/)

---

Join the [Dapr Discord](https://diagrid.ws/dapr-discord) for Q&A and chat with other community members!
