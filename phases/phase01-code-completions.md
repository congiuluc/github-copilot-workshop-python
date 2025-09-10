# Phase 1: 🔤 Code Completions - Building Core Models
[![⬅️ Back to Workshop Home](https://img.shields.io/badge/⬅️-Back%20to%20Workshop%20Home-blue?style=flat-square)](../README.md) [![⬅️ Previous: Workshop Home](https://img.shields.io/badge/⬅️-Previous%3A%20Workshop%20Home-lightgrey?style=flat-square)](../README.md)

[![➡️ Next: Phase 2 - Copilot Chat](https://img.shields.io/badge/➡️-Next%3A%20Phase%202%20Copilot%20Chat-green?style=flat-square)](phase02-code.md)

## 🎯 Objective
Learn to use GitHub Copilot's basic autocomplete suggestions to create the foundation of our Task Management System with core model classes.

## 📚 About Code Completions
Code Completions are GitHub Copilot's most basic feature, providing inline suggestions as you type. Copilot analyzes your code context and suggests the next line or block of code.

**Key Features:**
- Real-time suggestions as you type
- Context-aware completions
- Press `Tab` to accept suggestions
- Press `Escape` to dismiss suggestions

## 🏗️ What We'll Build
In this phase, we'll create three core model classes:
- `Task` - Represents individual tasks
- `User` - Represents system users
- `Project` - Represents project containers for tasks

## 🚀 Getting Started

### Step 1: Setup Project Structure
1. Navigate to the src directory:
   ```bash
   cd src
   ```

2. Open VS Code in the src directory:
   ```bash
   code .
   ```

3. Verify the project structure is ready:
   ```
   task_manager/
   ├── models/
   ├── services/
   ├── api/
   ├── database/
   └── cli/
   ```

### Step 2: Create Task Model with Code Completions

1. **Create `models/__init__.py`**:
   ```python
   # Type this comment and let Copilot suggest the imports
   # Task management system models
   ```

2. **Create `task_manager/models/task.py`** and use these specific prompts:

   Start by typing this exact comment:
   ```python
   # Task model for task management system with priority, status, and due dates
   ```

   Then type:
   ```python
   from datetime import datetime
   from enum import Enum
   from typing import Optional
   
   class TaskStatus(Enum):
       # Let Copilot complete the enum values
   ```

   Continue with the Task class:
   ```python
   class Task:
       def __init__(self, title: str, description: str = ""):
           # Let Copilot suggest the initialization
   ```

   Add methods one by one, letting Copilot complete each:
   ```python
       def mark_completed(self):
           # Let Copilot suggest the implementation
       
       def set_priority(self, priority: int):
           # Let Copilot suggest validation and assignment
       
       def is_overdue(self) -> bool:
           # Let Copilot suggest the date comparison logic
       
       def __str__(self) -> str:
           # Let Copilot suggest string representation
   ```

### Step 3: Create User Model

1. **Create `task_manager/models/user.py`** with this prompt:
   ```python
   # User model with email validation and task assignment capabilities
   ```

   Then let Copilot complete:
   ```python
   import re
   from typing import List
   from datetime import datetime
   
   class User:
       def __init__(self, username: str, email: str, full_name: str):
           # Let Copilot suggest email validation and initialization
   ```

   Add methods:
   ```python
       def validate_email(self, email: str) -> bool:
           # Let Copilot suggest email regex validation
       
       def add_task(self, task):
           # Let Copilot suggest task assignment logic
       
       def get_active_tasks(self):
           # Let Copilot suggest filtering logic
   ```

### Step 4: Create Project Model

1. **Create `task_manager/models/project.py`** with this prompt:
   ```python
   # Project model that contains multiple tasks and tracks progress
   ```

   Continue with:
   ```python
   from datetime import datetime
   from typing import List, Dict
   from .task import Task, TaskStatus
   
   class Project:
       def __init__(self, name: str, description: str = ""):
           # Let Copilot suggest initialization with tasks list
   ```

   Add project methods:
   ```python
       def add_task(self, task: Task):
           # Let Copilot suggest task addition logic
       
       def get_progress_percentage(self) -> float:
           # Let Copilot suggest progress calculation
       
       def get_tasks_by_status(self, status: TaskStatus) -> List[Task]:
           # Let Copilot suggest filtering logic
       
       def get_overdue_tasks(self) -> List[Task]:
           # Let Copilot suggest overdue task detection
   ```

## 💡 Pro Tips for Code Completions

1. **Write descriptive comments** - Copilot uses them for context
2. **Use meaningful variable names** - helps Copilot understand intent
3. **Type function signatures first** - Copilot will suggest the body
4. **Be patient** - wait for suggestions before typing more
5. **Use Tab to accept, Escape to dismiss** suggestions

## 🎯 Expected Results

After completing this phase, you should have:
- ✅ Three well-structured model classes
- ✅ Proper type hints and enums
- ✅ Basic validation methods
- ✅ Clean, readable code with Copilot's help

## 🧪 Test Your Models

Create a simple test file `test_models.py` in the root directory:

```python
# Simple test to verify our models work
from models.task import Task, TaskStatus
from models.user import User
from models.project import Project
from datetime import datetime, timedelta

# Test Task creation
task = Task("Learn Copilot", "Complete the workshop")
print(f"Task created: {task}")

# Test User creation
user = User("john_doe", "john@example.com", "John Doe")
print(f"User created: {user}")

# Test Project creation
project = Project("Workshop Project", "GitHub Copilot Workshop")
project.add_task(task)
print(f"Project progress: {project.get_progress_percentage()}%")
```
 **💡 Pro Tip**: Write descriptive comments and function signatures to get better Code Completion suggestions. Use Tab to accept suggestions and Escape to dismiss.
 
## 🔄 What's Next?

In **Phase 2: Copilot Chat**, you'll learn to use the interactive AI assistant to:
- Review and improve your code
- Get architectural advice
- Plan new features
- Debug issues

**Continue to:** [📖 Phase 2: Copilot Chat](phase02-copilot-chat.md)

---

## 📝 Key Takeaways

- **Code Completions are context-aware** - the more context you provide, the better suggestions you get
- **Comments are powerful** - use them to guide Copilot's understanding
- **Function signatures help** - type hints give Copilot better context
- **Iterative development works well** - build incrementally with Copilot's help

🎉 **Congratulations!** You've successfully used GitHub Copilot's Code Completions to build your core models!
