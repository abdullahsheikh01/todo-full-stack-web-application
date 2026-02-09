<!--
Sync Impact Report
==================
Version change: 0.0.0 → 1.0.0 (MAJOR - initial constitution)
Modified principles: N/A (new document)
Added sections:
  - Core Principles (8 principles)
  - Security & Authentication Requirements
  - Development Workflow
  - Governance
Removed sections: N/A
Templates requiring updates:
  - .specify/templates/plan-template.md: ✅ compatible (Constitution Check section exists)
  - .specify/templates/spec-template.md: ✅ compatible (requirements format supports constraints)
  - .specify/templates/tasks-template.md: ✅ compatible (web app structure documented)
Follow-up TODOs: None
-->

# Todo Full-Stack Web Application Constitution

## Core Principles

### I. Full-Stack Separation

The system MUST be built as a full-stack web application with clearly separated
frontend and backend codebases. The frontend and backend MUST be independently
deployable and maintainable. No shared runtime code between frontend and backend;
shared contracts (types, schemas) are permitted only as static artifacts.

### II. React Frontend

The frontend MUST be implemented using a modern React-based framework (e.g.,
Next.js, Vite + React, Create React App). Component-based architecture is
mandatory. State management MUST use React-native patterns (Context, hooks) or
established libraries (Redux, Zustand). TypeScript is strongly recommended for
type safety.

### III. Python Backend

The backend MUST be implemented using a Python-based API framework (e.g.,
FastAPI, Flask, Django REST Framework). The framework selection MUST support
async operations for scalability. All API code MUST follow PEP 8 style guidelines
and include type hints.

### IV. PostgreSQL Storage

The system MUST use a PostgreSQL-compatible cloud database for persistent storage
(e.g., PostgreSQL, CockroachDB, Supabase, Neon). All database interactions MUST
use parameterized queries or an ORM to prevent SQL injection. Schema migrations
MUST be version-controlled and reversible.

### V. JWT Authentication

The system MUST use JWT (JSON Web Token) based authentication for securing API
access. Tokens MUST have appropriate expiration times. Refresh token rotation
SHOULD be implemented for long-lived sessions. All protected backend routes MUST
require a valid JWT. Token validation MUST occur on every protected request.

### VI. User Data Isolation

All task data MUST be strictly scoped to the authenticated user. No shared global
task lists are permitted. Every task record MUST be associated with a user
identity (user_id foreign key). Database queries for task data MUST always
include user scope filtering. Users MUST only be able to access and modify their
own data—unauthorized access attempts MUST be rejected with 403 Forbidden.

### VII. RESTful API Design

The backend MUST expose a RESTful API following standard HTTP semantics. Resource
naming MUST use plural nouns (e.g., /tasks, /users). HTTP methods MUST be used
correctly: GET (read), POST (create), PUT/PATCH (update), DELETE (remove). All
responses MUST use appropriate HTTP status codes. The frontend MUST never directly
access the database—all data operations flow through the API.

### VIII. Modular Architecture

The system MUST be modular and maintainable. Clear separation of concerns MUST be
maintained: presentation (frontend), business logic (backend services), and data
access (repositories/ORM). Each module MUST have a single, well-defined
responsibility. Dependencies between modules MUST be explicit and minimal.

## Security & Authentication Requirements

- All API endpoints handling sensitive data MUST use HTTPS in production
- Passwords MUST be hashed using bcrypt or Argon2 before storage
- JWT secrets MUST be stored in environment variables, never in code
- CORS MUST be configured to allow only authorized frontend origins
- Rate limiting SHOULD be implemented on authentication endpoints
- Failed authentication attempts MUST be logged for security monitoring
- SQL injection, XSS, and CSRF protections MUST be implemented
- Input validation MUST occur on both frontend and backend

## Development Workflow

### Quality Gates

- All code changes MUST pass linting (backend: ruff/black; frontend: ESLint)
- All code changes MUST pass type checking (backend: mypy; frontend: TypeScript)
- Unit tests MUST exist for business logic
- Integration tests MUST exist for API endpoints
- Code review is required before merging to main branch

### Testing Requirements

- Backend: pytest with coverage reporting
- Frontend: Jest/Vitest with React Testing Library
- API contract tests SHOULD validate request/response schemas
- Authentication flows MUST have dedicated test coverage

## Governance

This constitution supersedes all other development practices for the
todo-full-stack-web-application project. All pull requests and code reviews MUST
verify compliance with these principles.

### Amendment Process

1. Proposed changes MUST be documented with rationale
2. Changes require explicit approval from project maintainers
3. Breaking changes to principles require migration plan
4. All amendments MUST update the version and last-amended date

### Version Policy

- MAJOR: Backward-incompatible principle changes or removals
- MINOR: New principles added or existing principles expanded
- PATCH: Clarifications, wording improvements, typo fixes

### Compliance

- All specifications (spec.md) MUST reference applicable principles
- All implementation plans (plan.md) MUST include a Constitution Check
- Non-compliance MUST be explicitly justified and tracked

**Version**: 1.0.0 | **Ratified**: 2026-02-09 | **Last Amended**: 2026-02-09
