---
id: 001
title: Create Todo App Constitution
stage: constitution
date: 2026-02-09
surface: agent
model: claude-opus-4-5-20251101
feature: none
branch: master
user: user
command: /sp.constitution
labels: ["constitution", "architecture", "full-stack", "jwt-auth"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
  - .specify/memory/constitution.md
tests:
---

## Prompt

Create a project constitution for **"todo-full-stack-web-application."**

This constitution defines the **mandatory architectural and development rules** that all specifications and generated code must follow.

## Architecture Rules
- The system must be built as a **full-stack web application** with a clearly separated frontend and backend.
- The frontend must be implemented using a **modern React-based framework**.
- The backend must be implemented using a **Python-based API framework**.
- The system must use a **PostgreSQL-compatible cloud database** for persistent storage.

## Authentication & Security Rules
- The system must use **JWT (JSON Web Token) based authentication**.
- All protected backend routes must require a **valid JWT**.
- Each user must only be able to access and modify **their own data**.
- Unauthorized or unauthenticated requests must be rejected.

## Data Ownership Rules
- All task data must be **strictly scoped to the authenticated user**.
- No shared global task lists are allowed.
- Every task record must be associated with a user identity.

## API Design Rules
- The backend must expose a **RESTful API**.
- All task operations must be performed through authenticated API endpoints.
- The frontend must never directly access the database.

## Quality Rules
- The system must be modular and maintainable.
- Clear separation of concerns must be maintained between frontend and backend.

## Response snapshot

Created constitution v1.0.0 for todo-full-stack-web-application with 8 core principles:
1. Full-Stack Separation - Independent frontend/backend
2. React Frontend - Modern React-based framework mandatory
3. Python Backend - Python API framework with async support
4. PostgreSQL Storage - PostgreSQL-compatible database required
5. JWT Authentication - Token-based auth on all protected routes
6. User Data Isolation - Strict per-user data scoping
7. RESTful API Design - Standard HTTP semantics enforced
8. Modular Architecture - Separation of concerns mandatory

Also includes Security & Authentication Requirements, Development Workflow quality gates, and Governance sections with amendment process and versioning policy.

## Outcome

- Impact: Established foundational architectural constraints for the project
- Tests: N/A (governance document)
- Files: .specify/memory/constitution.md created
- Next prompts: /sp.specify to create feature specifications, /sp.plan to create implementation plans
- Reflection: Successfully translated user requirements into 8 testable architectural principles

## Evaluation notes (flywheel)

- Failure modes observed: None
- Graders run and results (PASS/FAIL): N/A
- Prompt variant (if applicable): standard /sp.constitution
- Next experiment (smallest change to try): N/A
