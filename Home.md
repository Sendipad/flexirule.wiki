# FlexiRule

**FlexiRule** is an advanced graph-based rule and orchestration engine for **Frappe/ERPNext**. It allows users to visually design and manage complex business logic—such as validations, deduplication, data enrichment, and process automation—without relying on scattered Python hooks.

The engine executes rules securely with built-in observability, making it ideal for enterprise-grade customizations in ERPNext environments.

- **Repository**: [github.com/Sendipad/flexirule](https://github.com/Sendipad/flexirule)
- **License**: AGPL-3.0
- **Status**: Actively in development (last update: December 17, 2025)
- **Topics**: frappe, erpnext, rules-engine, process-automation

## Why FlexiRule?

Traditional ERPNext customizations often scatter business logic across Python hooks, leading to:
- Difficult auditing and debugging
- Hard-to-maintain code
- Risks during upgrades and deployments

FlexiRule centralizes logic into a **declarative, visual, and versionable system**, improving standardization, maintainability, and collaboration.

It evolves from prior projects: UPH → Business Rule Hub → Bolton → FlexiRule.

## Key Features

- **Graph-Based Logic Flows** — Build rules as nodes (Conditions, Processes, Loops, Decisions, etc.) with branching based on outcomes.
- **Reusable Process Methods** — Pre-built and extensible methods for common tasks like validation, deduplication (exact/fuzzy with blocking for large datasets), enrichment, notifications, and blocking actions.
- **Visual Rule Builder** — Drag-and-drop interface for designing graphs and configuring actions.
- **Robust Execution Engine**:
  - Sandboxed evaluation of conditions
  - Retries with exponential backoff
  - Timeout protection
  - Automatic cycle detection
- **Role-Based Controls** — Execute or skip rules based on user roles.
- **Monitoring & Observability** — Detailed logs, error tracking, execution paths, and performance statistics.
- **Async Support** — Non-blocking execution for long-running rules.

## Core Concepts

1. **Rule**  
   The entry point. Specifies the target DocType, trigger event (e.g., `before_save`, `validate`), optional filters/conditions, and linked actions.

2. **Rule Action**  
   Nodes in the graph. Each links to a Process Method, accepts inputs/configs, and defines transitions (e.g., success → next, fail → stop).

3. **Process Method**  
   Reusable Python functions with JSON schemas for dynamic UI forms. Methods are registered automatically and can be pure (no side effects) or mutating.

## Execution Flow Example

A typical rule might look like this:

```mermaid
graph LR
    Trigger[Rule Trigger] --> Action1[Validate Data]
    Action1 -->|Valid| Action2[Check Duplicates]
    Action1 -->|Invalid| Stop[Stop Execution]
    Action2 -->|Found| Action3[Block Save]
    Action2 -->|None| Action4[Enrich Data]
```

For visual inspiration of similar flowcharts in ERPNext ecosystems:<grok:render card_id="823abd" card_type="image_card" type="render_searched_image">
<argument name="image_id">0</argument>
<argument name="size">"LARGE"</argument>
</grok:render><grok:render card_id="43fad8" card_type="image_card" type="render_searched_image">
<argument name="image_id">1</argument>
<argument name="size">"LARGE"</argument>
</grok:render><grok:render card_id="fb1d2e" card_type="image_card" type="render_searched_image">
<argument name="image_id">2</argument>
<argument name="size">"LARGE"</argument>
</grok:render>

## Installation

```bash
# From your Frappe bench directory
bench get-app flexirule https://github.com/Sendipad/flexirule
bench --site your-site.local install-app flexirule
```

Restart your bench after installation.

## Extensibility & Safety

- Add custom Process Methods via decorators (restricted to allowed modules for security).
- JSON schemas ensure safe configuration.
- Execution sandbox with read-only proxies, restricted APIs, and protections against infinite loops or DoS.
- Backward compatibility prioritized post-v1.0.

## Contributing

Contributions are welcome! 
- Open issues for bugs/features.
- Submit pull requests following Frappe standards.
- See [CONTRIBUTING.md](https://github.com/Sendipad/flexirule/blob/develop/CONTRIBUTING.md) for details.

## Status & Roadmap

- API and data model are stabilizing.
- Focus on production readiness: testing, documentation, and more built-in methods.

FlexiRule aims to become the go-to solution for declarative business logic in Frappe/ERPNext ecosystems.

