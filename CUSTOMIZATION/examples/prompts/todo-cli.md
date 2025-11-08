# Todo CLI App - Example Prompt

Use this prompt in OpenCode to build a complete CLI todo application.

## Prompt

```
Build a Python CLI todo application with the following specification:

PROJECT NAME: todo-cli

FEATURES:
1. Add new todos
2. List all todos (with filtering)
3. Mark todos as complete/incomplete
4. Delete todos
5. Edit todo text
6. Priority levels (low, medium, high)
7. Due dates (optional)
8. Categories/tags

TECHNICAL REQUIREMENTS:

Dependencies:
- Click library for CLI interface
- Rich library for beautiful terminal output
- Python 3.10+
- pytest for testing
- JSON for data persistence

File Structure:
todo_cli/
├── todo.py           # Main CLI entry point
├── storage.py        # JSON storage operations
├── models.py         # Todo data models (dataclass)
├── display.py        # Rich formatting and display
├── tests/
│   ├── test_storage.py
│   ├── test_models.py
│   └── test_cli.py
├── requirements.txt
├── README.md
├── .gitignore
└── todos.json        # (created on first run)

CODE REQUIREMENTS:

1. Use Python dataclasses for Todo model:
   - id (UUID)
   - text (str)
   - completed (bool)
   - priority (str: low/medium/high)
   - created_at (datetime)
   - due_date (Optional[datetime])
   - category (Optional[str])

2. CLI Commands (using Click):
   - todo add "text" [--priority=medium] [--due=YYYY-MM-DD] [--category=work]
   - todo list [--all|--active|--completed] [--category=X]
   - todo complete <id>
   - todo uncomplete <id>
   - todo delete <id>
   - todo edit <id> "new text"

3. Display (using Rich):
   - Table format for list command
   - Color coding by priority (high=red, medium=yellow, low=green)
   - Checkboxes for completion status
   - Relative date display ("2 days ago", "tomorrow")

4. Storage:
   - Save to todos.json in user's home directory
   - Atomic writes (write to temp, then rename)
   - Handle corrupted JSON gracefully
   - Auto-backup before writes

5. Error Handling:
   - Clear error messages
   - Validation for dates, priorities
   - Handle missing files
   - Invalid IDs

6. Tests:
   - Unit tests for models
   - Unit tests for storage
   - Integration tests for CLI
   - 80%+ code coverage
   - Use pytest fixtures
   - Mock file I/O

IMPLEMENTATION STEPS:

1. Set up project structure and requirements.txt
2. Create Todo model in models.py
3. Implement storage operations in storage.py
4. Build CLI interface in todo.py
5. Add Rich formatting in display.py
6. Write comprehensive tests
7. Create README with usage examples
8. Add .gitignore for Python

EXAMPLE USAGE (for README):

```bash
# Add todos
todo add "Buy groceries" --priority=high --due=2025-11-10
todo add "Write report" --category=work
todo add "Call mom" --priority=medium

# List todos
todo list                    # All active todos
todo list --all              # All todos
todo list --completed        # Only completed
todo list --category=work    # Filter by category

# Complete todo
todo complete abc123

# Edit todo
todo edit abc123 "Buy groceries and cook dinner"

# Delete todo
todo delete abc123
```

OUTPUT FORMAT EXAMPLE:

┌─────────┬──────────────────────┬──────────┬──────────┬─────────────┐
│ ID      │ Task                 │ Priority │ Due      │ Category    │
├─────────┼──────────────────────┼──────────┼──────────┼─────────────┤
│ abc123  │ ☐ Buy groceries      │ HIGH     │ tomorrow │             │
│ def456  │ ☐ Write report       │ MEDIUM   │          │ work        │
│ ghi789  │ ☑ Call mom           │ MEDIUM   │ 2d ago   │             │
└─────────┴──────────────────────┴──────────┴──────────┴─────────────┘

Start with the project structure and basic models.
```

## Expected Time

- **OpenCode:** 10-15 minutes (with local model)
- **Manual coding:** 2-3 hours

## Learning Outcomes

After building this, you'll understand:
- ✅ How OpenCode creates file structures
- ✅ How it writes multiple related files
- ✅ How to iterate on generated code
- ✅ How diffs are displayed
- ✅ How to request tests
- ✅ How to commit with OpenCode

## Next Steps

Once complete:

1. **Test the app:**
   ```bash
   cd todo-cli
   pip install -r requirements.txt
   python todo.py add "Test todo"
   python todo.py list
   ```

2. **Run tests:**
   ```bash
   pytest tests/ -v --cov
   ```

3. **Iterate:**
   ```
   "Add export to CSV functionality"
   "Add import from text file"
   "Add recurring todos"
   ```

4. **Polish:**
   ```
   "Improve error messages"
   "Add input validation"
   "Add --help documentation"
   ```

5. **Package:**
   ```
   "Create setup.py for pip installation"
   "Add entry point for 'todo' command"
   ```
