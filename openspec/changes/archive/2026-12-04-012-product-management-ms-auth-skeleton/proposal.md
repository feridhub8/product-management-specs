# Proposal

## Why

ms-auth has an empty repository. Before any web, database or security code can be added, it needs a buildable Spring Boot project with the same build setup as ms-catalog. Following the project's step-by-step flow, this change adds only that skeleton.

## What Changes

- Add a Gradle build (Groovy DSL) with the committed Gradle wrapper (`gradlew`, `gradlew.bat`, `gradle/wrapper/`, Gradle 9.9.2), taken from ms-catalog.
- `settings.gradle` names the project `ms-auth`; `build.gradle` uses Spring Boot 4.2.0 and a Java 21 toolchain, with only `spring-boot-starter` and `spring-boot-starter-test` (plus the JUnit platform launcher) as dependencies.
- Add `.gitattributes` with the line-ending rules for the wrapper scripts.
- Add the main class `com.productmanagement.ms.auth.MsAuthApplication`.
- Add `src/main/resources/application.yml` with `spring.application.name: ms-auth`.
- Add the test `MsAuthApplicationTests` with a `contextLoads` check.

Not included: web, springdoc, profiles and ports, Docker, database, Spring Security or JWT. Each arrives with the change that first needs it (the dockerize change is next).

## Capabilities

### New Capabilities

None. The skeleton has no business behavior; the build and the `contextLoads` test are its verification.

### Modified Capabilities

None. `skip_specs: true` is set in `.openspec.yaml`.

## Impact

- `product-management-ms-auth`: new build files, wrapper, `.gitattributes` and `src/`.
- `product-management-specs`: this change's artifacts only, committed after archive.
- No APIs or runtime dependencies beyond Spring Boot's core starter.
