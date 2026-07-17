### **1. README.md for `.cursor-rules/` Directory**
This file will serve as the **central index** for all the rules.

# Cursor Rules Specification
*Full-Stack Rules for Python/FastAPI + React + LangChain + PostgreSQL + Redis + Railway*

---

This directory contains **modular rules** to ensure consistency, productivity, and scalability across your projects. Use these rules in **Cursor IDE prompts**, **PR reviews**, and **onboarding**.

---

## 📚 **Table of Contents**

---

### [General Rules](./general/)
Rules that apply across all domains (backend, frontend, agents, etc.).

| File | Description |
|------|-------------|
| [Language & Formatting Rules](./general/language_and_formatting_rules.txt) | Code formatting, language, and editor configurations. |
| [Commits & Branching Rules](./general/commits_and_branching_rules.txt) | Git workflow, commit messages, and branching strategies. |
| [Documentation Rules](./general/documentation_rules.txt) | How to document code, architecture, and processes. |
| [Security Rules](./general/security_rules.txt) | Cross-cutting security best practices. |

---

### [Backend Rules](./backend/)
Rules for backend development (FastAPI, Python, DDD, PostgreSQL, Redis, LangChain).

| File | Description |
|------|-------------|
| [Python Best Practices](./backend/backend_python_best_practices.txt) | Python and FastAPI development guidelines. |
| [FastAPI Rules](./backend/backend_fastapi.txt) | API design, Swagger, and error handling. |
| [Domain-Driven Design (DDD)](./backend/backend_ddd.txt) | DDD principles and project structure. |
| [Database (PostgreSQL)](./backend/backend_database.txt) | Schema design, migrations, and querying. |
| [Redis Rules](./backend/backend_redis.txt) | Caching strategies, key naming, and security. |
| [LangChain Rules](./backend/backend_langchain.txt) | Agent design, tools, and testing. |
| [Deployment (Railway)](./backend/backend_deployment.txt) | Docker, Railway, and scaling. |

---

### [Frontend Rules](./frontend/)
Rules for frontend development (React, TypeScript, state management, styling).

| File | Description |
|------|-------------|
| [React Best Practices](./frontend/frontend_react_best_practices.txt) | React and TypeScript development guidelines. |
| [Project Structure Rules](./frontend/frontend_project_structure.txt) | Directory structure and naming conventions. |
| [Security Rules](./frontend/frontend_security.txt) | Authentication, input validation, and sanitization. |
| [State Management Rules](./frontend/frontend_state_management.txt) | Local, global, and server state management. |
| [Styling Rules](./frontend/frontend_styling.txt) | Tailwind CSS, CSS Modules, and best practices. |

---

### [Testing Rules](./testing/)
Rules for testing backend, frontend, and LangChain agents.

| File | Description |
|------|-------------|
| [Backend Testing Rules](./testing/testing_backend.txt) | Unit, integration, and E2E testing for backend. |
| [Frontend Testing Rules](./testing/testing_frontend.txt) | Unit, integration, and E2E testing for frontend. |
| [LangChain Agents Testing Rules](./testing/testing_agents.txt) | Testing LangChain agents and tools. |

---
---
### [Performance Rules](./performance/)
Rules for optimizing performance in backend, frontend, and Redis.

| File | Description |
|------|-------------|
| [Backend Performance Rules](./performance/performance_backend.txt) | Database optimization, caching, and async/await. |
| [Frontend Performance Rules](./performance/performance_frontend.txt) | Code splitting, bundle optimization, and React optimization. |
| [Redis Performance Rules](./performance/performance_redis.txt) | Memory usage, key expiry, and pipelining. |

---
---
### [Collaboration Rules](./collaboration/)
Rules for team collaboration, code reviews, and AI agent integration.

| File | Description |
|------|-------------|
| [Code Reviews Rules](./collaboration/collaboration_code_reviews.txt) | PR size, review process, and approval guidelines. |
| [Onboarding Rules](./collaboration/collaboration_onboarding.txt) | Setup guide, mentorship, and first PR. |
| [AI Agents Rules](./collaboration/collaboration_ai_agents.txt) | Agent roles, workflows, and permissions. |

