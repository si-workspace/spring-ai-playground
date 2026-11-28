# Documentation Guidelines for `docs/`

> **Scope**: All documentation files inside this directory (`docs/`).  
> **Target Audience**: Developers who are new to Spring Boot and committed to mastering the framework.  
> **Trigger**: Whenever creating or updating any file within `docs/`.

---

## Mandate & Standard Format

Every document in this directory must be a deep educational guide that bridges Spring Boot internal mechanics with this application's concrete implementation.

When creating or modifying documentation here, you **must** adhere to the following 6-section structure:

### 1. Overview & Responsibilities
- Describe what the component or feature is and its exact responsibility inside this application.
- Explain how it integrates into the broader Spring / Spring Boot ecosystem (e.g., auto-configuration, Starter libraries, SPIs).
- Clarify where the boundary lies between framework-provided behavior and custom application logic.

### 2. Spring Lifecycle & Core Mechanics
- Explain in detail how Spring Boot discovers, initializes, manages, and disposes of the component.
- Cover internal mechanisms (e.g., `ApplicationContext`, BeanPostProcessor, Environment preparation, initialization callbacks).
- Include a Mermaid diagram (`flowchart TD` or `stateDiagram-v2`) showing the lifecycle phases. Always quote labels containing special characters or parentheses.

### 3. Multi-Environment Maintenance & Configuration
- Document how the component behaves and should be configured across environments (`dev`, `prod`, `test`).
- Show the relevant profiles (`application-{profile}.yaml`, `<springProfile>` tags, `@Profile`).
- List configuration properties, environment variable overrides, and operational maintenance tips.

### 4. Debugging & Troubleshooting Guide
- Specify diagnostic log levels (`DEBUG` or `TRACE` on relevant packages).
- Document essential MDC keys (e.g., correlation IDs like `traceId`, `spanId`).
- Highlight strategic breakpoint locations in application or Spring framework source code.
- Provide a troubleshooting table of common errors, root causes, and solutions.

### 5. Linear Step-by-Step Execution Walkthrough
- Walk through the end-to-end execution path chronologically when this component is active in this application.
- Provide a linear breakdown: Step 1, Step 2, Step 3...
- Include a Mermaid sequence diagram (`sequenceDiagram`) tracing the call flow between callers, Spring classes, and downstream services.

### 6. FAQ & Common Beginner Pitfalls
- Address frequent beginner mistakes when working with this Spring Boot feature (e.g., common misunderstandings about bean scopes, missing annotations, classpath ordering, blocking I/O, configuration hierarchy).
- Explain *why* Spring behaves this way and provide the recommended idiomatic fix.

---

## Writing Principles
1. **Explain the "Why", Not Just the "What"**: Do not simply restate code syntax. Teach the underlying Spring Boot mechanics (e.g., how the environment is prepared before bean creation, why Logback initializes before the application context).
2. **Repository Code References**: Use clickable markdown file links with `file://` URIs (e.g., `[logback-spring.xml](file:///home/saif/applications/spring-ai-playground/gen-ai-spring/src/main/resources/logback-spring.xml)`) to connect documentation directly to the codebase.
3. **Mermaid Diagram Quality**: Ensure all Mermaid diagrams have valid syntax, proper quoting, and clear annotations.
4. **Skill Template**: See `.agents/skills/document-spring-component/resources/template.md` for a starter template.
