# Repository Guidelines

## Project Structure & Module Organization

This repository is a minimal Kotlin/JVM Spring Boot bootstrap for a direct-to-S3 file storage architecture. Application code lives under `src/main/kotlin/com/viniciusandrade/technicaltest/`. Runtime configuration lives in `src/main/resources/`, currently `application.properties`. Tests mirror the package structure under `src/test/kotlin/com/viniciusandrade/technicaltest/`. Gradle wrapper files are committed under `gradle/wrapper/`, with `gradlew` and `gradlew.bat` at the root.

## Build, Test, and Development Commands

Use the Gradle Wrapper rather than a system Gradle installation:

- `./gradlew test` runs the JUnit Platform test suite.
- `./gradlew bootRun` starts the Spring Boot app locally on port `8080`.
- `curl http://localhost:8080/actuator/health` checks the local health endpoint.
- `./gradlew build` compiles, tests, and packages the application.

The project targets Java 21 through Gradle toolchains.

## Coding Style & Naming Conventions

Use Kotlin with Spring idioms and keep the bootstrap lean. Prefer small, focused classes and package them under `com.viniciusandrade.technicaltest`. Kotlin source files should use PascalCase for classes, camelCase for functions and properties, and descriptive test method names. Follow the existing Gradle Kotlin DSL formatting style: tabs in `build.gradle.kts`, concise dependency declarations, and no unused plugins or dependencies.

## Testing Guidelines

Tests use Spring Boot Test, Kotlin Test, JUnit 5, and the JUnit Platform. Place tests in `src/test/kotlin` with names ending in `Tests`, such as `TechnicalTestSeniorSoftwareEngineerApplicationTests`. Add focused tests for new behavior before expanding integration coverage. Run `./gradlew test` before committing.

## Commit & Pull Request Guidelines

The current history uses short conventional-style messages, for example `chore: bootstrap Kotlin project`. Keep commits scoped and imperative. For pull requests, include a short summary, validation commands run, and any intentional omissions. Link issues when available. Screenshots are not required unless a future change adds UI.

## Architecture & Scope Notes

Do not implement AWS, database, Redis, queues, workers, or infrastructure as part of generic setup work. The intended direction is documented in `README.md`: stateless Kotlin API, direct S3 multipart upload, transactional metadata, outbox events, SNS/SQS workers, and CloudFront downloads.
