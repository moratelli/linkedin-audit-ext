<!--
    Sync Impact Report:

    - Version change: N/A -> 1.0.0
    - New Principles Added:
        - I. Uncompromising Code Quality
        - II. Comprehensive and Rigorous Testing
        - III. Consistent and High-Quality User Experience
        - IV. Performance as a Core Requirement
        - V. Pragmatic and Clean Architecture
    - Templates requiring updates:
        - [x] .specify/templates/plan-template.md
        - [x] .specify/templates/spec-template.md
        - [x] .specify/templates/tasks-template.md
-->
# linkedin-audit-ext Constitution

## Core Principles

### I. Uncompromising Code Quality
All code must adhere to the strictest industry standards to ensure it is robust, maintainable, and secure. "Hacky" or clever-but-unclear solutions are strictly forbidden.
- **Static Analysis:** Linting and static analysis rules must be strictly enforced via automated tooling.
- **TypeScript Strict Mode:** The entire codebase must compile cleanly with TypeScript's `strict` mode enabled.
- **Clarity over Brevity:** Code should be written for human readability and long-term maintenance.

### II. Comprehensive and Rigorous Testing
Testing is a non-negotiable, integral part of the development lifecycle to ensure reliability and prevent regressions.
- **Test-Driven Development (TDD):** New features and bug fixes should be accompanied by comprehensive unit, integration, and/or end-to-end tests.
- **High Test Coverage:** Maintain a high level of test coverage, with active monitoring to prevent its decay.
- **Green Builds:** All tests must pass before any code is merged into the main branch.

### III. Consistent and High-Quality User Experience
The user experience must be consistent, intuitive, and professional across the entire application.
- **Design Patterns:** UI components and user interactions must adhere to established design patterns and a project-wide style guide.
- **UX Review:** All user-facing changes must be reviewed to ensure they maintain UX consistency and quality.

### IV. Performance as a Core Requirement
Application performance is a critical feature and must be treated as a primary requirement, not an afterthought.
- **Efficient Code:** All development must be done with performance considerations in mind, avoiding known bottlenecks.
- **Performance Budget:** Critical user journeys must have defined performance budgets (e.g., load time, response time), which are actively monitored.
- **No Regressions:** Performance regressions are considered bugs and must be addressed with high priority.

### V. Pragmatic and Clean Architecture
The architecture must be clean, maintainable, and scalable, balancing established principles with practical needs.
- **SOLID, DRY Principles:** Apply SOLID and Don't Repeat Yourself (DRY) principles to build decoupled, reusable, and robust components.
- **KISS Principle:** Avoid unnecessary layers of abstraction or complexity. Favor simplicity and clarity (Keep It Simple, Stupid).
- **Proactive Refactoring:** "Code smells" or overly complex modules must be proactively and continuously refactored to improve the codebase health.

## Governance
This Constitution is the ultimate authority on development standards and practices for this project. It supersedes all other guidelines.
- **Compliance by Default:** All contributions and code reviews must verify full compliance with these principles.
- **Justified Deviations:** Any deviation must be explicitly justified, documented, and approved by the project lead(s) before being merged.

**Version**: 1.0.0 | **Ratified**: 2025-12-04 | **Last Amended**: 2025-12-04