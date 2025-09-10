# Phase 4: ⚙️ Slash Commands - Quick Actions & Templates
[![⬅️ Back to Workshop Home](https://img.shields.io/badge/⬅️-Back%20to%20Workshop%20Home-blue?style=flat-square)](../README.md) [![⬅️ Previous: Phase 3](https://img.shields.io/badge/⬅️-Previous%3A%20Phase%203-lightgrey?style=flat-square)](phase03-inline-chat.md) 

[![➡️ Next: Phase 5 - Code Review](https://img.shields.io/badge/➡️-Next%3A%20Phase%205%20Code%20Review-green?style=flat-square)](phase05-code-review.md)

## 🎯 Objective
Master GitHub Copilot's Slash Commands to quickly generate service layer code, interfaces, and boilerplate patterns with minimal typing.

## 📚 About Slash Commands
Slash Commands are quick shortcuts in Copilot Chat that trigger predefined templates and actions. They help you generate common code patterns rapidly and consistently.

**Key Slash Commands:**
- `/explain` - Explain selected code
- `/fix` - Fix problems in code
- `/tests` - Generate tests
- `/doc` - Generate documentation
- `/new` - Create new files
- `/workspace` - Ask about workspace

**Access:** Type `/` in Copilot Chat to see available commands

## 🏗️ What We'll Build
In this phase, we'll use slash commands to:
- Generate service layer interfaces
- Create repository patterns
- Build API endpoints structure
- Generate configuration classes

## 🚀 Getting Started

### Step 1: Generate Service Interfaces with `/new`

1. **Open Copilot Chat** and use this exact command:
   ```
   /new Create a service interface file for task management with:
   - BaseService abstract class
   - TaskServiceInterface
   - UserServiceInterface  
   - ProjectServiceInterface
   
   Include type hints, docstrings, and common CRUD methods.
   Save as services/interfaces.py
   ```

2. **Follow up with**:
   ```
   /new Create base repository interface with:
   - Generic CRUD operations
   - Query methods
   - Transaction support
   - Error handling patterns
   
   Save as database/repository_interface.py
   ```

### Step 2: Generate Service Implementations with `/new`

1. **Create TaskService**:
   ```
   /new Create TaskService implementation that:
   - Implements TaskServiceInterface
   - Uses dependency injection for repository
   - Includes business logic validation
   - Handles task lifecycle (create, update, complete, delete)
   - Supports task filtering and searching
   
   Save as services/task_service.py
   ```

2. **Create UserService**:
   ```
   /new Create UserService implementation with:
   - User registration and authentication
   - Password security (hashing, validation)
   - User preference management
   - Task assignment capabilities
   
   Save as services/user_service.py
   ```

3. **Create ProjectService**:
   ```
   /new Create ProjectService implementation featuring:
   - Project lifecycle management
   - Team member management
   - Progress tracking and analytics
   - Task delegation within projects
   
   Save as services/project_service.py
   ```

### Step 3: Generate Repository Implementations with `/new`

1. **Create file-based repositories**:
   ```
   /new Create file-based repository implementations:
   - TaskRepository: JSON file storage for tasks
   - UserRepository: JSON file storage for users  
   - ProjectRepository: JSON file storage for projects
   
   Each should implement the repository interface with:
   - File I/O operations
   - Data serialization/deserialization
   - Atomic operations
   - Backup and recovery
   
   Save as database/file_repositories.py
   ```

### Step 4: Generate API Layer with `/new`

1. **Create API structure**:
   ```
   /new Create a simple HTTP API layer with:
   - BaseAPI class with common functionality
   - TaskAPI endpoints (GET, POST, PUT, DELETE)
   - UserAPI endpoints for user management
   - ProjectAPI endpoints for project operations
   
   Use Python's built-in http.server module
   Save as api/endpoints.py
   ```

2. **Create API models**:
   ```
   /new Create API request/response models:
   - TaskRequest, TaskResponse
   - UserRequest, UserResponse
   - ProjectRequest, ProjectResponse
   - ErrorResponse for API errors
   
   Include validation and serialization
   Save as api/models.py
   ```

### Step 5: Generate Configuration with `/new`

1. **Create configuration system**:
   ```
   /new Create application configuration system:
   - Config class with environment variables
   - Database configuration
   - API configuration (host, port, CORS)
   - Logging configuration
   - Security settings
   
   Support development, testing, and production environments
   Save as config/settings.py
   ```

## 💡 Advanced Slash Command Techniques

### Using `/explain` for Understanding:
1. **Select complex code** and use:
   ```
   /explain How does this service layer architecture work?
   What are the benefits of this pattern?
   ```

### Using `/fix` for Issues:
1. **Select problematic code** and use:
   ```
   /fix This code has potential issues with error handling
   ```

### Using `/tests` for Test Generation:
1. **Select a service class** and use:
   ```
   /tests Generate comprehensive unit tests for this service
   Include edge cases and error scenarios
   ```

### Using `/doc` for Documentation:
1. **Select a module** and use:
   ```
   /doc Generate comprehensive documentation
   Include usage examples and API reference
   ```

## 🎯 Expected Results

After this phase, you should have:
- ✅ Service layer interfaces and implementations
- ✅ Repository pattern with file-based storage
- ✅ Basic API structure with endpoints
- ✅ Configuration management system
- ✅ Proper separation of concerns
- ✅ Consistent code patterns

## 🧪 Test Your Generated Code

Create `test_services.py` using slash commands:

```
/new Create integration test that:
- Tests service layer interactions
- Validates repository operations
- Tests API endpoints
- Checks error handling
- Verifies configuration loading

Include setup and teardown methods
Save as tests/test_integration.py
```

## 🔧 Slash Command Best Practices

1. **Be Specific**: Provide detailed requirements in your slash commands
2. **Include Context**: Mention related files and patterns
3. **Specify Output**: Always mention where to save the file
4. **Follow Patterns**: Use consistent naming and structure
5. **Validate Generated Code**: Review and test generated code

## 🎨 Customizing Generated Code

After using slash commands:

1. **Review the generated code** for quality and completeness
2. **Add project-specific customizations**
3. **Integrate with existing code** patterns
4. **Add additional error handling** if needed
5. **Update type hints** and documentation

## 📝 Effective Slash Command Prompts

### For New Files:
```
/new Create [component] that:
- [Requirement 1]
- [Requirement 2]
- [Requirement 3]

Include [specific features]
Save as [file_path]
```

### For Tests:
```
/tests Generate tests for [component] covering:
- [Test scenario 1]
- [Test scenario 2]
- Edge cases and errors
```

### For Documentation:
```
/doc Create documentation for [component] including:
- API reference
- Usage examples
- Best practices
```
**💡 Pro Tip**: Be explicit in your `/new` or `/tests` slash commands — include filenames, required methods, and any validation rules you expect. This produces higher-quality generated code.

## 🔄 What's Next?

In **Phase 5: Code Review**, you'll learn to:
- Use automated code review and analysis
- Identify security vulnerabilities and performance issues
- Apply suggested improvements from Copilot
- Set up custom review instructions for your project

**Continue to:** [📖 Phase 5: Code Review](phase05-code-review.md)

---

## 📝 Key Takeaways

- **Slash commands save time** - generate boilerplate quickly
- **Be specific in requests** - detailed prompts yield better results
- **Review generated code** - always validate and customize
- **Consistent patterns emerge** - slash commands help maintain consistency
- **Integration is key** - ensure generated code works with existing code

🎉 **Congratulations!** You've mastered Slash Commands for rapid code generation!
