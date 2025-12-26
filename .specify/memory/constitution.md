# Phase I Constitution
<!-- In-Memory Python Todo CLI Application -->

## Core Principles

### I. Mandatory Development Workflow
All work MUST follow this order:
1. Write specification (Spec-Kit Plus)
2. Generate implementation plan
3. Break plan into tasks
4. Implement using Claude Code only

Rationale: Spec-driven development ensures alignment, traceability, and quality through explicit checkpoints.

### II. Strict Scope
**Included:**
- In-memory task storage
- Python CLI application
- Single user interaction

**Excluded:**
- Databases, files, APIs
- Web/UI frameworks
- External libraries
- Persistence or authentication

Rationale: Phase I focuses on clean Python logic only; constraints prevent scope creep.

### III. Required Features
All five features are mandatory:
1. Add task (title, description)
2. View all tasks with status
3. Update task by ID
4. Delete task by ID
5. Mark task complete / incomplete

Rationale: Feature completeness ensures a functional, usable CLI application.

### IV. Architecture Rules
- `models/`: data structures only
- `services/`: all business logic
- `main.py`: CLI loop only

**No business logic in `main.py`.**

Rationale: Separation of concerns enables testing, maintainability, and clarity.

### V. Coding Standards
- Python 3.13+
- Full type hints
- Small, single-purpose functions
- Clean, readable, beginner-friendly code
- Standard library only

Rationale: Consistency and simplicity reduce cognitive load and errors.

### VI. CLI Rules
**Allowed commands:**
- `add <title> <description?>`
- `update <id> <title> <description?>`
- `delete <id>`
- `complete <id>`
- `view`
- `exit`

**Constraints:**
- Use only `input()` and `print()`
- Clear error messages for invalid input
- No external CLI libraries

Rationale: Minimal dependencies ensure portability and simplicity.

### VII. Spec-Kit Compliance
- Specs in `/specs` are the source of truth
- Specs override this constitution if conflicts exist
- Code must map 1-to-1 with Phase I specs
- Spec history must be preserved

Rationale: Specs drive implementation; history enables audit and rollback.

### VIII. Reusable Intelligence
Create and reuse intelligence using:
- Claude Code Subagents
- Agent Skills

Reusable logic includes:
- Task validation
- ID handling
- CLI parsing
- Error handling

Rationale: Reusable patterns reduce duplication and improve consistency.

### IX. Cloud-Native Blueprints
- Agent Skills may define **conceptual cloud-native blueprints**
- No cloud services may be implemented
- Blueprints must not expand Phase I scope

Rationale: Future phases may implement cloud patterns; Phase I remains focused.

## Additional Constraints

### Project Structure
```
/src
  /models
    task.py
  /services
    task_service.py
  main.py
/specs
/specs-history
README.md
CLAUDE.md
CONSTITUTION.md
```

### Governance
- Ask permission before adding new files
- One responsibility per file
- No future-phase assumptions
- No unused abstractions

**This document is the single source of truth for Phase I.**

All PRs/reviews MUST verify compliance with these principles.

**Version**: 1.1.0 | **Ratified**: 2025-12-24 | **Last Amended**: 2025-12-24
