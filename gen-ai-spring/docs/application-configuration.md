# Application Configuration Architecture (`application.yaml`)

> **Target Audience**: Developers new to Spring Boot committed to mastering framework internals, configuration mechanics, and production-grade AI integration.  
> **Source Configuration**: [`src/main/resources/application.yaml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/main/resources/application.yaml)  
> **Compiled Artifact**: [`target/classes/application.yaml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/target/classes/application.yaml)  
> **Application Entrypoint**: [`GenAiSpringApplication.java`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/main/java/dev/genai/spring/GenAiSpringApplication.java)  
> **Build Descriptor**: [`pom.xml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/pom.xml)  
> **Logging Configuration**: [`logback-spring.xml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/main/resources/logback-spring.xml)

---

## 1. Overview & Responsibilities

In Spring Boot, externalized configuration decouples operational settings, infrastructure credentials, and service parameters from compiled application bytecode. Instead of hardcoding URLs, models, or credentials inside Java source files, Spring Boot provides a unified configuration abstraction known as the `Environment`. 

The primary configuration descriptor in this application is [`application.yaml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/main/resources/application.yaml), which is compiled by Maven into [`target/classes/application.yaml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/target/classes/application.yaml) at the root of the application classpath.

```yaml
spring:
  application:
    name: gen-ai-spring
  ai:
    openai:
      api-key: ${OPENAI_API_KEY}
      chat:
        model: gpt-3.5-turbo
```

```
┌────────────────────────────────────────────────────────────────────────┐
│                        External Configuration                          │
│     Environment Variables  •  CLI Arguments  •  application.yaml       │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │ Loaded by ConfigData API
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│                      Spring Boot Environment                           │
│     PropertySources  •  Active Profiles  •  Placeholder Resolution      │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │ Bound via @ConfigurationProperties
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│                   Spring AI Auto-Configuration                         │
│   OpenAiChatProperties  •  OpenAiConnectionProperties  •  OpenAiApi    │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │ Creates Managed Beans
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│                      Application Runtime                               │
│         OpenAiChatModel  •  ChatClient.Builder  •  Controllers         │
└────────────────────────────────────────────────────────────────────────┘
```

### Core Responsibilities in this Application
1. **Application Identity Management (`spring.application.name`)**:
   - Assigns the logical identity `gen-ai-spring` to the running container.
   - Propagates to Spring Boot Actuator, Spring Cloud service discovery registries, and logging subsystems (such as Logback MDC tags and distributed tracing spans).
2. **AI Model Declaration (`spring.ai.openai.chat.model`)**:
   - Instructs Spring AI’s OpenAI auto-configuration module to target `gpt-3.5-turbo` for chat completion requests.
   - Supplies the default model parameter injected into `OpenAiChatProperties` and used by `OpenAiChatModel`.
3. **Decoupled Credential Resolution (`spring.ai.openai.api-key: ${OPENAI_API_KEY}`)**:
   - Prevents sensitive API tokens from being checked into version control.
   - Uses Spring’s Property Placeholder mechanism `${...}` to dynamically resolve the OpenAI secret token from the host environment at runtime.
4. **Declarative Hierarchy via YAML**:
   - Replaces flat, verbose `.properties` files (`spring.ai.openai.chat.model=...`) with structured, human-readable YAML nesting.

### How it Integrates with the Spring Boot & Spring AI Ecosystem
- **Spring Boot ConfigData API**: During container bootstrapping (before beans are initialized), Spring Boot parses YAML files using the SnakeYAML parser, normalizes nested keys into dot-separated paths, and registers them into the `ConfigurableEnvironment`.
- **Spring AI Auto-Configuration (`spring-ai-starter-model-openai`)**: Activated by the presence of classes from `spring-ai-bom` (version `2.1.0`), Spring AI evaluates `@ConditionalOnProperty` rules against the resolved `spring.ai.openai.*` keys. It automatically instantiates and wires an HTTP client (`OpenAiApi`) and a conversational AI model bean (`OpenAiChatModel`).
- **Distributed Tracing & Logging Integration**: The application name defined in `application.yaml` is queried by Spring's logging subsystem to enrich log lines and telemetry data processed by [`logback-spring.xml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/main/resources/logback-spring.xml).

