# Evolution of Todo - Phase I

A simple in-memory CLI todo list manager built with Python. Phase I focuses on core CRUD operations with a menu-driven console interface.

## Features

- ✅ Add tasks with title and optional description
- ✅ View all tasks in formatted ASCII table
- ✅ Update task title and/or description
- ✅ Delete tasks
- ✅ Mark tasks as complete or incomplete
- ✅ Input validation and error handling
- ✅ Graceful exit (Ctrl+C or menu option)

## Phase I Constraints

- **In-memory storage only**: All data is lost when the application exits (no persistence)
- **Single-user, single-session**: No authentication or multi-user support
- **Console interface only**: No web UI, no API
- **No external dependencies**: Python 3.11+ standard library only

## Prerequisites

- Python 3.11 or higher

## Installation

No installation required! This is a single-file Python script with no external dependencies.

```bash
# Clone the repository (if applicable)
git clone <repository-url>
cd evolution-todo/phase-1/todo

# Or just download src/main.py to any directory
```

## Running the Application

### Option 1: Direct Python execution

```bash
python src/main.py
```

### Option 2: Using UV (if available)

```bash
uv run python src/main.py
```

### Option 3: Make executable (Unix/Linux/Mac)

```bash
chmod +x src/main.py
./src/main.py
```

## Usage

### Main Menu

When you start the application, you'll see a menu with 6 options:

```
====================================================
               TODO MANAGER
====================================================
1. Add Task
2. View Task List
3. Update Task
4. Delete Task
5. Mark Task Complete/Incomplete
6. Exit
====================================================
```

### Adding a Task

1. Select option `1` from the menu
2. Enter a task title (required, cannot be empty)
3. Enter an optional description (press Enter to skip)
4. See confirmation with auto-assigned task ID

```
--- Add New Task ---
Enter task title: Buy groceries
Enter task description (press Enter to skip): Milk, eggs, bread
Task 1 added successfully.
```

### Viewing Tasks

Select option `2` to view all tasks in a formatted table:

```
======================================================================
                         TODO LIST
======================================================================
ID  | Title                | Description          | Status
----------------------------------------------------------------------
1   | Buy groceries        | Milk, eggs, bread    | Incomplete
2   | Call dentist         |                      | Complete
======================================================================
```

### Updating a Task

1. Select option `3`
2. Enter the task ID
3. Enter new title (or press Enter to keep current)
4. Enter new description (or press Enter to keep current)

```
--- Update Task ---
Enter task ID: 1
Current title: Buy groceries
Current description: Milk, eggs, bread

Enter new title (press Enter to keep current):
Buy groceries and cleaning supplies
Enter new description (press Enter to keep current):

Task 1 updated successfully.
```

### Deleting a Task

1. Select option `4`
2. Enter the task ID to delete

```
--- Delete Task ---
Enter task ID: 2
Task 2 deleted successfully.
```

### Toggling Task Status

1. Select option `5`
2. Enter the task ID
3. Status will toggle between complete and incomplete

```
--- Mark Task Complete/Incomplete ---
Enter task ID: 1
Task 1 marked as complete.
```

### Exiting

Select option `6` or press `Ctrl+C` to exit. All data will be lost.

## Error Handling

The application handles various error scenarios:

- **Empty title**: Prompts you to re-enter a non-empty title
- **Invalid menu choice**: Displays error and re-prompts for valid choice (1-6)
- **Invalid task ID**: Displays "Task ID not found" message
- **Non-numeric input**: Displays "Invalid input. Please enter a number."

## Project Structure

```
evolution-todo-phase1/
├── src/
│   └── main.py           # Single-file application (~475 lines)
├── specs/
│   └── 001-phase1-cli-todo/
│       ├── spec.md       # Feature specification
│       ├── plan.md       # Implementation plan
│       ├── data-model.md # Data model documentation
│       ├── tasks.md      # Task breakdown
│       └── quickstart.md # Usage guide
├── pyproject.toml        # Project configuration
├── README.md             # This file
└── .gitignore           # Git ignore patterns
```

## Architecture

### Data Model

Tasks are stored as dictionaries in a global list:

```python
task = {
    "id": 1,                    # Auto-incremented integer
    "title": "Buy groceries",   # Non-empty string (mandatory)
    "description": "...",       # Optional string
    "status": False             # Boolean (False = incomplete)
}
```

### Code Organization

The code is organized into three layers:

1. **Validation Layer**: Input validation functions
   - `validate_integer()`, `validate_title()`, `validate_menu_choice()`

2. **Business Logic Layer**: CRUD operations
   - `add_task()`, `toggle_status()`, `update_task()`, `delete_task()`

3. **Handler Layer**: Menu dispatch and user interaction
   - `handle_add()`, `handle_view()`, `handle_update()`, `handle_delete()`, `handle_toggle()`

## Development

### Running Tests

Phase I uses manual acceptance testing per the specification. See `specs/001-phase1-cli-todo/quickstart.md` for test scenarios.

### Code Quality

- No external dependencies (Python 3.11+ stdlib only)
- Single responsibility functions
- Comprehensive docstrings
- Input validation on all user inputs
- Graceful error handling

## Future Phases

This is Phase I of a multi-phase evolution:

- **Phase II**: REST API with FastAPI
- **Phase III**: Web frontend with Next.js
- **Phase IV**: Database persistence with Neon DB (PostgreSQL)
- **Phase V**: Distributed architecture with Kubernetes, Kafka, Dapr

## License

[Specify license]

## Contributing

[Contributing guidelines]

## Support

For issues or questions, refer to:
- Specification: `specs/001-phase1-cli-todo/spec.md`
- Quickstart Guide: `specs/001-phase1-cli-todo/quickstart.md`
- Implementation Plan: `specs/001-phase1-cli-todo/plan.md`
