# Design

## Context

The ms-auth repo holds only `.gitignore`, `README.md` and Graphify files. ms-catalog already has a working Gradle 9.9.2 wrapper whose jar was checked against Gradle's official SHA-256 when it was added. The machine has no global Gradle, and the project rules allow only the committed wrapper. Motivation: see proposal.md.

## Goals / Non-Goals

**Goals:**
- `./gradlew build` succeeds from a clean clone, building with Java 21 regardless of the default JDK.
- The build setup is the same as ms-catalog's at its skeleton step, so both services stay comparable.

**Non-Goals:**
- Running the service as a long-lived process (no web server yet; the application starts and exits).
- Any runtime configuration beyond the application name.

## Decisions

- **Copy the Gradle wrapper from ms-catalog.** `gradlew`, `gradlew.bat` and `gradle/wrapper/` (jar and properties, Gradle 9.9.2) are copied as they are. The jar's SHA-256 is checked again after the copy, against ms-catalog's jar and Gradle's official `gradle-9.9.2-wrapper.jar.sha256`. Alternatives: a new Spring Initializr zip supplied by the user (same result, extra manual step) or downloading it from start.spring.io (an outside request that the network has blocked before).
- **Write the remaining files by hand, matching ms-catalog's skeleton commit.** `settings.gradle`, `build.gradle` (Boot 4.2.0, `io.spring.dependency-management` 1.1.7, group `com.productmanagement`, Java 21 toolchain, `spring-boot-starter`, `spring-boot-starter-test`, `junit-platform-launcher`), `MsAuthApplication`, `application.yml` and `MsAuthApplicationTests`. Only names change (`ms-auth`, `com.productmanagement.ms.auth`, `MsAuth...`).
- **`.gitattributes` with the line-ending rules only.** `/gradlew text eol=lf`, `*.bat text eol=crlf`, `*.jar binary`, so the wrapper runs on every OS. No Graphify merge rule, per the Graphify setup rule.
- **`application.yml`** instead of `application.properties`, as in ms-catalog.
- **Keep the existing repo `.gitignore`.** It already covers Gradle output and keeps the wrapper jar tracked.

## Risks / Trade-offs

- [A copied wrapper could carry an unnoticed change] -> The jar's SHA-256 is compared with Gradle's official value, and the scripts with ms-catalog's, before the first build.
- [The app exits right after start because there is no web server] -> Expected for this step; the dockerize change adds the web server, profiles and ports.
