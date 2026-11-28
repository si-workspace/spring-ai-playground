---
name: document-spring-component
description: >-
  Create or update in-depth educational documentation for Spring Boot components, configurations,
  and architectural features inside the docs/ directory. Use this skill when asked to document
  any Spring Boot feature, service, configuration, or file in docs/, ensuring developers new to
  Spring Boot can master both framework internals and application-specific implementations.
---

# Document Spring Boot Component

Use this skill to produce consistent, high-impact, educational documentation for Spring Boot components, architectural layers, and configurations in `docs/`.

The target audience is developers who are new to Spring Boot but committed to mastering the framework. Documentation must bridge high-level architecture, low-level framework mechanics (bean lifecycles, auto-configuration, environment abstraction), and concrete application code.

---

## Standard Workflow

### 1. Codebase & Context Exploration
Before drafting any documentation:
1. Locate the source code, configurations, and properties associated with the component (e.g., classes in `src/main/java`, configs in `src/main/resources`, dependencies in `pom.xml`).
2. Identify how Spring Boot discovers and configures this component (e.g., `@SpringBootApplication`, `@Configuration`, `META-INF/spring/`, `logback-spring.xml`, `@ConditionalOnClass`, `@Value`, `@ConfigurationProperties`).
3. Determine environmental variations (e.g., `dev`, `prod`, `test` profiles).
4. Identify how to observe and debug it (loggers, MDC keys, actuator endpoints, exception types).

### 2. Follow the Required Document Structure
Every document created or updated in `docs/` must contain the following 6 standardized sections:

```markdown
# [Component/Feature Name]

## 1. Overview & Responsibilities
- What is this component and why does it exist in the application?
- Core responsibilities and boundaries.
- How it integrates into the broader Spring / Spring Boot ecosystem (e.g., Spring WebMVC, Spring AI, Logging System, Spring Data).

## 2. Spring Lifecycle & Core Mechanics
- How Spring Boot initializes, configures, and manages this component across its lifecycle.
- Framework internals (e.g., `ApplicationContext`, BeanPostProcessor, Environment post-processors, phase of startup).
- Visual lifecycle representation using a Mermaid diagram (`flowchart TD` or `stateDiagram-v2`).

## 3. Multi-Environment Maintenance & Configuration
- How behavior differs across environments (e.g., `dev`, `prod`, `test`).
- Profile management (`@Profile`, `<springProfile>`, `application-{profile}.yaml`).
- Environment variable overrides, cloud deployment tips, and tuning parameters.

## 4. Debugging & Troubleshooting Guide
- Log levels to enable for granular diagnostics (e.g., `DEBUG`/`TRACE` on specific packages).
- Essential MDC variables, metrics, or health indicators.
- Key breakpoint locations in Spring Framework or application code.
- Common failure modes, error messages, and their resolutions.

## 5. Linear Step-by-Step Execution Walkthrough
- End-to-end execution flow inside this application from trigger to completion.
- Chronological, step-by-step breakdown (Step 1, Step 2, ...).
- Mermaid sequence diagram (`sequenceDiagram`) tracing the flow between caller, Spring framework classes, and downstream services.

## 6. FAQ & Common Beginner Pitfalls
- Frequent mistakes made by developers new to Spring Boot (e.g., naming conventions, missing annotations, classpath ordering, blocking calls, lazy vs eager loading).
- Explanations of *why* the pitfall occurs and the recommended idiomatic fix.
```

### 3. Standards & Guidelines
- **Educational & Authoritative Tone**: Explain *why* Spring Boot works the way it does under the hood, not just *what* the syntax is.
- **Code References**: Reference actual codebase files with absolute markdown links `[filename](file:///...)` and line numbers where appropriate.
- **Valid Mermaid Syntax**: Quote node labels with special characters or parentheses (e.g., `id["Label (Details)"]`), and verify syntax rendering.
- **Template Reference**: See [template.md](./resources/template.md) for a ready-to-use markdown skeleton.
