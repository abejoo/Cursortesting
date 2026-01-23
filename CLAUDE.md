# CLAUDE.md - AI Assistant Development Guide

**Repository**: Cursortesting
**Last Updated**: 2026-01-23
**Purpose**: Testing repository for Cursor IDE integration

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflow](#development-workflow)
4. [Git Conventions](#git-conventions)
5. [AI Assistant Guidelines](#ai-assistant-guidelines)
6. [Code Standards](#code-standards)
7. [Testing Strategy](#testing-strategy)
8. [Common Tasks](#common-tasks)

---

## Repository Overview

### Current State
This is a testing repository for Cursor IDE integration. The codebase is currently minimal, containing only:
- `README.md` - Basic repository description
- `.git/` - Git version control

### Purpose
This repository serves as a testbed for:
- Cursor IDE features and workflows
- AI-assisted development patterns
- Version control practices
- Code collaboration experiments

---

## Codebase Structure

### Current Structure
```
/home/user/Cursortesting/
├── .git/              # Git repository data
├── README.md          # Repository documentation
└── CLAUDE.md          # This file - AI assistant guide
```

### Recommended Future Structure
As the project grows, consider organizing code as follows:

```
/home/user/Cursortesting/
├── src/               # Source code
│   ├── components/    # Reusable components
│   ├── utils/         # Utility functions
│   └── services/      # Business logic/services
├── tests/             # Test files
├── docs/              # Additional documentation
├── config/            # Configuration files
├── scripts/           # Build/automation scripts
├── .gitignore         # Git ignore patterns
├── README.md          # Project overview
└── CLAUDE.md          # AI assistant guide (this file)
```

---

## Development Workflow

### Branch Strategy

**Feature Branches**: All AI assistant development should occur on dedicated branches following this pattern:
- Format: `claude/claude-md-mkq92nl2ipwoobqr-<session-id>`
- Example: `claude/claude-md-mkq92nl2ipwoobqr-SgTww`

**Important Branch Rules**:
1. NEVER push directly to main/master
2. Always develop on the designated `claude/` branch
3. Branch names MUST start with `claude/` for proper permissions
4. Create the branch locally if it doesn't exist

### Git Operations

**Pushing Changes**:
```bash
# Always use -u flag for first push
git push -u origin <branch-name>

# Retry logic for network failures (up to 4 times)
# Wait times: 2s, 4s, 8s, 16s between retries
```

**Fetching/Pulling**:
```bash
# Prefer specific branch fetches
git fetch origin <branch-name>

# For pulls
git pull origin <branch-name>
```

### Commit Message Format

Follow these conventions for clear commit history:

```
<type>: <short summary>

<optional detailed description>

https://claude.ai/code/session_<session-id>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `refactor`: Code refactoring
- `test`: Adding/updating tests
- `chore`: Maintenance tasks
- `style`: Code style/formatting

**Example**:
```
feat: add user authentication module

Implements JWT-based authentication with login/logout endpoints.
Includes password hashing and token validation.

https://claude.ai/code/session_01MqvZLNGF4kETVVGcvWKFiv
```

---

## Git Conventions

### Branch Lifecycle

1. **Create**: Create feature branch from main
   ```bash
   git checkout -b claude/claude-md-mkq92nl2ipwoobqr-<session-id>
   ```

2. **Develop**: Make changes and commit regularly
   ```bash
   git add <files>
   git commit -m "descriptive message"
   ```

3. **Push**: Push to remote branch
   ```bash
   git push -u origin claude/claude-md-mkq92nl2ipwoobqr-<session-id>
   ```

4. **Pull Request**: Create PR when ready for review
   ```bash
   gh pr create --title "Title" --body "Description"
   ```

### Pre-commit Checklist

Before committing, ensure:
- [ ] Code follows project conventions
- [ ] No sensitive data (API keys, passwords, .env files)
- [ ] Tests pass (if applicable)
- [ ] Code is properly formatted
- [ ] Commit message is descriptive
- [ ] No large binary files unless necessary

---

## AI Assistant Guidelines

### Core Principles

1. **Read Before Modifying**: Always read existing code before making changes
2. **Minimal Changes**: Only change what's directly requested
3. **No Over-Engineering**: Keep solutions simple and focused
4. **Security First**: Avoid introducing vulnerabilities (XSS, SQL injection, etc.)
5. **Context Awareness**: Understand the full context before suggesting solutions

### Task Management

Use TodoWrite tool for multi-step tasks:
```
1. Research existing code
2. Plan implementation approach
3. Implement changes
4. Test changes
5. Commit and push
```

### Code Modification Rules

**DO**:
- Use specialized tools (Read, Edit, Write) instead of bash commands
- Read files before editing them
- Preserve existing code style and formatting
- Add comments only where logic isn't self-evident
- Test changes when possible
- Mark todos as completed immediately after finishing

**DON'T**:
- Create new files unless absolutely necessary
- Add features beyond what was requested
- Refactor code unnecessarily
- Add excessive error handling for impossible scenarios
- Use backwards-compatibility hacks for unused code
- Add emojis unless explicitly requested
- Give time estimates for tasks

### Communication Style

- Be concise and professional
- Use technical accuracy over validation
- Output text directly (not via bash echo)
- Include file references: `file_path:line_number`
- Focus on facts and problem-solving

---

## Code Standards

### General Principles

1. **Simplicity**: Favor simple, readable code over clever solutions
2. **Consistency**: Follow existing patterns in the codebase
3. **Clarity**: Write self-documenting code with clear naming
4. **Security**: Validate at system boundaries (user input, external APIs)
5. **Efficiency**: Avoid premature optimization

### File Organization

- Group related functionality together
- Keep files focused on a single responsibility
- Use clear, descriptive file names
- Organize imports/dependencies logically

### Naming Conventions

```javascript
// Variables and functions: camelCase
const userName = 'John';
function getUserData() {}

// Classes and types: PascalCase
class UserService {}
type UserProfile = {};

// Constants: UPPER_SNAKE_CASE
const MAX_RETRY_COUNT = 3;

// Files: kebab-case or camelCase (maintain consistency)
user-service.js
userService.js
```

### Code Comments

Only add comments when:
- Logic is non-obvious or complex
- Documenting public APIs
- Explaining "why" not "what"
- Warning about edge cases or gotchas

Avoid:
- Commenting obvious code
- Leaving TODO comments without action
- Outdated or misleading comments

---

## Testing Strategy

### Test Organization

```
tests/
├── unit/           # Unit tests for individual functions
├── integration/    # Integration tests for modules
└── e2e/           # End-to-end tests
```

### Testing Guidelines

1. Write tests for new features
2. Update tests when modifying code
3. Aim for meaningful coverage, not 100%
4. Test edge cases and error conditions
5. Keep tests simple and readable

### Running Tests

```bash
# Add test commands as project grows
# Example: npm test, pytest, etc.
```

---

## Common Tasks

### Adding a New Feature

1. Check if similar functionality exists
2. Plan the implementation (use TodoWrite)
3. Read relevant existing code
4. Implement minimal viable solution
5. Test the changes
6. Commit with clear message
7. Push to feature branch

### Fixing a Bug

1. Reproduce the issue
2. Locate the problematic code
3. Understand root cause
4. Implement targeted fix
5. Verify fix resolves issue
6. Avoid refactoring unrelated code
7. Commit and push

### Refactoring

Only refactor when:
- Explicitly requested
- Improving maintainability significantly
- Part of a larger feature requiring restructuring

Never refactor:
- As part of unrelated changes
- Just to make code "prettier"
- Without understanding full context

### Code Review Preparation

Before requesting review:
1. Review your own changes
2. Ensure all tests pass
3. Check for debugging code/console logs
4. Verify no sensitive data committed
5. Write clear PR description
6. Reference related issues/tickets

---

## Security Considerations

### Never Commit

- API keys, tokens, secrets
- Passwords or credentials
- `.env` files with sensitive data
- Private keys or certificates
- User data or PII

### Best Practices

1. Validate all user input
2. Use parameterized queries (prevent SQL injection)
3. Escape output (prevent XSS)
4. Use HTTPS for external requests
5. Follow principle of least privilege
6. Keep dependencies updated
7. Log security events appropriately

---

## File References

When discussing code, use this format for easy navigation:
- `README.md:2` - Line 2 of README
- `src/utils/helper.js:45-60` - Lines 45-60 of helper.js

---

## Tool Usage Guidelines

### Preferred Tools by Task

| Task | Use | Not |
|------|-----|-----|
| Reading files | `Read` tool | `cat`, `head`, `tail` |
| Editing files | `Edit` tool | `sed`, `awk` |
| Creating files | `Write` tool | `echo >`, `cat <<EOF` |
| Finding files | `Glob` tool | `find`, `ls` |
| Searching code | `Grep` tool | `grep`, `rg` |
| Git operations | `Bash` tool | N/A |
| Web content | `WebFetch` tool | `curl`, `wget` |

### Parallel Operations

Execute independent operations in parallel:
```
- Multiple file reads
- Independent searches
- Parallel git status/diff/log checks
```

Execute sequentially when operations depend on each other:
```
- Edit file → Commit changes
- Create directory → Write files to it
- Stage changes → Create commit
```

---

## Repository Evolution

As this repository grows, update this file to reflect:
- New directory structures
- Technology stack choices
- Testing frameworks
- Build processes
- Deployment procedures
- Team conventions

### Maintenance

Review and update CLAUDE.md:
- When project structure changes
- When adding new technologies
- When establishing new conventions
- At minimum, quarterly

---

## Questions or Issues?

For questions about this repository or AI assistant usage:
- Check existing documentation
- Review recent commits for patterns
- Consult team members
- Update this file with answers

---

**Note**: This file is meant to be a living document. Keep it updated as the project evolves to maintain its usefulness for AI assistants working on the codebase.
