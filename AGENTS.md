# AGENTS.md — ddm-starter-kafka

> Global code style, Javadoc rules, environment config policy, and Git conventions
> are defined in the Global CLAUDE.md. This file covers only what
> is specific to this library.

## Build & Test Commands

```shell
# Full build: compile + unit tests + checkstyle + coverage
mvn verify

# Build without tests
mvn package -DskipTests

# Unit tests only
mvn test

# Run a single test class
mvn test -Dtest=StartupKafkaTopicsCreatorTest

# Run a single test method
mvn test -Dtest=StartupKafkaTopicsCreatorTest#shouldCreateKafkaTopics

# Checkstyle only
mvn checkstyle:check
```

> There are **no integration tests** in this project (`src/it/java/` does not exist).
> The `mvn failsafe:integration-test` command from the template is not applicable here.

## Architecture

Single-module Maven library (Spring Boot 4.1.x starter, Java 21). Consumers add it as
a Maven dependency; auto-configuration activates via `META-INF/spring/
org.springframework.boot.autoconfigure.AutoConfiguration.imports` (Spring Boot 3+ style).

### Package structure

```
com.epam.digital.data.platform.starter.kafka
├── KafkaAutoConfiguration             # @Configuration entry point, triggers @ComponentScan
├── config/                             # Configuration and properties classes
│   ├── KafkaAdminConfig               # Configures Kafka admin operations
│   ├── KafkaConsumerConfig            # Configures Kafka consumer beans
│   ├── KafkaProducerConfig            # Configures Kafka producer beans
│   ├── KafkaRequestReplyConfig        # Configures request-reply pattern beans
│   ├── SslUtil                        # SSL/TLS certificate utilities
│   └── properties/
│       ├── KafkaProperties            # @ConfigurationProperties for Kafka config
│       ├── KafkaConsumer              # Consumer-specific properties
│       ├── KafkaProducer              # Producer-specific properties
│       └── KafkaSslProperties         # SSL/TLS configuration properties
├── service/
│   └── StartupKafkaTopicsCreator      # Automatically creates topics on application startup
└── exception/
    └── CreateKafkaTopicException      # Exception for topic creation failures
```

### Key patterns

- **Single responsibility**: Kafka Spring Boot starter configuration with support for
  producer, consumer, admin, and request-reply patterns.
- **Auto-configuration**: `KafkaAutoConfiguration` triggers `@ComponentScan` to discover
  configuration beans and properties.
- **Startup initialization**: `StartupKafkaTopicsCreator` uses `ApplicationRunner` to
  create Kafka topics automatically on application startup.
- **SSL/TLS support**: `SslUtil` provides certificate handling for encrypted connections.
- **Properties-driven configuration**: `KafkaProperties` and related classes use
  `@ConfigurationProperties` for externalizing configuration.
- **Modular configurations**: Separate config classes for consumer, producer, admin, and
  request-reply patterns allow selective bean registration.

## Code Style

### Language & toolchain
- Java 21, Spring Boot 4.1.x
- No Lombok — write constructors manually
- Use `var` for local variables where the type is obvious from context

### Dependency injection
- **Constructor injection only** — never `@Autowired` field injection
- Annotate beans with `@Component`; use `@Configuration` + `@Bean` for infrastructure
- Prefer `@ConditionalOn*` annotations over runtime `if` checks for optional beans

### Logging
- Use SLF4J directly: `private final Logger log = LoggerFactory.getLogger(getClass());`
- For static contexts (utility/helper classes): `private static final Logger LOG = LoggerFactory.getLogger(Foo.class);`
- Instance loggers use `log` (lowercase); static loggers use `LOG` (UPPER_SNAKE_CASE)

### Imports & naming
- **Never** use fully qualified class names inline — always add an import
- Classes: `PascalCase`
- Methods and variables: `camelCase`
- Constants: `UPPER_SNAKE_CASE` — group them in a dedicated `*Constants` class with a
  private constructor if needed
- Packages: `lowercase`

### Formatting
- Max line length: 120 characters
- Indentation: 2 spaces (no tabs)
- Follow Google Java Style Guide

### Javadoc
- Add Javadoc (`/** */`) to all public classes and public/package-private methods
- Include `@param`, `@return`, `@throws` tags where applicable
- Use `{@link}`, `{@code}` for references and inline code
- Use `//` only for short clarifying comments inside method bodies — never to describe
  what a class or method does

### Copyright header
Every new file must carry the Apache 2.0 license header:
```java
/*
 * Copyright 2026 EPAM Systems.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *      https://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
```

## Testing Conventions

- **Location**: `src/test/java/` — mirrors main source package structure
- **Naming**: `*Test.java`
- **Framework**: JUnit 5 + Mockito; no Spring context in any test
- **Class annotation**: `@ExtendWith(MockitoExtension.class)` on every test class
- **Mocks**: `@Mock` for collaborators; `@InjectMocks` when constructor injection maps cleanly
- **Assertions**: AssertJ (`assertThat(...)`) preferred; JUnit `Assertions` acceptable for
  simple equality/exception checks
- **Argument capture**: Use `ArgumentCaptor` to verify payloads passed to collaborators
- **Method naming**: `shouldXxx` or `expectXxx` style (e.g., `shouldDeserializeLocalDateTime`)
- **Lifecycle**: `@BeforeEach` for shared setup; no `@AfterEach` teardown needed (no
  persistent state)
- No `@SpringBootTest`, no TestContainers, no WireMock

### Coverage exclusions (Sonar)
The following are excluded from coverage enforcement and do not need tests:
- All `*Config*` classes (e.g., `DatabaseConfig`, `JooqConfig`)
- `DatabaseProperties` and other `*Properties` configuration classes

## Git Conventions

- Commit message format: `[TICKET-ID] Short description` (imperative, under 72 chars)
- Run `mvn verify` before committing
- Never create git worktrees
