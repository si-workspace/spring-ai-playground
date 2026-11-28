# Logging Architecture & Configuration (`logback-spring.xml`)

> **Target Audience**: Developers new to Spring Boot committed to mastering framework internals and production-grade practices.  
> **Source Configuration**: [`logback-spring.xml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/main/resources/logback-spring.xml)  
> **Application Properties**: [`application.yaml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/main/resources/application.yaml)

---

## 1. Overview & Responsibilities

In Spring Boot applications, logging is not an afterthought; it is a critical diagnostic pipeline. By default, Spring Boot uses [SLF4J (Simple Logging Facade for Java)](https://www.slf4j.org/) as an abstraction layer backed by [Logback](https://logback.qos.ch/) as the concrete logging engine.

### Core Responsibilities in this Application
1. **Context-Aware Event Capture**: Captures log events from the application (`dev.genai.spring`), Spring Framework internals, and the Spring AI OpenAI module (`org.springframework.ai`).
2. **Distributed Tracing Integration (MDC)**: Automatically binds correlation IDs (`traceId` and `spanId`) into log lines from the Mapped Diagnostic Context (MDC), enabling end-to-end request tracing across AI service calls.
3. **Environment-Specific Log Routing**: Dynamically toggles between human-readable, colorized terminal output for local development and high-throughput, non-blocking file archiving for production.
4. **I/O Isolation for AI Latency**: Offloads file writing to asynchronous background threads to prevent disk I/O latency from compounding long-running AI API invocations.

### How it Integrates with the Spring Boot Ecosystem
Spring Boot bundles `spring-boot-starter-logging` inside `spring-boot-starter-webmvc`. The configuration file is deliberately named `logback-spring.xml` rather than `logback.xml`. 

```
┌──────────────────────────────────────────────────────────┐
│                   Application Code                       │
│             LoggerFactory.getLogger(...)                 │
└─────────────────────────────┬────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────┐
│                 SLF4J (API Facade)                       │
│    org.slf4j.Logger / org.slf4j.MDC                      │
└─────────────────────────────┬────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────┐
│              Logback Engine (Implementation)             │
│    ch.qos.logback.classic.Logger                         │
└─────────────────────────────┬────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────┐
│          Spring Boot Logging Extensions                  │
│  <springProfile>, <springProperty>, Color Converters     │
└──────────────────────────────────────────────────────────┘
```

> [!IMPORTANT]
> **Why `-spring.xml` suffix?**  
> If you name the file `logback.xml`, the Logback library initializes directly from the classpath **before** Spring Boot starts. As a result, Spring features like `<springProfile>` and `<springProperty>` will fail to resolve. Using `logback-spring.xml` instructs Logback to defer initialization until Spring Boot's `LoggingApplicationListener` can configure it with the active `Environment`.

---

## 2. Spring Lifecycle & Core Mechanics

Understanding when and how logging starts is crucial for mastering Spring Boot. Logging is initialized **before** any Spring Beans or the `ApplicationContext` exist.

### Initialization Timeline
1. **`ApplicationStartingEvent`**: Spring Boot starts. Basic, primitive console logging is activated so early startup errors can be printed.
2. **`ApplicationEnvironmentPreparedEvent`**: The Spring `Environment` is constructed (loading `application.yaml`, system properties, and environment variables). At this moment, Spring's `LoggingApplicationListener` intercepts execution and locates [`logback-spring.xml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/main/resources/logback-spring.xml).
3. **Property Binding & Profile Evaluation**:
   - `<springProperty>` directives resolve values from Spring's `Environment` (e.g. `spring.application.name` resolving to `gen-ai-spring` and `logging.file.path` to `./logs`) and inject them into the Logback `LoggerContext`.
   - `<springProfile>` elements evaluate the active profiles (`dev`, `prod`, `default`). The matching branches are registered, and non-matching appenders are discarded.
4. **Runtime Log Processing & Dynamic Reloading**: The file specifies `<configuration scan="true" scanPeriod="30 seconds">`. Logback's `ReconfigureOnChangeFilter` creates a background scan task that watches the configuration file and reloads logging levels without restarting the JVM.
5. **Context Shutdown**: During JVM graceful shutdown, Spring triggers `LogbackLoggingSystem.cleanUp()`, which flushes asynchronous queue buffers and cleanly closes file handlers.

```mermaid
flowchart TD
    A["JVM Starts: SpringApplication.run()"] --> B["Event: ApplicationStartingEvent<br/>(Early Console Logger Active)"]
    B --> C["Event: ApplicationEnvironmentPreparedEvent<br/>(application.yaml & Environment Ready)"]
    C --> D["LoggingApplicationListener triggered"]
    D --> E["Parse logback-spring.xml"]
    E --> F["Resolve &lt;springProperty&gt; from Spring Environment"]
    F --> G["Evaluate &lt;springProfile&gt; (dev vs prod)"]
    G --> H["Initialize Logback LoggerContext & Appenders"]
    H --> I["ApplicationContext Created & Beans Initialized"]
    I --> J["Runtime: Background Scan periodically checks file edits (scanPeriod='30s')"]
    J --> K["JVM Shutdown: Flush async buffers and close Appenders"]
```

---

## 3. Multi-Environment Maintenance & Configuration

[`logback-spring.xml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/main/resources/logback-spring.xml) provides distinct profiles for local development and production.

### Profile Breakdown

| Configuration Feature | `dev` / `default` Profile | `prod` Profile |
| :--- | :--- | :--- |
| **Active Appenders** | `CONSOLE` | `CONSOLE` + `ASYNC_FILE` |
| **Output Destination** | Standard Output (stdout) | Terminal + `./logs/gen-ai-spring.log` |
| **`dev.genai.spring` Level** | `DEBUG` | `INFO` |
| **`org.springframework.ai` Level** | `DEBUG` (Inspect prompts & completions) | `INFO` |
| **File Archiving Policy** | None | Size and Time Based (`.log.gz`) |
| **Asynchronous Buffering** | Disabled (Direct stdout flush) | Enabled (`AsyncAppender`, 512 queue size) |

### Key Configuration Directives

#### 1. Dynamic Spring Property Extraction
```xml
<springProperty scope="context" name="APP_NAME" source="spring.application.name" defaultValue="gen-ai-spring"/>
<springProperty scope="context" name="LOG_PATH" source="logging.file.path" defaultValue="./logs"/>
<property name="LOG_FILE" value="${LOG_PATH}/${APP_NAME}.log"/>
```
- Reads directly from [`application.yaml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/main/resources/application.yaml) or system environment variables.
- If you deploy with `LOGGING_FILE_PATH=/var/log/app`, Logback automatically writes logs to that directory without modifying XML files.

#### 2. Production Asynchronous Rolling File Appender
```xml
<appender name="ASYNC_FILE" class="ch.qos.logback.classic.AsyncAppender">
    <queueSize>512</queueSize>
    <discardingThreshold>0</discardingThreshold>
    <neverBlock>false</neverBlock>
    <includeCallerData>false</includeCallerData>
    <appender-ref ref="FILE"/>
</appender>
```
- **`queueSize=512`**: Holds up to 512 log events in memory.
- **`discardingThreshold=0`**: By default, Logback drops `TRACE`, `DEBUG`, and `INFO` events when the queue is 80% full. Setting this to `0` guarantees **zero log loss**.
- **`includeCallerData=false`**: Prevents expensive JVM stack frame extraction in production, significantly improving throughput.

#### 3. Rollover & Archiving Policy
- **Daily Rollover**: Archival occurs at midnight: `${LOG_PATH}/archived/${APP_NAME}-%d{yyyy-MM-dd}.%i.log.gz`.
- **GZIP Compression**: Archived files are automatically compressed (`.gz`) to save disk space.
- **Caps**: `maxFileSize=10MB`, `maxHistory=30` (30 days), and `totalSizeCap=3GB`.

---

## 4. Debugging & Troubleshooting Guide

### Diagnostic Log Levels
To troubleshoot Spring AI or application behavior locally without editing XML, override log levels via command line or [`application.yaml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/main/resources/application.yaml):

```yaml
logging:
  level:
    org.springframework.ai: TRACE       # Shows raw HTTP payloads sent to OpenAI
    dev.genai.spring: DEBUG             # Detailed application trace
    org.springframework.web: DEBUG      # Incoming MVC request dispatching
```

### Strategic Breakpoint Locations
When debugging logging and Spring Boot startup:
1. **`org.springframework.boot.context.logging.LoggingApplicationListener#onApplicationEnvironmentPreparedEvent`**: Verify when properties like `spring.application.name` and active profiles are extracted.
2. **`ch.qos.logback.classic.Logger#callAppenders`**: Step into log event delivery to see which appenders are called and why an event might be filtered.
3. **`ch.qos.logback.classic.AsyncAppender#append`**: Inspect the queue state and verify if worker threads are processing log events.

### Common Issues & Troubleshooting

| Symptom | Root Cause | Remediation |
| :--- | :--- | :--- |
| Log file named `APP_NAME_IS_UNDEFINED.log` | Config file named `logback.xml` instead of `logback-spring.xml`, or property not found in Spring Environment. | Ensure filename is `logback-spring.xml` and `springProperty` has a valid fallback `defaultValue`. |
| Logs truncated or missing on container restart | Application terminated abruptly (`kill -9`), preventing `AsyncAppender` queue from flushing. | Use `SIGTERM` (`kill -15`) so Spring's shutdown hook triggers `LogbackLoggingSystem.cleanUp()`. |
| Colors show as raw escape codes in terminal (e.g. `[31m`) | Terminal does not support ANSI escapes or terminal output is redirected to a file. | Use standard ANSI-compliant terminals or configure `%clr` with fallback options. |
| Memory spikes during high load | `AsyncAppender` queue saturated or caller data extraction enabled. | Keep `includeCallerData=false` and tune `queueSize`. |

---

## 5. Linear Step-by-Step Execution Walkthrough

Here is the step-by-step lifecycle of a single logging invocation inside this application (e.g. when an AI request is executed):

```mermaid
sequenceDiagram
    autonumber
    actor Caller as HTTP Client / User
    participant App as GenAiSpringApplication / Service
    participant SLF4J as SLF4J Logger
    participant Logback as Logback Logger Context
    participant Queue as AsyncAppender (BlockingQueue)
    participant Worker as AsyncAppender Worker Thread
    participant File as RollingFileAppender (Disk)

    Caller->>App: Trigger AI Request
    App->>SLF4J: log.info("Generating AI response for query...")
    SLF4J->>Logback: build LoggingEvent(timestamp, thread, MDC)
    Logback->>Logback: Evaluate Level Filter (INFO >= INFO -> PASS)
    
    rect rgb(240, 248, 255)
        Note over Logback,Queue: Asynchronous Handoff (Production)
        Logback->>Queue: queue.put(LoggingEvent) [Instant Return to App]
    end
    
    App-->>Caller: Proceed with AI API call (No disk I/O wait!)
    
    rect rgb(255, 250, 240)
        Note over Worker,File: Background Disk I/O
        Worker->>Queue: queue.take()
        Worker->>File: PatternLayout.encode(LoggingEvent)
        File->>Disk: Write bytes to gen-ai-spring.log
        File->>File: Check rollover conditions (10MB / midnight)
    end
```

### Detailed Chronological Steps
1. **Invocation**: Application code calls `log.info(...)` or `log.debug(...)`.
2. **MDC Enrichment**: SLF4J retrieves active MDC context (`traceId`, `spanId`) bound to the current thread.
3. **Threshold Check**: Logback checks if `INFO` is enabled for the logger category (`dev.genai.spring`). If disabled, execution exits immediately with zero allocations.
4. **Event Creation**: A `LoggingEvent` object is instantiated containing message parameters, timestamp, thread name, and MDC attributes.
5. **Console Appending**: In all profiles, `CONSOLE` encodes the event with ANSI colors and writes to `System.out`.
6. **Async Appending (Prod)**: In `prod`, the `LoggingEvent` is placed onto `AsyncAppender`'s internal `ArrayBlockingQueue`. The calling application thread immediately returns to execute business logic.
7. **Disk Writing & Compression**: A dedicated background daemon thread drains the queue, encodes characters using UTF-8, and writes to `./logs/gen-ai-spring.log`. If midnight strikes or the file exceeds 10MB, the active file is closed and compressed into `./logs/archived/gen-ai-spring-YYYY-MM-DD.i.log.gz`.

---

## 6. FAQ & Common Beginner Pitfalls

### Pitfall 1: String Concatenation in Log Statements
- **The Mistake**:
  ```java
  // BAD: Concatenation runs even if DEBUG is disabled!
  log.debug("Processing request payload: " + expensiveObject.toDetailedString());
  ```
- **Why it happens in Spring**: Even when the logger level is set to `INFO`, the JVM must evaluate the string concatenation and execute `.toDetailedString()` before calling `log.debug()`, wasting CPU cycles and generating garbage collection pressure.
- **The Right Way**: Use parameterized logging (SLF4J placeholders):
  ```java
  // GOOD: No string formatting occurs if DEBUG is disabled
  log.debug("Processing request payload: {}", expensiveObject);
  ```

### Pitfall 2: Using `System.out.println()` Instead of Logger
- **The Mistake**: Using `System.out.println("Processing started")`.
- **Why it happens in Spring**: Developers coming from introductory Java tutorials use `System.out`. In Spring Boot, `System.out` is synchronous, unbuffered, lacks timestamping, cannot be routed to files or cloud logging collectors, and ignores log level controls.
- **The Right Way**: Always inject and use an SLF4J logger:
  ```java
  import org.slf4j.Logger;
  import org.slf4j.LoggerFactory;

  public class ChatService {
      private static final Logger log = LoggerFactory.getLogger(ChatService.class);
      
      public void execute() {
          log.info("Processing started");
      }
  }
  ```

### Pitfall 3: Placing `logback.xml` in `src/main/resources`
- **The Mistake**: Naming the configuration file `logback.xml`.
- **Why it happens in Spring**: Standard Logback documentation refers to `logback.xml`. However, standard Logback does not know about Spring profiles (`<springProfile>`) or Spring environment properties (`<springProperty>`). When placed on the classpath, standard Logback starts before Spring Boot, throwing XML parsing errors for Spring tags.
- **The Right Way**: Always name it `logback-spring.xml`.

### Pitfall 4: Relying on Synchronous File Appenders Under Heavy AI Load
- **The Mistake**: Writing directly to file appenders synchronously during AI completions.
- **Why it happens in Spring**: AI completions already have high latency (e.g., 500ms - 3000ms). If file logging is synchronous and disk I/O blocks (e.g. on network-attached storage or heavy VM disk contention), thread pool exhaustion can quickly cause incoming HTTP requests to time out.
- **The Right Way**: Always wrap file appenders with `ch.qos.logback.classic.AsyncAppender` in production, as demonstrated in this project's [`logback-spring.xml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/main/resources/logback-spring.xml).