---

## 2. Spring Lifecycle & Core Mechanics

The loading and binding of [`application.yaml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/main/resources/application.yaml) is handled during the earliest phases of the Spring Boot lifecycle—long before application business beans or controllers are created.

### The Lifecycle Pipeline

```mermaid
flowchart TD
    A["JVM Startup: GenAiSpringApplication.main()"] --> B["SpringApplication.run()"]
    B --> C["Create & Prepare StandardEnvironment"]
    C --> D["ConfigDataEnvironmentPostProcessor triggered"]
    D --> E["SnakeYAML Parser processes application.yaml"]
    E --> F["Register OriginTrackedMapPropertySource into Environment"]
    F --> G["Placeholder Resolver evaluates ${OPENAI_API_KEY}"]
    G --> H["ApplicationContext Created & Refreshed"]
    H --> I["OpenAiAutoConfiguration matches @ConditionalOnClass"]
    I --> J["@ConfigurationProperties binds properties to OpenAiChatProperties"]
    J --> K["OpenAiApi bean initialized with API key"]
    K --> L["OpenAiChatModel bean registered in ApplicationContext"]
    L --> M["Application Ready for Invocations"]
```

### Detailed Lifecycle Phases

#### Phase 1: Environment Preparation & ConfigData Processing
When [`GenAiSpringApplication.java`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/main/java/dev/genai/spring/GenAiSpringApplication.java) calls `SpringApplication.run()`:
1. An instance of `StandardEnvironment` (or `StandardServletEnvironment` for WebMVC applications) is instantiated.
2. Spring Boot emits an `ApplicationEnvironmentPreparedEvent`.
3. Registered `EnvironmentPostProcessor` instances are executed. The most critical is `ConfigDataEnvironmentPostProcessor`.
4. `ConfigDataEnvironmentPostProcessor` delegates to `StandardConfigDataLoader` and uses **SnakeYAML** to read `application.yaml` from `classpath:/`.
5. The nested YAML tree is flattened into property paths:
   - `spring.application.name` -> `"gen-ai-spring"`
   - `spring.ai.openai.api-key` -> `"${OPENAI_API_KEY}"`
   - `spring.ai.openai.chat.model` -> `"gpt-3.5-turbo"`
6. These are packaged into an `OriginTrackedMapPropertySource` (which tracks line and column numbers for actionable error messages) and appended to the `MutablePropertySources` list in the `Environment`.

#### Phase 2: PropertySources Hierarchy & Precedence
Spring Boot evaluates multiple configuration sources in a strict, documented order of precedence. If a property is defined in multiple locations, the highest-precedence source wins:

| Precedence Rank | Property Source | Example |
| :---: | :--- | :--- |
| **1 (Highest)** | Command-line arguments | `--spring.ai.openai.chat.model=gpt-4o` |
| **2** | JVM System Properties (`System.getProperties()`) | `-DOPENAI_API_KEY=sk-...` |
| **3** | OS Environment Variables | `export SPRING_AI_OPENAI_CHAT_MODEL=gpt-4o` |
| **4** | Profile-specific config outside packaged JAR | `config/application-prod.yaml` |
| **5** | Profile-specific config packaged inside JAR | `classpath:/application-prod.yaml` |
| **6** | Application config outside packaged JAR | `config/application.yaml` |
| **7** | Application config packaged inside JAR | `classpath:/application.yaml` (Current File) |
| **8 (Lowest)** | Default properties on `SpringApplication` | `SpringApplication.setDefaultProperties(...)` |

> [!NOTE]
> Notice that `classpath:/application.yaml` is rank 7. This means any value declared inside `application.yaml` can be effortlessly overridden in containerized or CI/CD environments using OS environment variables (rank 3) or CLI flags (rank 1) without modifying or recompiling the application code.

#### Phase 3: Placeholder Resolution (`PropertySourcesPlaceholderConfigurer`)
When a property value contains `${VAR_NAME}` syntax:
1. Spring uses a `PropertyPlaceholderHelper` to scan active `PropertySources`.
2. When resolving `${OPENAI_API_KEY}`, Spring inspects the `SystemEnvironmentPropertySource` (OS environment).
3. If `OPENAI_API_KEY` is present in the OS environment, its value replaces `${OPENAI_API_KEY}`.
4. If it is missing and has no fallback default syntax (e.g., `${OPENAI_API_KEY:default_value}`), Spring throws an actionable `PlaceholderResolutionException` during startup, halting context creation before invalid network calls can occur.

#### Phase 4: Relaxed Binding & `@ConfigurationProperties`
Spring Boot uses a specialized binding engine (`ConfigurationPropertyName` and `Binder`) called **Relaxed Binding**. This allows property names in YAML, environment variables, and Java fields to map seamlessly despite differing casing conventions:

| Convention | Format | Source Typically Used |
| :--- | :--- | :--- |
| **Kebab case** | `spring.ai.openai.api-key` | `application.yaml` (Recommended for YAML) |
| **Camel case** | `spring.ai.openai.apiKey` | Java configuration or properties |
| **Snake case** | `spring.ai.openai.api_key` | Alternative YAML / properties |
| **Screaming Snake case** | `SPRING_AI_OPENAI_API_KEY` | OS Environment Variables (Linux/Docker) |

The binder maps these entries directly into Spring AI's configuration classes:
- `OpenAiConnectionProperties` (`spring.ai.openai`): binds `apiKey`, `baseUrl`, `organizationId`, and `projectId`.
- `OpenAiChatProperties` (`spring.ai.openai.chat`): binds `model`, `options` (temperature, maxTokens, topP), and client flags.

#### Phase 5: Spring AI Auto-Configuration Execution
`OpenAiAutoConfiguration` evaluates the following conditions:
- `@ConditionalOnClass(OpenAiChatModel.class)`: Confirms Spring AI OpenAI library is on the classpath (provided by `pom.xml`).
- `@ConditionalOnProperty(prefix = "spring.ai.openai.chat", name = "enabled", matchIfMissing = true)`: Verifies chat capability is enabled.
- It then constructs:
  1. `RestClient.Builder` / `WebClient.Builder`: Configured with OpenAI base URL (`https://api.openai.com`) and authorization headers (`Bearer ${OPENAI_API_KEY}`).
  2. `OpenAiApi`: The low-level transport client.
  3. `OpenAiChatModel`: The high-level Spring AI abstraction that applications inject into services or controllers.

---

## 3. Multi-Environment Maintenance & Configuration

Production cloud applications must run across multiple deployment tiers—typically `dev` (local developer laptop), `test` (CI/CD pipeline and integration tests), and `prod` (hardened production Kubernetes/cloud cluster).

### Multi-Environment Property Matrix

| Property Key | `dev` (Local) | `test` (CI Pipeline) | `prod` (Production) | Description / Rationale |
| :--- | :--- | :--- | :--- | :--- |
| `spring.application.name` | `gen-ai-spring` | `gen-ai-spring` | `gen-ai-spring` | Logical service identity. |
| `spring.ai.openai.api-key` | `${OPENAI_API_KEY}` (from local `.env`) | `${OPENAI_API_KEY:mock-key}` | Injected via Secret Store / K8s Secret | OpenAI authentication token. |
| `spring.ai.openai.chat.model` | `gpt-3.5-turbo` or `gpt-4o-mini` | `gpt-3.5-turbo` | `gpt-4o` | Model tier balancing cost vs capability. |
| `spring.ai.openai.chat.options.temperature` | `0.7` | `0.0` (deterministic test assertions) | `0.3` | Randomness/creativity control. |
| `spring.ai.openai.base-url` | `https://api.openai.com` | `http://localhost:8080/mock-openai` (WireMock) | `https://api.openai.com` | Target API gateway or mock mock server. |

---

### Profile Strategy

Spring Boot supports two primary mechanisms for multi-environment profiles:
1. **Multi-File Profile Architecture (`application-{profile}.yaml`)**: Separate files for distinct environments.
2. **Multi-Document YAML (`---` document separators with `spring.config.activate.on-profile`)**: All profiles contained within a single declarative file.

#### Recommended Architecture: Multi-File Profile Strategy

##### 1. Base Configuration ([`application.yaml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/main/resources/application.yaml))
Defines global defaults common to all environments:
```yaml
spring:
  application:
    name: gen-ai-spring
  ai:
    openai:
      api-key: ${OPENAI_API_KEY}
      chat:
        model: gpt-3.5-turbo
```

##### 2. Development Profile (`src/main/resources/application-dev.yaml`)
Optimized for local developer productivity, rapid feedback, and cost efficiency:
```yaml
spring:
  ai:
    openai:
      chat:
        model: gpt-3.5-turbo
        options:
          temperature: 0.7

logging:
  level:
    org.springframework.ai: DEBUG
    org.springframework.web.client.RestClient: TRACE
```

##### 3. Testing Profile (`src/main/resources/application-test.yaml`)
Optimized for continuous integration and deterministic test execution without incurring paid API costs:
```yaml
spring:
  ai:
    openai:
      api-key: mock-test-key-not-for-real-calls
      chat:
        options:
          temperature: 0.0

# Optional: route to a local Testcontainers WireMock instance
# spring.ai.openai.base-url: http://localhost:8089
```

##### 4. Production Profile (`src/main/resources/application-prod.yaml`)
Hardened for resilience, advanced model reasoning, and security:
```yaml
spring:
  ai:
    openai:
      chat:
        model: gpt-4o
        options:
          temperature: 0.2
          max-tokens: 2048

logging:
  level:
    org.springframework.ai: WARN
    org.springframework.web.client: INFO
```

---

### 12-Factor Environment Variable Overrides

Following the [Twelve-Factor App methodology](https://12factor.net/config), configuration strictly varies across deployments without modifying code or YAML files. Spring Boot converts uppercase environment variables with underscores to match YAML properties:

```bash
# 1. Override the application name
export SPRING_APPLICATION_NAME=gen-ai-spring-prod

# 2. Provide the OpenAI secret key
export OPENAI_API_KEY=sk-proj-yourActualProductionTokenHere

# 3. Dynamically switch model to GPT-4o in production
export SPRING_AI_OPENAI_CHAT_MODEL=gpt-4o

# 4. Activate specific Spring profile
export SPRING_PROFILES_ACTIVE=prod
```

### Secret Management Best Practices

> [!WARNING]
> Never commit raw API keys or tokens into `application.yaml` or git repositories. The `${OPENAI_API_KEY}` pattern used in this project ensures the repository remains safe to share publicly.

#### 1. Local Developer Setup (`.env` file)
Developers should store their local API key in a `.env` file that is strictly included in `.gitignore`:
```bash
# .env (NEVER COMMIT)
OPENAI_API_KEY=sk-proj-1234567890abcdef
```
Load it into your terminal session before starting the application:
```bash
export $(cat .env | xargs)
./mvnw spring-boot:run
```

#### 2. Containerized / Kubernetes Deployments
In Kubernetes, store the API token in a `Secret` and mount it as an environment variable into the pod specification:
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: openai-secrets
type: Opaque
stringData:
  OPENAI_API_KEY: "sk-proj-productionSecretKeyHere"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: gen-ai-spring
spec:
  template:
    spec:
      containers:
        - name: app
          image: gen-ai-spring:0.0.1-SNAPSHOT
          env:
            - name: OPENAI_API_KEY
              valueFrom:
                secretKeyRef:
                  name: openai-secrets
                  key: OPENAI_API_KEY
            - name: SPRING_PROFILES_ACTIVE
              value: "prod"
```

#### 3. Preventing Credential Leaks in Logs & Actuator
- **Spring Boot Actuator**: If `spring-boot-starter-actuator` is included, the `/actuator/env` endpoint automatically sanitizes keys matching `*key*`, `*secret*`, or `*token*`, rendering them as `******`.
- **Wire Logging**: Never enable `TRACE` level on HTTP clients (`org.springframework.web.client` or `org.apache.hc`) in production environments, as HTTP `Authorization: Bearer sk-...` headers will be printed to plain-text logs.

---

## 4. Debugging & Troubleshooting Guide

### Key Loggers & Diagnostic Levels
Add these logger configurations to [`application.yaml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/main/resources/application.yaml) or [`logback-spring.xml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/main/resources/logback-spring.xml) when diagnosing startup or runtime configuration issues:

```yaml
logging:
  level:
    # 1. Traces ConfigData loading, property source additions, and profile resolutions
    org.springframework.boot.context.config: TRACE
    
    # 2. Displays exact property evaluations and placeholder replacements
    org.springframework.core.env: TRACE
    
    # 3. Shows @ConfigurationProperties binding attempts and validation results
    org.springframework.boot.context.properties: DEBUG
    
    # 4. Traces Spring AI prompt submissions, completions, and token usage
    org.springframework.ai: DEBUG
    
    # 5. Dumps raw HTTP request and response payloads to/from OpenAI (DEV ONLY)
    org.springframework.web.client.RestClient: TRACE
```

---

### Critical Breakpoint Locations

| Phase | Class & Method | Inspection Goal |
| :--- | :--- | :--- |
| **Config Loading** | `ConfigDataEnvironmentPostProcessor#postProcessEnvironment` | Inspect `environment.getPropertySources()` to verify `application.yaml` was discovered and parsed. |
| **Placeholder Eval** | `PropertySourcesPropertyResolver#getProperty` | Verify the exact string value returned when resolving `${OPENAI_API_KEY}`. |
| **Object Binding** | `ConfigurationPropertiesBinder#bind` | Check `target` object (`OpenAiChatProperties`) and verify fields like `model` receive the bound value. |
| **AI Client Init** | `OpenAiAutoConfiguration#openAiChatModel` | Verify that the `OpenAiApi` bean is supplied with the resolved API key and base URL. |
| **HTTP Dispatch** | `OpenAiApi#chatCompletionEntity` | Inspect outgoing prompt payload, model parameter, and headers right before network transmission. |

---

### Common Failure Modes & Resolutions

#### 1. Missing Environment Variable on Startup
- **Symptom**:
  ```
  java.lang.IllegalArgumentException: Could not resolve placeholder 'OPENAI_API_KEY' in value "${OPENAI_API_KEY}"
  ```
- **Root Cause**: The application requires `${OPENAI_API_KEY}`, but no OS environment variable, JVM system property, or active profile supplies a value for `OPENAI_API_KEY`.
- **Remedy**:
  - For local runs: Export the variable in your shell (`export OPENAI_API_KEY="sk-..."`) or configure it in your IDE Run Configuration.
  - For optional/fallback values: Provide a default fallback syntax in `application.yaml`:
    ```yaml
    spring:
      ai:
        openai:
          api-key: ${OPENAI_API_KEY:} # Fallback to empty string if missing
    ```

#### 2. OpenAI Authentication Failure (HTTP 401 Unauthorized)
- **Symptom**:
  ```
  org.springframework.ai.retry.NonTransientAiException: 401 - { "error": { "message": "Incorrect API key provided: ...", "type": "invalid_request_error" } }
  ```
- **Root Cause**: The environment variable `OPENAI_API_KEY` was resolved, but the value is invalid, expired, revoked, or contains accidental surrounding whitespace or quotation marks.
- **Remedy**:
  - Re-generate an API key in the OpenAI developer platform.
  - Verify no literal quotes were exported: use `export OPENAI_API_KEY=sk-...` instead of `export OPENAI_API_KEY="\"sk-...\""`.

#### 3. OpenAI Quota or Rate Limit Exceeded (HTTP 429)
- **Symptom**:
  ```
  org.springframework.ai.retry.TransientAiException: 429 - { "error": { "message": "You exceeded your current quota...", "type": "insufficient_quota" } }
  ```
- **Root Cause**: The OpenAI account associated with the API key has exhausted its credit balance or hit tier rate limits (requests per minute / tokens per minute).
- **Remedy**:
  - Verify account billing at `https://platform.openai.com/account/billing`.
  - In `application.yaml`, switch to a more cost-effective model (e.g., `gpt-4o-mini`).

#### 4. SnakeYAML Parsing Error (Tabs vs Spaces)
- **Symptom**:
  ```
  org.yaml.snakeyaml.scanner.ScannerException: while scanning for the next token found character '\t' that cannot start any token
  ```
- **Root Cause**: Standard YAML syntax forbids tab characters (`\t`) for indentation; only ASCII spaces are permitted.
- **Remedy**: Configure your code editor to convert tabs to spaces (2 spaces per indentation level) and reformat `application.yaml`.

---

## 5. Linear Step-by-Step Execution Walkthrough

The following sequence diagram and chronological breakdown trace how the properties in [`application.yaml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/main/resources/application.yaml) are discovered, parsed, bound, and used to execute an AI chat completion request at runtime:

```mermaid
sequenceDiagram
    autonumber
    participant App as GenAiSpringApplication (main)
    participant Boot as SpringApplication
    participant PostProc as ConfigDataEnvironmentPostProcessor
    participant Snake as SnakeYAML Engine
    participant Env as StandardEnvironment
    participant Binder as ConfigurationPropertiesBinder
    participant AutoConfig as OpenAiAutoConfiguration
    participant Model as OpenAiChatModel
    participant OpenAI as OpenAI Cloud API

    App->>Boot: run(GenAiSpringApplication.class, args)
    Boot->>Env: Create StandardEnvironment
    Boot->>PostProc: postProcessEnvironment(env)
    PostProc->>Snake: Parse classpath:/application.yaml
    Snake-->>PostProc: Map (spring.application.name, spring.ai.openai.*)
    PostProc->>Env: Register OriginTrackedMapPropertySource
    Env->>Env: Resolve ${OPENAI_API_KEY} against OS Environment
    Boot->>AutoConfig: Initialize Auto-Configuration Classes
    AutoConfig->>Binder: Bind "spring.ai.openai.chat" properties
    Binder->>Env: Query "spring.ai.openai.chat.model"
    Env-->>Binder: Return "gpt-3.5-turbo"
    Binder-->>AutoConfig: Return populated OpenAiChatProperties
    AutoConfig->>Model: new OpenAiChatModel(openAiApi, openAiChatProperties)
    Note over Model: Ready for Dependency Injection
    App->>Model: call(new Prompt("Hello, world!"))
    Model->>OpenAI: POST https://api.openai.com/v1/chat/completions (model: gpt-3.5-turbo, Auth: Bearer sk-...)
    OpenAI-->>Model: HTTP 200 OK (Completion Response JSON)
    Model-->>App: ChatResponse
```

### Chronological Step Breakdown

- **Step 1: Application Launch**:
  The JVM invokes `main()` in [`GenAiSpringApplication.java`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/main/java/dev/genai/spring/GenAiSpringApplication.java), which delegates to `SpringApplication.run()`.
- **Step 2: Environment Instantiation**:
  Spring Boot instantiates `StandardEnvironment`, initializing default JVM system properties and OS environment variable property sources.
- **Step 3: YAML Discovery & Parsing**:
  `ConfigDataEnvironmentPostProcessor` detects `application.yaml` on the classpath. It invokes SnakeYAML, which converts the YAML structure into a hierarchical tree and flattens it into dotted property keys.
- **Step 4: Property Source Registration**:
  The flattened properties are stored inside an `OriginTrackedMapPropertySource` named `Config resource 'class path resource [application.yaml]' via location 'optional:classpath:/'`.
- **Step 5: Dynamic Placeholder Substitution**:
  Spring's placeholder resolver evaluates `${OPENAI_API_KEY}` against the OS environment. If found, the token value is assigned to `spring.ai.openai.api-key`.
- **Step 6: Context Refresh & Auto-Configuration**:
  The `AnnotationConfigApplicationContext` is created and refreshed. Spring Boot discovers `OpenAiAutoConfiguration` declared in `spring-ai-starter-model-openai`.
- **Step 7: Strongly Typed Binding**:
  The `ConfigurationPropertiesBinder` instantiates `OpenAiChatProperties` and injects `model: gpt-3.5-turbo` and related options from the `Environment`.
- **Step 8: AI Model Bean Creation**:
  `OpenAiAutoConfiguration` constructs an `OpenAiApi` HTTP client with the resolved API key and passes it to the constructor of `OpenAiChatModel`. The `OpenAiChatModel` bean is registered as a singleton in the `ApplicationContext`.
- **Step 9: Runtime Request Dispatch**:
  When application code calls `ChatModel.call(prompt)`, `OpenAiChatModel` serializes the prompt into an OpenAI-compliant JSON payload with `"model": "gpt-3.5-turbo"` and issues an authenticated HTTP POST request to `https://api.openai.com/v1/chat/completions`.

---

## 6. FAQ & Common Beginner Pitfalls

### Pitfall 1: Indentation with Tab Characters
- **The Mistake**: Using the Tab key inside `application.yaml` instead of spaces.
- **Why it Happens**: Many text editors insert `\t` on Tab press. The YAML standard strictly forbids tabs for indentation because different editors display tab widths inconsistently, corrupting hierarchical trees.
- **The Right Way**: Configure your IDE (IntelliJ IDEA, VS Code, Eclipse) to insert 2 spaces when pressing Tab in `.yaml` / `.yml` files.

### Pitfall 2: Relaxed Binding Casing Confusion
- **The Mistake**: Wondering why setting `export spring_ai_openai_api-key="sk-..."` in Linux terminal fails to bind.
- **Why it Happens**: Linux shell variables do not permit hyphens (`-`). Spring Boot’s Relaxed Binding rules require converting hyphens and dots to underscores and capitalizing all characters: `SPRING_AI_OPENAI_API_KEY`.
- **The Right Way**: Use kebab-case in YAML files (`api-key`), camelCase in Java classes (`apiKey`), and SCREAMING_SNAKE_CASE in environment variables (`API_KEY`).

### Pitfall 3: Failing Startup due to Strict Placeholder Resolution
- **The Mistake**: Starting the application for unit testing without having an `OPENAI_API_KEY` environment variable set, causing an immediate crash during startup.
- **Why it Happens**: Spring Boot treats unresolvable `${VAR}` placeholders as fatal errors by default to prevent applications from running in half-configured states.
- **The Right Way**: In test profiles or non-AI local development, supply a default fallback syntax:
  ```yaml
  spring:
    ai:
      openai:
        api-key: ${OPENAI_API_KEY:mock-key-for-local-testing}
  ```
  Or disable the chat client conditionally in unit tests with `spring.ai.openai.chat.enabled: false`.

### Pitfall 4: Property Precedence Traps (Overriding Conflicts)
- **The Mistake**: Changing `spring.ai.openai.chat.model` to `gpt-4o` in `application.yaml`, but the application continues to use `gpt-3.5-turbo` at runtime.
- **Why it Happens**: An OS environment variable (`SPRING_AI_OPENAI_CHAT_MODEL`) or a system property (`-Dspring.ai.openai.chat.model`) was previously exported on the host machine. Because environment variables (rank 3) have higher precedence than `application.yaml` (rank 7), the YAML change is silently superseded.
- **The Right Way**: Inspect active properties during startup with `logging.level.org.springframework.core.env=TRACE` or check active shell variables with `env | grep -i spring`.

### Pitfall 5: Hardcoding Credentials in Source Control
- **The Mistake**: Replacing `${OPENAI_API_KEY}` with a raw key string like `sk-proj-9a8b7c6d...` directly in `application.yaml` and committing it to git.
- **Why it Happens**: Developers test quickly locally and forget to revert the hardcoded key before pushing. Automated git scanners (e.g., GitHub Secret Scanning) immediately flag the key, causing OpenAI to automatically revoke it.
- **The Right Way**: Keep `application.yaml` strictly referencing `${OPENAI_API_KEY}` and use local `.env` files or IDE environment variables.
