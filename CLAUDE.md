# CLAUDE.md - AI Assistant Guide for armyarmy

> **Last Updated:** 2025-12-02
> **Repository:** chaeho28/armyarmy
> **Status:** New Project - Initial Setup

## Overview

This document serves as a comprehensive guide for AI assistants working on the armyarmy project. It contains essential information about the codebase structure, development workflows, coding conventions, and best practices.

**Note:** This is a new repository. As the project develops, update this document to reflect the actual codebase structure, technology stack, and conventions.

---

## Table of Contents

1. [Project Information](#project-information)
2. [Repository Structure](#repository-structure)
3. [Technology Stack](#technology-stack)
4. [Development Environment Setup](#development-environment-setup)
5. [Development Workflow](#development-workflow)
6. [Code Conventions](#code-conventions)
7. [Testing Guidelines](#testing-guidelines)
8. [Common Tasks](#common-tasks)
9. [AI Assistant Guidelines](#ai-assistant-guidelines)
10. [Troubleshooting](#troubleshooting)

---

## Project Information

### Project Name
**armyarmy**

### Project Description
<!-- TODO: Add project description as it develops -->
_Description to be added as project development begins._

### Key Objectives
<!-- TODO: Document main objectives and goals -->
- _To be documented_

### Current Status
- **Stage:** Initial repository setup
- **Version:** N/A (pre-release)

---

## Repository Structure

<!-- Update this section as the project structure is established -->

```
armyarmy/
├── .git/                 # Git repository data
├── CLAUDE.md            # This file - AI assistant guide
└── [To be populated]
```

### Key Directories (To Be Added)
- **`/src`** - Source code (typical convention)
- **`/tests`** - Test files
- **`/docs`** - Documentation
- **`/config`** - Configuration files
- **`/scripts`** - Build and utility scripts
- **`/public`** or **`/static`** - Static assets (if applicable)

---

## Technology Stack

<!-- Update this section once technologies are chosen -->

### Core Technologies
- **Language:** _To be determined_
- **Framework:** _To be determined_
- **Runtime:** _To be determined_

### Build Tools
- **Package Manager:** _To be determined_ (npm, yarn, pnpm, pip, etc.)
- **Build Tool:** _To be determined_
- **Bundler:** _To be determined_ (if applicable)

### Testing
- **Testing Framework:** _To be determined_
- **Coverage Tool:** _To be determined_

### Additional Tools
- **Linter:** _To be determined_
- **Formatter:** _To be determined_
- **Type Checker:** _To be determined_ (if applicable)

---

## Development Environment Setup

### Prerequisites
<!-- Update as project requirements are defined -->
- _To be documented based on chosen stack_

### Installation Steps
<!-- Update once package manager and dependencies are defined -->

```bash
# 1. Clone the repository
git clone <repository-url>
cd armyarmy

# 2. Install dependencies
# [Command to be added based on package manager]

# 3. Set up environment variables
# [Instructions to be added if needed]

# 4. Run development server
# [Command to be added]
```

### Environment Variables
<!-- Document required environment variables as they're added -->
- _To be documented_

---

## Development Workflow

### Branch Strategy

**Current Branch:** `claude/claude-md-mip6pscc4t6dpaz1-01LK4f9dYdKANzJPe3xZhdqU`

#### Branch Naming Convention
- **Feature branches:** `feature/<feature-name>` or `claude/<session-id>`
- **Bug fixes:** `fix/<bug-description>`
- **Hotfixes:** `hotfix/<issue>`
- **Releases:** `release/<version>`

#### Working with Branches

```bash
# Create a new feature branch
git checkout -b feature/my-feature

# Push to remote
git push -u origin feature/my-feature

# Keep branch updated
git fetch origin
git pull origin main  # or master
```

### Commit Guidelines

#### Commit Message Format
Follow conventional commits format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, no logic change)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples:**
```bash
git commit -m "feat(auth): add user authentication system"
git commit -m "fix(api): resolve null pointer in user endpoint"
git commit -m "docs: update README with setup instructions"
```

### Pull Request Process

1. **Create PR** with descriptive title and summary
2. **Link related issues** (if applicable)
3. **Ensure tests pass** (when testing is set up)
4. **Request review** from team members
5. **Address feedback** and make necessary changes
6. **Merge** after approval

---

## Code Conventions

### General Principles
- **Keep it simple:** Avoid over-engineering
- **Be consistent:** Follow existing patterns in the codebase
- **Write readable code:** Prioritize clarity over cleverness
- **Don't repeat yourself (DRY):** Extract common functionality
- **Single Responsibility:** Each function/module should do one thing well

### Naming Conventions
<!-- Update based on language/framework chosen -->

```
[To be documented based on chosen language]

Examples for common languages:
- JavaScript/TypeScript: camelCase for variables/functions, PascalCase for classes
- Python: snake_case for variables/functions, PascalCase for classes
- Go: mixedCase for private, MixedCase for public
```

### File Organization
<!-- Update as patterns emerge -->
- Group related functionality together
- Keep files focused and reasonably sized (< 300-400 lines)
- Use index files for cleaner imports (if applicable)

### Code Style
<!-- Update once linter/formatter is chosen -->
- Use consistent indentation (2 or 4 spaces)
- Include meaningful comments for complex logic
- Avoid commented-out code (use git history instead)
- Keep line length reasonable (80-120 characters)

### Error Handling
<!-- Update based on language conventions -->
- Handle errors explicitly
- Provide meaningful error messages
- Log errors appropriately
- Fail fast when appropriate

---

## Testing Guidelines

### Testing Strategy
<!-- Update as testing framework is chosen -->

#### Unit Tests
- Test individual functions/methods
- Mock external dependencies
- Aim for high coverage of critical paths

#### Integration Tests
- Test component interactions
- Test API endpoints
- Test database operations

#### E2E Tests
- Test complete user workflows
- Test critical business paths

### Running Tests
<!-- Update once testing is set up -->

```bash
# Run all tests
# [Command to be added]

# Run specific test file
# [Command to be added]

# Run with coverage
# [Command to be added]
```

### Test Conventions
- Test files should be co-located with source files or in a `/tests` directory
- Use descriptive test names that explain what is being tested
- Follow AAA pattern: Arrange, Act, Assert
- Keep tests isolated and independent

---

## Common Tasks

### Starting Development

```bash
# Ensure you're on the correct branch
git status

# Pull latest changes
git pull origin <branch-name>

# Start development server (command TBD)
# [Command to be added]
```

### Adding Dependencies

```bash
# Add a dependency (command depends on package manager)
# npm: npm install <package>
# yarn: yarn add <package>
# pip: pip install <package>
# [Specific command to be added]
```

### Building for Production

```bash
# Build command (TBD)
# [Command to be added]
```

### Running Linter/Formatter

```bash
# Lint code (TBD)
# [Command to be added]

# Format code (TBD)
# [Command to be added]
```

---

## AI Assistant Guidelines

### Core Principles for AI Assistants

1. **Always Read Before Modifying**
   - NEVER propose changes to code you haven't read
   - Use the Read tool to understand existing code first
   - Check for existing patterns and follow them

2. **Avoid Over-Engineering**
   - Only make changes that are directly requested or clearly necessary
   - Keep solutions simple and focused
   - Don't add extra features, refactoring, or "improvements" beyond what was asked
   - Don't add comments, docstrings, or type annotations to code you didn't change

3. **Security First**
   - Watch for common vulnerabilities (XSS, SQL injection, command injection, etc.)
   - Validate user input at system boundaries
   - Don't add unnecessary error handling for scenarios that can't happen
   - Trust internal code and framework guarantees

4. **Use Specialized Tools**
   - Use Read/Edit/Write for file operations (not bash cat/sed/echo)
   - Use Grep for searching code (not bash grep)
   - Use Glob for finding files (not bash find)
   - Use Task tool for complex, multi-step exploration

5. **Clean Code Practices**
   - Delete unused code completely (no backwards-compatibility hacks)
   - No `_unused` variables, re-exports, or `// removed` comments
   - Three similar lines is better than premature abstraction
   - Don't create helpers/utilities for one-time operations

### Working with This Repository

#### Git Operations

**Critical Rules:**
- Always develop on the designated branch: `claude/claude-md-mip6pscc4t6dpaz1-01LK4f9dYdKANzJPe3xZhdqU`
- Branch names MUST start with `claude/` and end with session ID
- Use `git push -u origin <branch-name>` for pushing
- Retry failed pushes up to 4 times with exponential backoff (2s, 4s, 8s, 16s)
- NEVER push to main/master without explicit permission
- NEVER use `--force`, `--no-verify`, or skip hooks without permission

**Safe Git Practices:**
- NEVER update git config
- NEVER run destructive git commands (force push, hard reset) without explicit permission
- Always check authorship before amending commits
- Only amend commits if user requested OR fixing pre-commit hook changes

#### Creating Commits

1. Run `git status` and `git diff` to understand changes
2. Check recent `git log` to match commit message style
3. Draft concise commit message focusing on "why" not "what"
4. Don't commit files with secrets (.env, credentials.json, etc.)
5. Use heredoc format for commit messages:
   ```bash
   git commit -m "$(cat <<'EOF'
   Commit message here.
   EOF
   )"
   ```

#### Task Management

- Use TodoWrite tool for multi-step tasks (3+ steps)
- Mark exactly ONE task as in_progress at a time
- Complete tasks immediately (don't batch completions)
- Only mark completed when FULLY done (no errors, tests passing)
- Remove irrelevant tasks from the list

### Common Patterns

#### Exploring the Codebase
```
For questions like:
- "Where are errors handled?"
- "How does authentication work?"
- "What is the codebase structure?"

Use: Task tool with subagent_type=Explore
```

#### Making Changes
```
1. Read relevant files first
2. Use TodoWrite to plan if complex (3+ steps)
3. Make focused changes (Edit tool preferred)
4. Verify changes work
5. Commit with clear message
6. Push to designated branch
```

#### Responding to Requests
```
- Be concise and direct
- Use markdown for formatting
- Avoid emojis unless requested
- Focus on technical accuracy
- Provide objective guidance
```

### Reference Format

When referencing code, use this format:
```
file_path:line_number
```

Example: "The user authentication is handled in `src/auth/login.js:45`"

---

## Troubleshooting

### Common Issues

#### Empty Repository
**Issue:** Repository has no code yet
**Solution:** This is a new project. Begin by setting up the initial project structure based on requirements.

#### Git Push Failures
**Issue:** Push fails with 403 or network error
**Solution:**
- Ensure branch name starts with `claude/` and ends with session ID
- Retry with exponential backoff (2s, 4s, 8s, 16s)
- Check network connectivity

#### Merge Conflicts
**Issue:** Conflicts when pulling/merging
**Solution:**
- Use `git status` to identify conflicted files
- Manually resolve conflicts in each file
- Mark as resolved with `git add <file>`
- Complete merge with `git commit`

---

## Maintenance

### Updating This Document

This CLAUDE.md file should be updated when:
- Project structure changes significantly
- New technologies or tools are added
- Development workflows are established or modified
- New conventions are adopted
- Common issues and their solutions are discovered

### Document Sections to Update Regularly
- [ ] Technology Stack (when tools are chosen)
- [ ] Repository Structure (as directories are created)
- [ ] Development Environment Setup (when dependencies are added)
- [ ] Common Tasks (when scripts/commands are established)
- [ ] Code Conventions (when patterns emerge)
- [ ] Testing Guidelines (when testing framework is set up)

---

## Additional Resources

### Documentation Links
<!-- Add relevant documentation links as project develops -->
- _To be added_

### External References
<!-- Add external tool/framework documentation -->
- _To be added_

---

**Note to AI Assistants:** This document is a living guide. As you work on this project and discover patterns, conventions, or important information, update this file to help future AI assistants (and human developers) work more effectively.

**Last Updated By:** Claude (Initial Setup)
**Date:** 2025-12-02