---
---
## 🛠 **How to Use These Rules**

### 1. **In Cursor IDE**
- Reference specific files in prompts:
  > *\"Write a FastAPI endpoint following the rules in `.cursor-rules/backend/backend_fastapi.txt`.\"*
- Use the `README.md` to discover relevant rules.

---

### 2. **In PRs**
- Link to relevant rule files in PR descriptions or comments.
  > *\"This PR follows the [DDD rules](./backend/backend_ddd.txt) for the new `Order` entity.\"*

---
### 3. **For Onboarding**
- New developers/agents should read the `README.md` and relevant domain files.

---
### 4. **For Updates**
- Propose changes via PRs to the `.cursor-rules/` directory.
- Discuss major changes in **GitHub Discussions** or team meetings.

---
---
## 🔄 **Changelog**

| Date       | Change                          | Author       |
|------------|---------------------------------|--------------|
| 2026-07-17 | Initial structure and rules     | Hamed        |

---
---
## 📌 **Additional Resources**
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [React Documentation](https://react.dev/)
- [LangChain Documentation](https://python.langchain.com/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Redis Documentation](https://redis.io/docs/)
- [Railway Documentation](https://docs.railway.app/)

---
**Note**: This directory is a **living document**. Update it as your project evolves!

---

### **2. `.gitignore` Template**
A template for `.gitignore` to exclude unnecessary files.

# .gitignore Template
*Template for ignoring unnecessary files in your projects*

---

### Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
build/
develop-eggs/
dist/
download/
eggs/
.eggs/
lib/
lib64/
parts/
sdist/
var/
wheels/
*.egg-info/
.installed.cfg
*.egg
MANIFEST

# Virtual environments
venv/
.venv/
env/
.env/

# IDE
.vscode/
.idea/
*.swp
*.swo

# Environment variables
.env
.env.local
.env.*.local

# Testing
.pytest_cache/
.mypy_cache/
.coverage

# Logs
*.log
logs/

# OS
.DS_Store
Thumbs.db

---
### Frontend
node_modules/
dist/
build/
.next/
.cache/

# Environment variables
.env
.env.local
.env.*.local

---
### Docker
docker-compose.override.yml
.docker/

---
### General
*.md5
*.sha1
*.sha256
*.tar.gz
*.zip
*.rar
*.bak
*.backup
*.orig
*.rej

# Temporary files
*.tmp
*.temp
*~


---
### **3. `pre-commit-config.yaml` Template**
A template for `pre-commit` to enforce code quality.

# .pre-commit-config.yaml
# Template for pre-commit hooks to enforce code quality

repos:
  # Python: Black for formatting
  - repo: https://github.com/psf/black
    rev: 23.12.1
    hooks:
      - id: black
        language_version: python3.11

  # Python: Ruff for linting
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.1.6
    hooks:
      - id: ruff
        args: [--fix, --exit-non-zero-on-fix]

  # Python: isort for import sorting
  - repo: https://github.com/pycqa/isort
    rev: 5.13.2
    hooks:
      - id: isort
        args: [--profile, black]

  # Python: mypy for type checking
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.8.0
    hooks:
      - id: mypy
        args: [--ignore-missing-imports, --strict]

  # General: Trim trailing whitespace
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files

  # Frontend: Prettier for formatting
  - repo: https://github.com/pre-commit/mirrors-prettier
    rev: v3.1.0
    hooks:
      - id: prettier
        types: [typescript, javascript, css, scss, json, markdown, yaml]

  # Frontend: ESLint for linting
  - repo: https://github.com/pre-commit/mirrors-eslint
    rev: v8.56.0
    hooks:
      - id: eslint
        types: [typescript, javascript]
        args: [--fix]

  # Commits: Conventional Commits
  - repo: https://github.com/compilerla/conventional-pre-commit
    rev: v3.0.0
    hooks:
      - id: conventional-pre-commit
        stages: [commit-msg]
        args: []