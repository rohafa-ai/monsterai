# CLAUDE.md - AI Assistant Guide for monsterai

This document provides essential context for AI assistants working with the monsterai codebase.

## Repository Overview

**Project Name:** monsterai
**Repository:** rohafa-ai/monsterai
**Status:** New project - initial setup in progress

## Project Structure

```
monsterai/
├── CLAUDE.md          # This file - AI assistant guidelines
└── (project files to be added)
```

*This section will be updated as the project structure develops.*

## Development Setup

### Prerequisites

- Git

### Getting Started

```bash
# Clone the repository
git clone <repository-url>
cd monsterai

# Additional setup steps to be added as the project develops
```

## Development Workflow

### Branch Naming Conventions

- Feature branches: `feature/<description>`
- Bug fixes: `fix/<description>`
- Claude AI branches: `claude/<description>-<session-id>`

### Commit Message Guidelines

Use clear, descriptive commit messages:
- Start with a verb (Add, Fix, Update, Remove, Refactor)
- Keep the first line under 72 characters
- Add a blank line before detailed description if needed

Examples:
```
Add initial project structure
Fix authentication error handling
Update README with setup instructions
```

### Code Review Process

1. Create a feature branch from main
2. Make changes and commit
3. Push and create a pull request
4. Request review from team members
5. Address feedback and merge when approved

## Coding Conventions

### General Guidelines

- Write clean, readable code with meaningful variable names
- Add comments only for complex logic that isn't self-evident
- Follow the principle of least surprise
- Keep functions focused and single-purpose
- Avoid premature optimization

### Testing

- Write tests for new features
- Ensure existing tests pass before committing
- Add tests when fixing bugs to prevent regression

## AI Assistant Guidelines

### When Working on This Repository

1. **Read before modifying**: Always read files before suggesting changes
2. **Understand context**: Explore related files to understand the broader context
3. **Minimal changes**: Make only the changes requested; avoid over-engineering
4. **Preserve style**: Match existing code style and conventions
5. **Test awareness**: Consider test implications for any changes

### Common Tasks

#### Adding New Features
1. Understand the existing architecture
2. Plan the implementation
3. Write the feature code
4. Add appropriate tests
5. Update documentation if needed

#### Fixing Bugs
1. Reproduce and understand the issue
2. Find the root cause
3. Implement the fix
4. Add a regression test
5. Verify the fix doesn't break other functionality

#### Refactoring
1. Ensure comprehensive test coverage exists
2. Make incremental changes
3. Verify tests pass after each change
4. Keep commits atomic and focused

## Key Files Reference

| File | Purpose |
|------|---------|
| `CLAUDE.md` | AI assistant guidelines and project context |
| *(to be populated)* | |

## Build and Test Commands

*Commands will be added as the project develops.*

```bash
# Placeholder for common commands
# npm install / pip install / cargo build
# npm test / pytest / cargo test
# npm run build / etc.
```

## Troubleshooting

### Common Issues

*This section will be populated with common issues and solutions as they arise.*

## Additional Resources

- [Project Documentation](./docs/) *(to be created)*
- [Contributing Guidelines](./CONTRIBUTING.md) *(to be created)*

---

*Last updated: 2025-11-25*
*This document should be updated as the project evolves.*
