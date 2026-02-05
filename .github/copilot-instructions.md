<!-- .github/copilot-instructions.md - Guidance for AI coding agents working on this repo -->
# Repo overview

- **Type:** Minimal Spring Boot application (Java 17, Spring Boot 4.0.2)
- **ArtifactId:** `itemapi` (see `pom.xml`)
- **Main class:** `com.example.itemapi.ItemapiApplication` (file: `src/main/java/com/example/itemapi/ItemapiApplication.java`)
- **Build tool:** Maven (wrapper files: `mvnw`, `mvnw.cmd`)

# Quick developer workflows (explicit commands)

- **Run app (Windows PowerShell):**
  - `.\\mvnw.cmd spring-boot:run` (run from repository root `java-backend\java-backend`)
- **Run tests:**
  - `.\\mvnw.cmd test`
- **Build artifact (skip tests):**
  - `.\\mvnw.cmd -DskipTests package`
- **Run packaged jar:**
  - `java -jar target\itemapi-0.0.1-SNAPSHOT.jar`

# Project-specific conventions and gotchas

- The project is intentionally minimal: there are currently no controllers, services, or repositories. Add new code under the package `com.example.itemapi` and mirror that path in `src/main/java` (e.g., `src/main/java/com/example/itemapi/controller`).
- Do not rely on the physical directory name `java-backend` to infer the Java package. Use the `package` declarations inside `.java` files (the files use `package com.example.itemapi`).
- When adding dependencies, update `pom.xml` and keep compatibility with Java 17 and Spring Boot 4.x.

# Integration points & external dependencies

- There are no external integrations configured (no DB, messaging, or external APIs) in `application.properties` — it's safe to add configuration but document it in this file and add default values in `application.properties`.
- Tests use Spring Boot's `spring-boot-starter-test` (JUnit 5). New integration tests should use `@SpringBootTest` when they need the full context.

# Code patterns and examples (explicit)

- Minimal main: `ItemapiApplication.java` boots the Spring context. Use this as the canonical app entry point.
- Example REST controller scaffold to follow (place under `com.example.itemapi.controller`):

```java
package com.example.itemapi.controller;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class PingController {
    @GetMapping("/ping")
    public String ping() { return "pong"; }
}
```

- Put unit tests under `src/test/java/com/example/itemapi` and use JUnit 5 style tests (current test class `ItemapiApplicationTests` is a template that uses `@SpringBootTest`).

# Safety rules for AI edits (practical limits)

- Prefer small, focused changes: add a controller or service in one PR rather than broad refactors.
- If you add dependencies, include a short justification comment in the PR and run `.\\mvnw.cmd test` locally before pushing.
- Avoid changing `groupId`/`artifactId` or Java version without explicit human approval.

# Files to reference when making changes

- `pom.xml` — dependency and build configuration
- `src/main/java/com/example/itemapi/ItemapiApplication.java` — app entry
- `src/main/resources/application.properties` — runtime configuration
- `src/test/java/com/example/itemapi/ItemapiApplicationTests.java` — test harness example

# After making changes

- Run `.\\mvnw.cmd test` and `.\\mvnw.cmd -DskipTests package` to verify build and tests.
- If adding runtime configuration, update `application.properties` and include default values.

---
If any section is unclear or you'd like the file to include examples for controllers, services, or CI workflow snippets, tell me which one to expand and I will iterate.
