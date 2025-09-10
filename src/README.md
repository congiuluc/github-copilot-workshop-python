# Task Management System

A comprehensive task management system built with Python, designed to demonstrate GitHub Copilot features.

## 🚀 Getting Started

### Prerequisites
- Python 3.8 or higher
- GitHub Copilot extension for VS Code

### Installation

1. **Create virtual environment**:
   ```bash
   python -m venv venv
   ```

2. **Activate virtual environment**:
   ```bash
   # Windows
   venv\Scripts\activate
   
   # macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

### Project Structure

```
task_manager/
├── models/          # Data models (Task, User, Project)
├── services/        # Business logic layer
├── api/            # REST API endpoints
├── database/       # Data persistence layer
├── cli/            # Command-line interface
└── __init__.py
tests/              # Test suite
main.py            # Application entry point
requirements.txt   # Project dependencies
```

## 📖 Workshop Phases

This project is designed to be built progressively through the GitHub Copilot workshop phases:

1. **Phase 1**: Create core model classes with Code Completions
2. **Phase 2**: Design architecture with Copilot Chat
3. **Phase 3**: Enhance models with Inline Chat
4. **Phase 4**: Generate services with Slash Commands
5. **Phase 5**: Review code quality with GitHub Copilot Code Review
6. **Phase 6**: Apply fixes with Code Actions
7. **Phase 7**: Build complete features with Editor Completions
8. **Phase 8**: Manage version control with AI Commit Messages
9. **Phase 9**: Create comprehensive tests
10. **Phase 10**: Generate documentation and diagrams
11. **Phase 11**: Implement advanced features with Agent Mode

## 🎯 Workshop Objectives

By completing this project, you'll learn to:
- Use all GitHub Copilot features effectively
- Build production-ready Python applications
- Apply AI-assisted development best practices
- Create comprehensive test suites
- Generate quality documentation

## 🏃‍♂️ Quick Start

Run the application:
```bash
python main.py
```

Run tests:
```bash
python -m pytest tests/
```

## 📚 Documentation

See the `docs/` directory for detailed documentation and the workshop phases for step-by-step guidance.

---

**Ready to start?** Open the workshop and begin with Phase 1!
