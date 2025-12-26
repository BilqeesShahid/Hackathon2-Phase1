# Data Model: Todo In-Memory Python Console Application

**Feature**: Todo Console App
**Created**: 2025-12-24
**Based On**: [spec.md](spec.md)

## Entity: Task

Represents a single todo item stored in memory.

### Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `id` | int | Yes | Auto-increment | Unique identifier assigned at creation |
| `title` | str | Yes | N/A | Required string describing the task |
| `description` | str | No | "" | Optional string with additional details |
| `completed` | bool | No | False | Status indicator (False = incomplete, True = complete) |

### Validation Rules

- `title`: Must be a non-empty string (whitespace-only is not allowed)
- `description`: Can be empty string or None; no validation required
- `id`: Must be a positive integer, unique across all tasks
- `completed`: Must be a boolean value

### State Transitions

```text
[Created: completed=False]
       |
       | complete_task(id)
       v
[Completed: completed=True]
       |
       | complete_task(id)  (toggle)
       v
[Incomplete: completed=False]
```

### Operations

| Operation | Input | Output | Notes |
|-----------|-------|--------|-------|
| `create_task(title, description)` | title: str, description: str | Task | Creates task with new ID, incomplete status |
| `get_all_tasks()` | None | list[Task] | Returns all tasks in ID order |
| `get_task_by_id(id)` | id: int | Task \| None | Returns task or None if not found |
| `update_task(id, title, description)` | id: int, title: str, description: str | Task | Updates task fields |
| `delete_task(id)` | id: int | bool | Returns True if deleted, False if not found |
| `toggle_complete(id)` | id: int | Task \| None | Toggles status, returns updated task |

### Data Structure (Python dataclass)

```python
from dataclasses import dataclass
from typing import Optional

@dataclass
class Task:
    id: int
    title: str
    description: str = ""
    completed: bool = False
```

### In-Memory Storage

- **Storage Type**: Python list (`list[Task]`)
- **Location**: `task_service.py` module-level variable
- **ID Generation**: Sequential integer starting at 1, incrementing for each new task
- **Persistence**: None (data lost when application exits)

### Error Handling

| Scenario | Behavior |
|----------|----------|
| Task ID not found | Return None; calling code displays error message |
| Empty title on create | Raise ValueError; calling code displays error |
| Non-integer ID input | ValueError; calling code handles input validation |
| Duplicate IDs | Not possible with sequential ID generation |
| Concurrent access | Not applicable (single-user only) |
