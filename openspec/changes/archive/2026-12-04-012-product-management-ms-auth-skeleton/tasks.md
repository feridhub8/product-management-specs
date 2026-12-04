# Tasks

## 1. Build and wrapper

- [x] 1.1 Copy `gradlew`, `gradlew.bat` and `gradle/wrapper/` from ms-catalog into `product-management-ms-auth`; verify the jar's SHA-256 equals ms-catalog's and Gradle's official `gradle-9.9.2-wrapper.jar.sha256`, and that `gradlew` is executable
- [x] 1.2 Add `.gitattributes` with `/gradlew text eol=lf`, `*.bat text eol=crlf` and `*.jar binary` (no Graphify merge rule)
- [x] 1.3 Add `settings.gradle` with `rootProject.name = 'ms-auth'` and `build.gradle` with Spring Boot 4.2.0, `io.spring.dependency-management` 1.1.7, group `com.productmanagement`, version `0.0.1-SNAPSHOT`, a Java 21 toolchain, and only `spring-boot-starter`, `spring-boot-starter-test` and `junit-platform-launcher`; verify by comparing with ms-catalog's skeleton commit

## 2. Application

- [x] 2.1 Add the main class `com.productmanagement.ms.auth.MsAuthApplication` and `src/main/resources/application.yml` with `spring.application.name: ms-auth`
- [x] 2.2 Add the test `MsAuthApplicationTests.contextLoads` in `src/test/java/com/productmanagement/ms/auth/`; verify `./gradlew build` succeeds and the test report shows `contextLoads` passed

## 3. Pre-commit checks

- [x] 3.1 Verify `git check-ignore build .gradle` ignores both, `gradle/wrapper/gradle-wrapper.jar` is not ignored, and `grep -rn "/Users/" --exclude-dir=.git --exclude-dir=build --exclude-dir=.gradle --exclude-dir=graphify-out --exclude-dir=.idea .` returns nothing
- [x] 3.2 Run `graphify update .` to refresh the graph; then stop for review. After approval propose the file list and a one-line Conventional Commits message (no trailer), commit, and push to `origin main` after push approval; verify `git status -sb` shows `main...origin/main`

## Workflow follow-up

- Archive the change with `/opsx:archive`.
- After archive, propose the commit of this change's artifacts in `product-management-specs` for approval, then push.
