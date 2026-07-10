# Git Workflow Automation for Claude Code

Create a comprehensive Git workflow system that automates branching strategies, hooks, and team collaboration patterns.

## Core Features

### 1. Workflow Setup Wizard
**Interactive Configuration:**
```
=== Git Workflow Setup ===

Select workflow type:
1. Git Flow (feature/develop/main)
2. GitHub Flow (feature/main)
3. GitLab Flow (environment branches)
4. Custom workflow

Select team size:
- Solo developer
- Small team (2-5)
- Large team (5+)

Configure protections:
[x] Require PR reviews
[x] Run tests before merge
[x] Auto-delete merged branches
[x] Enforce commit signing
```

### 2. Branch Management
**Automated Branching:**
```bash
# Generated commands
git-workflow feature start user-authentication
# Creates: feature/user-authentication
# Sets upstream, adds PR template

git-workflow hotfix start critical-bug
# Creates: hotfix/critical-bug-v2.1.1
# Auto-versioning, cherry-pick ready
```

### 3. Commit Automation
**Conventional Commits:**
```
Select commit type:
- feat: New feature
- fix: Bug fix
- docs: Documentation
- style: Formatting
- refactor: Code restructure
- test: Testing
- chore: Maintenance

Generated: feat(auth): implement OAuth2 login flow

Added:
- Ticket reference
- Co-authors
- Breaking change note
```

### 4. Git Hooks Setup
**Pre-commit Hooks:**
- Code formatting (Prettier)
- Linting (ESLint)
- Type checking (TypeScript)
- Test execution
- Secret scanning
- Commit message validation
- File size checking

**Generated .husky/pre-commit:**
```bash
#!/bin/sh
npm run format:check
npm run lint
npm run type-check
npm run test:staged
```

### 5. PR/MR Templates
**Auto-Generated Templates:**
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change

## Testing
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed

## Checklist
- [ ] Code follows style guide
- [ ] Self-review completed
- [ ] Documentation updated
```

### 6. Release Management
**Automated Releases:**
- Semantic versioning
- Changelog generation
- Tag creation
- Release notes
- Asset uploading
- Branch protection
- Rollback procedures

### 7. Team Collaboration
**Code Review Setup:**
- CODEOWNERS file
- Review assignments
- Approval rules
- Merge strategies
- Conflict resolution
- Pair programming setup

### 8. CI/CD Integration
**Pipeline Triggers:**
```yaml
# Generated workflow
on:
  pull_request:
    types: [opened, synchronize]
  push:
    branches: [main, develop]
    
jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npm ci
      - run: npm test
      - run: npm run build
```

### 9. Repository Maintenance
**Automation Scripts:**
- Stale branch cleanup
- Large file detection
- History rewriting (safely)
- Submodule management
- Archive old branches
- Update dependencies

### 10. Conflict Resolution
**Merge Helpers:**
```bash
# Smart conflict resolution
git-workflow resolve
# Interactive conflict resolver
# Shows visual diff
# Suggests resolutions
# Tests after merge
```

### 11. Configuration File
**.gitworkflow.json:**
```json
{
  "workflow": "gitflow",
  "branches": {
    "main": "main",
    "develop": "develop",
    "feature": "feature/",
    "hotfix": "hotfix/",
    "release": "release/"
  },
  "versioning": "semantic",
  "hooks": {
    "preCommit": ["lint", "test"],
    "preMerge": ["build", "test:e2e"]
  },
  "protection": {
    "requireReviews": 2,
    "dismissStale": true,
    "requireUpToDate": true
  }
}
```

## Implementation
Build with Git commands, hook management, and workflow automation patterns.