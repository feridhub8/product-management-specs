# Proposal

## Why

`product-management-ms-catalog` is an empty repository. Before any catalog feature can be built, the service needs a minimal Spring Boot project that compiles, starts its application context, and passes a test with the committed Gradle wrapper. This is the "empty project that builds" step of the service's step-by-step build-up.

## What Changes

- Add a Gradle build (Groovy DSL) with the committed Gradle wrapper (`gradlew`, `gradlew.bat`, `gradle/wrapper/`).
- `settings.gradle` names the project `ms-catalog`; `build.gradle` uses Spring Boot 4.2.0 and a Java 21 toolchain, with only `spring-boot-starter` and `spring-boot-starter-test` as dependencies.
- Add the main class `com.productmanagement.ms.catalog.MsCatalogApplication`.
- Add `src/main/resources/application.yml` with `spring.application.name: ms-catalog`.
- Add the test `MsCatalogApplicationTests` with a `contextLoads` check.

Not included: web, springdoc, Lombok, MapStruct, database, Kafka, or Docker. Each arrives with the change that first needs it.

## Capabilities

### New Capabilities

None. The skeleton has no business behavior; the build and the `contextLoads` test are its verification.

### Modified Capabilities

None. `skip_specs: true` is set in `.openspec.yaml`.

## Impact

- `product-management-ms-catalog`: first Java/Gradle files; `./gradlew build` becomes the build command.
- New external dependencies: Spring Boot 4.2.0 and the Gradle version bundled by Spring Initializr for it.
- `product-management-specs`: this change's artifacts only, committed after archive.
