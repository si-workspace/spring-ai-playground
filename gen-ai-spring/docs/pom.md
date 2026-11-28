# Project Object Model & Build Architecture (`pom.xml`)

> **Target Audience**: Developers new to Spring Boot committed to mastering framework internals and production-grade build practices.  
> **Source Configuration**: [`pom.xml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/pom.xml)  
> **Application Entrypoint**: [`GenAiSpringApplication.java`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/main/java/dev/genai/spring/GenAiSpringApplication.java)  
> **Application Properties**: [`application.yaml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/main/resources/application.yaml)  
> **Supplemental Notes**: [`HELP.md`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/HELP.md)

---

## 1. Overview & Responsibilities

In an Apache Maven project, the Project Object Model (`pom.xml`) is the declarative foundation that defines dependency hierarchies, plugins, compiler targets, and packaging mechanics. In this application, [`pom.xml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/pom.xml) orchestrates a modern Java 25 microservice integrating Spring Boot 4.2.0 and Spring AI 2.1.0.

```
┌─────────────────────────────────────────────────────────────────┐
│               Project Descriptor: pom.xml                       │
├────────────────────────────────┬────────────────────────────────┤
│      Parent Inheritance        │     Dependency Management      │
│  spring-boot-starter-parent    │         spring-ai-bom          │
│            v4.2.0              │            v2.1.0              │
├────────────────────────────────┼────────────────────────────────┤
│      Active Dependencies       │         Build Plugins          │
│  • spring-boot-starter-webmvc  │   spring-boot-maven-plugin     │
│  • spring-ai-starter-model-    │   (Repackage & Buildpack OCI)  │
│    openai                      │                                │
│  • spring-boot-starter-webmvc- │                                │
│    test (scope: test)          │                                │
└────────────────────────────────┴────────────────────────────────┘
```

### Core Responsibilities in this Application
1. **Curated Dependency Tree & BOM Resolution**: Imports verified version sets for hundreds of third-party libraries through `spring-boot-starter-parent` and `spring-ai-bom`, eliminating manual dependency version conflicts ("JAR Hell").
2. **Next-Generation JVM Target**: Enforces modern language features and modern bytecode compilation targeting `<java.version>25</java.version>`.
3. **Opinionated Starter Bundling**: Employs Spring Boot "Starters" (`spring-boot-starter-webmvc`, `spring-ai-starter-model-openai`) to pull cohesive transitive dependencies without declaring individual HTTP servers, serialization engines, or client connectors.
4. **Executable Fat JAR Packaging**: Configures `spring-boot-maven-plugin` to package compiled application code, libraries, and custom classloader mechanisms into an autonomous runnable archive (`jar:jar` followed by `spring-boot:repackage`).
5. **Parent Metadata Isolation**: Overrides parent metadata tags (`<name/>`, `<description/>`, `<licenses>`, `<developers>`, `<scm>`) to isolate this project from upstream Spring team metadata (as detailed in [`HELP.md`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/HELP.md)).

### How it Integrates with the Spring Boot Ecosystem
Spring Boot is designed around convention over configuration, and its build plugins extend Maven's standard build phases:
- **`spring-boot-starter-parent`**: Serves as the base parent POM. It provides sensible plugin defaults (such as UTF-8 source encoding, resource filtering on `application.yaml`, and Java compiler flags) and imports `spring-boot-dependencies`.
- **`spring-ai-bom`**: Integrated via `<dependencyManagement>` using Maven's `import` scope. This allows Spring AI starters (such as `spring-ai-starter-model-openai`) to automatically align with tested, compatible versions without hardcoding version numbers inside `<dependencies>`.
- **`spring-boot-maven-plugin`**: Replaces standard Maven archive creation with an executable archive containing nested JARs, an isolated classloader (`LaunchedURLClassLoader`), and application metadata.

> [!IMPORTANT]
> **Parent Metadata Override Quirk**  
> Because Maven inherits all XML elements from `<parent>`, projects inheriting from `spring-boot-starter-parent` unintentionally inherit the Spring Framework development team's license, developer list, and SCM coordinates. To prevent these upstream values from polluting project metadata or published artifacts, [`pom.xml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/pom.xml#L14-L28) explicitly supplies empty `<licenses>`, `<developers>`, and `<scm>` override blocks.

---

## 2. Spring Lifecycle & Core Mechanics

Understanding [`pom.xml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/pom.xml) requires examining how Maven's build phases interact with Spring Boot's packaging mechanics and classloading runtime.

### Dependency Resolution & BOM Mechanics
When Maven parses [`pom.xml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/pom.xml), it processes dependencies in two distinct layers:
1. **`<dependencyManagement>` (The Recipe Book)**: Defines version numbers, exclusions, and transitive rules without actually adding dependencies to the compilation classpath. By importing `spring-ai-bom`, Maven learns that any reference to `org.springframework.ai:spring-ai-starter-model-openai` must resolve to version `2.1.0`.
2. **`<dependencies>` (The Actual Ingredients)**: Adds artifacts to the project's compilation, runtime, or testing classpath. Notice that [`pom.xml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/pom.xml#L33-L47) omits `<version>` tags for its dependencies; Maven retrieves them from the parent POM or imported BOMs.

```
pom.xml
 │
 ├── inherits from ──> spring-boot-starter-parent:4.2.0
 │                          └── imports ──> spring-boot-dependencies:4.2.0
 │                                               ├── spring-boot-starter-webmvc
 │                                               ├── tomcat, jackson, slf4j, logback
 │                                               └── spring-boot-starter-webmvc-test
 │
 └── imports via <dependencyManagement> ──> spring-ai-bom:2.1.0
                                                ├── spring-ai-core
                                                └── spring-ai-starter-model-openai
```

### The Spring Boot Fat JAR Architecture
Standard Java JAR files cannot execute if they contain nested JAR dependencies (the standard JVM system classloader expects flat directory structures or top-level `.class` files). Spring Boot solves this via `spring-boot-maven-plugin`:

1. **Standard `maven-jar-plugin` Phase**: Compiles [`src/main/java`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/main/java/dev/genai/spring/GenAiSpringApplication.java) and packages classes into a regular library archive.
2. **Spring Boot Repackage Goal**: Re-intercepts the generated artifact and restructures it into a self-contained executable archive:

```
gen-ai-spring-0.0.1-SNAPSHOT.jar
├── META-INF/
│   └── MANIFEST.MF
│         Main-Class: org.springframework.boot.loader.launch.JarLauncher
│         Start-Class: dev.genai.spring.GenAiSpringApplication
│         Spring-Boot-Version: 4.2.0
│         Spring-Boot-Classes: BOOT-INF/classes/
│         Spring-Boot-Lib: BOOT-INF/lib/
│         Spring-Boot-Classpath-Index: BOOT-INF/classpath.idx
├── BOOT-INF/
│   ├── classes/
│   │   ├── dev/genai/spring/GenAiSpringApplication.class
│   │   ├── application.yaml
│   │   └── logback-spring.xml
│   └── lib/
│       ├── spring-boot-4.2.0.jar
│       ├── spring-ai-openai-2.1.0.jar
│       ├── jackson-databind-2.x.jar
│       └── ... (all transitive runtime dependencies)
└── org/springframework/boot/loader/
    ├── launch/JarLauncher.class
    ├── archive/Archive.class
    └── net/protocol/jar/Handler.class
```

3. **Runtime Execution**: When `java -jar gen-ai-spring-0.0.1-SNAPSHOT.jar` is invoked:
   - The JVM reads `Main-Class` from `MANIFEST.MF` and invokes `JarLauncher`.
   - `JarLauncher` builds an isolated `LaunchedURLClassLoader` that understands nested JAR paths inside `BOOT-INF/lib/`.
   - `JarLauncher` locates `Start-Class` (`dev.genai.spring.GenAiSpringApplication`) and invokes its `main(args)` method with the fully configured classpath.

```mermaid
flowchart TD
    A["Developer runs: mvn clean package"] --> B["Phase: validate<br/>Parse pom.xml & validate XML schema"]
    B --> C["Phase: initialize<br/>Inherit spring-boot-starter-parent & Import spring-ai-bom"]
    C --> D["Phase: compile<br/>Compile src/main/java using Java 25 compiler"]
    D --> E["Phase: test<br/>Surefire executes tests with spring-boot-starter-webmvc-test"]
    E --> F["Phase: package (maven-jar-plugin)<br/>Create basic JAR with compiled .class files"]
    F --> G["Goal: spring-boot:repackage<br/>Transform into Fat JAR"]
    G --> H["Move application classes to BOOT-INF/classes/"]
    H --> I["Bundle transitive dependencies into BOOT-INF/lib/"]
    I --> J["Embed Spring Boot JarLauncher at archive root"]
    J --> K["Write MANIFEST.MF with Main-Class & Start-Class"]
    K --> L["Executable Fat JAR Ready: target/gen-ai-spring-0.0.1-SNAPSHOT.jar"]
```

---

## 3. Multi-Environment Maintenance & Configuration

Modern applications require deterministic builds across developer workstations, automated CI/CD pipelines, and cloud container runtimes.

### Dependency Scope Separation
Dependencies declared in [`pom.xml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/pom.xml) must be isolated by scope to prevent test harnesses from polluting production archives:

| Artifact | Scope | Embedded in `BOOT-INF/lib/`? | Purpose |
| :--- | :--- | :--- | :--- |
| `spring-boot-starter-webmvc` | `compile` (default) | Yes | Core HTTP API framework, embedded Tomcat, Jackson. |
| `spring-ai-starter-model-openai` | `compile` (default) | Yes | OpenAI API client, ChatClient auto-configuration. |
| `spring-boot-starter-webmvc-test` | `test` | **No** (Excluded) | JUnit 5, AssertJ, Mockito, MockMvc for unit/integration testing. |

### Build Profiles (`<profiles>`)
To support environment-specific build configurations without altering source files, Maven profiles can be added to [`pom.xml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/pom.xml):

```xml
<profiles>
    <!-- Local Development: Skip heavy verification for rapid feedback -->
    <profile>
        <id>dev</id>
        <activation>
            <activeByDefault>true</activeByDefault>
        </activation>
        <properties>
            <skipTests>false</skipTests>
        </properties>
    </profile>

    <!-- Production / CI: Strict verification and AOT preparation -->
    <profile>
        <id>prod</id>
        <build>
            <plugins>
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <configuration>
                        <compilerArgs>
                            <arg>-parameters</arg>
                            <arg>-Xlint:all</arg>
                        </compilerArgs>
                    </configuration>
                </plugin>
            </plugins>
        </build>
    </profile>
</profiles>
```

Execute a specific profile via the command line:
```bash
./mvnw clean package -Pprod
```

### OCI Container Image Generation (`spring-boot:build-image`)
Rather than writing and maintaining a manual `Dockerfile`, `spring-boot-maven-plugin` directly integrates with [Cloud Native Buildpacks (Paketo)](https://buildpacks.io/) to generate production-ready OCI container images with optimized layered JAR caching:

```bash
# Generate production Docker container image directly from pom.xml
./mvnw spring-boot:build-image -Dspring-boot.build-image.imageName=gen-ai-spring:0.0.1
```

Benefits of Buildpack compilation:
- **Layered Caching**: Splits dependencies (`BOOT-INF/lib/`), Spring Boot loader, and application classes into separate Docker layers so dependency updates don't invalidate application code cache.
- **Rootless Security**: Runs containerized processes under an unprivileged user by default.
- **Automated JVM Optimization**: Calculates container memory limits, thread stack sizes, and garbage collector parameters automatically.

### Java 25 Compiler Alignment
This project specifies `<java.version>25</java.version>`. To compile with preview features or specific release flags, configure `maven-compiler-plugin`:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <configuration>
        <release>25</release>
        <compilerArgs>
            <!-- Add modern compiler flags if needed -->
            <arg>-parameters</arg>
        </compilerArgs>
    </configuration>
</plugin>
```

---

## 4. Debugging & Troubleshooting Guide

When build failures, version conflicts, or classloading collisions occur, utilize these diagnostic tools and commands.

### Maven Diagnostic Command-Line Flags

```bash
# 1. Full Debug Trace: Displays plugin executions, property resolution, and classpath calculations
./mvnw clean package -X

# 2. Detailed Exception Stack Traces: Prints exact stack traces for failed Mojo execution
./mvnw test -e

# 3. Force Remote Update: Forces Maven to check remote repositories for updated releases/metadata
./mvnw clean package -U

# 4. Offline Build: Prevents network calls and runs exclusively against ~/.m2/repository
./mvnw package -o
```

### Dependency Tree & Classpath Inspection
To inspect how transitive dependencies and versions are resolved:

```bash
# Print complete dependency tree showing transitives and parent BOM resolutions
./mvnw dependency:tree

# Filter the dependency tree to find where a specific library originates
./mvnw dependency:tree -Dincludes=org.springframework.ai:*

# Identify unused declared dependencies or used undeclared dependencies
./mvnw dependency:analyze
```

### Strategic Breakpoint Locations
When debugging custom build logic or application startup issues rooted in packaging:
1. **`org.springframework.boot.loader.launch.JarLauncher` (`launch(String[] args)`)**: Inspects how nested JAR URLs are detected inside the Fat JAR.
2. **`org.springframework.boot.loader.launch.LaunchedURLClassLoader` (`loadClass(String name)`)**: Breakpoint here if a class fails to load in `jar` mode but works in IDE.
3. **`org.springframework.boot.SpringApplication` (`run(Class<?>[] primarySources, String[] args)`)**: Breakpoint at early startup to verify loaded classpath URLs.

### Troubleshooting Table

| Error / Symptom | Root Cause | Resolution |
| :--- | :--- | :--- |
| `java.lang.UnsupportedClassVersionError: ... has been compiled by a more recent version of the Java Runtime` | System `JAVA_HOME` is pointing to an older JDK (e.g. JDK 17 or 21) while [`pom.xml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/pom.xml#L30) specifies Java 25. | Verify installed JDK via `java -version`. Set `export JAVA_HOME=/path/to/jdk-25` and ensure Maven uses JDK 25. |
| `no main manifest attribute, in target/gen-ai-spring.jar` | `spring-boot-maven-plugin` did not execute its `repackage` goal, leaving a standard flat JAR without `JarLauncher`. | Verify that `spring-boot-maven-plugin` is listed in `<build><plugins>` in [`pom.xml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/pom.xml#L60-L67). When inheriting `spring-boot-starter-parent`, execution bindings are automatic. |
| `Could not resolve dependencies ... Failure to find org.springframework.ai:spring-ai-starter-model-openai` | Missing or mismatched BOM import in `<dependencyManagement>`. | Ensure `spring-ai-bom` is declared with `<type>pom</type>` and `<scope>import</scope>` inside `<dependencyManagement>`. |
| `NoSuchMethodError` or `ClassNotFoundException` at runtime | Conflicting versions of a transitive library pulled by multiple dependencies (Classpath conflict / JAR Hell). | Run `./mvnw dependency:tree -Dverbose` to find duplicate versions. Exclude conflicting transitive artifacts via `<exclusions>` or override property keys. |
| Metadata shows Spring team license and authors in generated site/POM | Maven parent inheritance pulls upstream POM metadata from `spring-boot-starter-parent`. | Retain empty override tags (`<licenses>`, `<developers>`, `<scm>`) as configured in [`pom.xml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/pom.xml#L17-L28). |

---

## 5. Linear Step-by-Step Execution Walkthrough

The following step-by-step walkthrough details what occurs chronologically from the moment a developer or CI runner issues `./mvnw clean package` until the application boots in production via `java -jar`.

### Chronological Build-to-Runtime Lifecycle

#### Phase 1: POM Parsing & Dependency Resolution
- **Step 1**: The Maven engine initializes and parses [`pom.xml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/pom.xml).
- **Step 2**: Maven locates `spring-boot-starter-parent:4.2.0` in the local repository `~/.m2/repository` (or downloads it from Maven Central).
- **Step 3**: Maven imports `spring-ai-bom:2.1.0` into `<dependencyManagement>`, building the complete version mediation table.
- **Step 4**: Maven constructs the dependency graph for `spring-boot-starter-webmvc`, `spring-ai-starter-model-openai`, and `spring-boot-starter-webmvc-test`.

#### Phase 2: Compilation & Verification
- **Step 5**: `maven-compiler-plugin` compiles Java source files under [`src/main/java`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/main/java) into `target/classes` targeting Java 25 bytecode.
- **Step 6**: `maven-resources-plugin` copies configuration files ([`application.yaml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/main/resources/application.yaml), [`logback-spring.xml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/main/resources/logback-spring.xml)) into `target/classes`.
- **Step 7**: `maven-surefire-plugin` executes tests under [`src/test/java`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/test/java/dev/genai/spring/GenAiSpringApplicationTests.java) using test-scoped dependencies.

#### Phase 3: Packaging & Spring Boot Repackaging
- **Step 8**: `maven-jar-plugin` builds the standard lightweight JAR archive (`target/gen-ai-spring-0.0.1-SNAPSHOT.jar`).
- **Step 9**: `spring-boot-maven-plugin:repackage` intercepts:
  - Renames the raw classes JAR to `target/gen-ai-spring-0.0.1-SNAPSHOT.jar.original`.
  - Creates the new Fat JAR archive layout (`BOOT-INF/classes` and `BOOT-INF/lib`).
  - Bundles all compile/runtime JARs into `BOOT-INF/lib/`.
  - Injects `org.springframework.boot.loader` launcher classes into the archive root.
  - Generates `META-INF/MANIFEST.MF` designating `org.springframework.boot.loader.launch.JarLauncher` as `Main-Class` and `dev.genai.spring.GenAiSpringApplication` as `Start-Class`.

#### Phase 4: Runtime Bootstrap
- **Step 10**: The user runs `java -jar target/gen-ai-spring-0.0.1-SNAPSHOT.jar`.
- **Step 11**: JVM invokes `JarLauncher.main()`.
- **Step 12**: `JarLauncher` creates `LaunchedURLClassLoader`, exposing all nested JARs in `BOOT-INF/lib/` to the class search path.
- **Step 13**: `JarLauncher` reflects over `Start-Class` and invokes [`GenAiSpringApplication.main(args)`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/main/java/dev/genai/spring/GenAiSpringApplication.java#L9).

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer / CI Runner
    participant Maven as Maven Core Engine
    participant Compiler as Maven Compiler Plugin (Java 25)
    participant Surefire as Maven Surefire Plugin
    participant BootPlugin as Spring Boot Maven Plugin
    participant JVM as Target JVM Runtime
    participant Launcher as Spring Boot JarLauncher
    participant App as GenAiSpringApplication

    Dev->>Maven: ./mvnw clean package
    Maven->>Maven: Parse pom.xml, import spring-ai-bom & parent POM
    Maven->>Maven: Resolve dependencies (WebMVC, OpenAI, Test)
    Maven->>Compiler: Compile src/main/java (release=25)
    Compiler-->>Maven: Classes written to target/classes
    Maven->>Surefire: Run GenAiSpringApplicationTests
    Surefire-->>Maven: Tests Passed
    Maven->>BootPlugin: Execute repackage goal
    BootPlugin->>BootPlugin: Package BOOT-INF/classes and BOOT-INF/lib
    BootPlugin->>BootPlugin: Embed JarLauncher & create MANIFEST.MF
    BootPlugin-->>Dev: Fat JAR ready: gen-ai-spring-0.0.1-SNAPSHOT.jar

    Dev->>JVM: java -jar gen-ai-spring-0.0.1-SNAPSHOT.jar
    JVM->>Launcher: Invoke JarLauncher.main() (from Main-Class)
    Launcher->>Launcher: Initialize LaunchedURLClassLoader with BOOT-INF/lib
    Launcher->>App: Invoke GenAiSpringApplication.main() (Start-Class)
    App-->>Dev: Spring Boot Application Started & Listening
```

---

## 6. FAQ & Common Beginner Pitfalls

### 1. Why shouldn't I specify `<version>` inside `<dependency>` tags?
**Pitfall**: Explicitly adding `<version>4.2.0</version>` or `<version>2.1.0</version>` to dependencies.  
**Why it occurs**: Developers accustomed to basic Maven projects assume every dependency requires an explicit version.  
**The idiomatic fix**: Let `spring-boot-starter-parent` and `spring-ai-bom` manage the versions. Explicit versions override the curated BOM, reintroducing version incompatibilities across transitive libraries. Only specify `<version>` when using a custom third-party library not covered by any imported BOM.

### 2. What is the difference between `<dependencyManagement>` and `<dependencies>`?
**Pitfall**: Placing an artifact inside `<dependencyManagement>` and wondering why its classes cannot be imported in Java code.  
**Why it occurs**: `<dependencyManagement>` acts purely as a version lookup table (dictionary). It does not add artifacts to the compilation classpath.  
**The idiomatic fix**: Import the BOM in `<dependencyManagement>` (as done with `spring-ai-bom` in [`pom.xml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/pom.xml#L48-L58)), and then declare the specific artifact you need inside `<dependencies>` without a version tag.

### 3. Why does `java -jar` fail with `no main manifest attribute` if `spring-boot-maven-plugin` is missing?
**Pitfall**: Omitting `spring-boot-maven-plugin` from `<build><plugins>` and trying to run the generated JAR.  
**Why it occurs**: Standard Maven packaging (`jar:jar`) creates a thin library JAR without an executable `Main-Class` manifest header and without nested dependency libraries.  
**The idiomatic fix**: Always include `spring-boot-maven-plugin` in [`pom.xml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/pom.xml#L60-L67). It hooks into Maven's `package` phase to produce an executable Fat JAR.

### 4. What are Spring Boot Starters and why not import individual libraries?
**Pitfall**: Declaring individual dependencies like `spring-web`, `spring-webmvc`, `tomcat-embed-core`, `jackson-databind` separately instead of `spring-boot-starter-webmvc`.  
**Why it occurs**: Habit from legacy Spring Framework 4/5 setups.  
**The idiomatic fix**: Use Starters. A Spring Boot Starter is an aggregation POM containing a curated set of dependencies tested to work seamlessly together with automatic configuration.

### 5. Why are there empty `<licenses>`, `<developers>`, and `<scm>` tags in `pom.xml`?
**Pitfall**: Deleting the empty tags and noticing upstream Spring Framework project metadata in build reports.  
**Why it occurs**: Maven inherits all non-overridden XML blocks from `<parent>`. By default, your project would claim to be authored by the Spring Boot core team and licensed under Apache 2.0.  
**The idiomatic fix**: Keep the empty override tags as established in [`pom.xml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/pom.xml#L14-L28) unless you intend to populate them with your organization's own licensing and repository details.

### 6. Why does my build fail with Java 25 compiler errors?
**Pitfall**: Running `./mvnw clean package` on a machine with JDK 17 or JDK 21 installed.  
**Why it occurs**: [`pom.xml`](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/pom.xml#L30) sets `<java.version>25</java.version>`. Maven's compiler enforces that the active JDK can target version 25.  
**The idiomatic fix**: Ensure a compatible Java 25 JDK is installed and configured in your shell's `JAVA_HOME` environment variable before invoking Maven.
