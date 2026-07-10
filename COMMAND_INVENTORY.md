# Command Inventory Across Projects

## Base Commands (termtools/claude-code-commands)
Current directory serving as the base reference for all commands.

### Available Commands:
1. **accessibility-audit.md** - Accessibility testing and compliance checking
2. **ci-builder.md** - CI/CD pipeline setup and configuration
3. **component-builder.md** - Component generation and scaffolding
4. **dependency-audit.md** - Dependency vulnerability scanning
5. **deploy-system.md** - Deployment workflow automation
6. **env-setup.md** - Environment configuration helper
7. **find-issues-system.md** - Code issue detection and analysis
8. **fix-typescript-system.md** - TypeScript error resolution
9. **git-workflow.md** - Git workflow automation
10. **performance-check.md** - Performance analysis and optimization
11. **prelaunch-check-system.md** - Pre-launch validation suite
12. **quick-learn-system.md** - Project understanding accelerator
13. **security-scan.md** - Security vulnerability scanning
14. **tasks-system.md** - Task management and tracking
15. **test-writer.md** - Automated test generation

---

## Project Comparison Matrix

| Command | Base (termtools) | flipvo.com | nuvorank.com | Notes |
|---------|-----------------|------------|--------------|-------|
| **Accessibility Audit** | ✅ accessibility-audit.md | ❌ | ❌ | Missing in both projects |
| **CI/CD Builder** | ✅ ci-builder.md | ❌ | ❌ | Missing in both projects |
| **Component Builder** | ✅ component-builder.md | ❌ | ❌ | Missing in both projects |
| **Dependency Audit** | ✅ dependency-audit.md | ❌ | ❌ | Missing in both projects |
| **Deploy System** | ✅ deploy-system.md | ✅ deploy-check.md | ✅ deploy.md + deploy.js | Different implementations |
| **Environment Setup** | ✅ env-setup.md | ❌ | ❌ | Missing in both projects |
| **Find Issues** | ✅ find-issues-system.md | ❌ | ✅ find-issues.md | Missing in flipvo |
| **Fix TypeScript** | ✅ fix-typescript-system.md | ✅ fix-typescript.md | ✅ fix-typescript.md | Present in all |
| **Git Workflow** | ✅ git-workflow.md | ❌ | ❌ | Missing in both projects |
| **Performance Check** | ✅ performance-check.md | ✅ optimize-performance.md | ✅ optimize-performance.md | Different names |
| **Prelaunch Check** | ✅ prelaunch-check-system.md | ❌ | ✅ prelaunch-*.md/js | Complex suite in nuvorank |
| **Quick Learn** | ✅ quick-learn-system.md | ✅ quick-learn.md/full.md | ✅ quick-learn.md/full.md | Variations exist |
| **Security Scan** | ✅ security-scan.md | ✅ audit-security.md | ✅ audit-security.md | Different names |
| **Tasks System** | ✅ tasks-system.md | ✅ tasks.md | ✅ tasks.md | Present in all |
| **Test Writer** | ✅ test-writer.md | ❌ | ❌ | Missing in both projects |

---

## Project-Specific Commands

### flipvo.com Unique Commands:
- **analyze-flows.md** - Workflow analysis tool
- **catchup.md** - Project status catch-up
- **docs-review.md** - Documentation review
- **find-refactors.md** - Refactoring opportunities finder
- **focus-backend.md** - Backend-focused development
- **focus-frontend.md** - Frontend-focused development
- **refactor-scout.md** - Refactoring analysis
- **review-architecture.md** - Architecture review
- **test-coverage.md** - Test coverage analysis

### nuvorank.com Unique Commands:
- **catchup.md** - Project status catch-up
- **docs-review.md** - Documentation review
- **find-refactors.md** - Refactoring opportunities
- **focus-backend.md** - Backend-focused development
- **focus-frontend.md** - Frontend-focused development
- **refactor-scout.md** - Refactoring analysis
- **review-architecture.md** - Architecture review
- **test-coverage.md** - Test coverage analysis
- **test-mcp.md** - MCP testing tool
- **Prelaunch Suite** (JavaScript implementations):
  - prelaunch-menu.js
  - prelaunch-quick.js
  - prelaunch-standard.js
  - prelaunch-thorough.js

---

## Commands to Add to Projects

### For flipvo.com (9 missing from base):
1. ✨ **accessibility-audit.md** - Critical for web accessibility
2. ✨ **ci-builder.md** - For CI/CD automation
3. ✨ **component-builder.md** - Component scaffolding
4. ✨ **dependency-audit.md** - Security vulnerability checking
5. ✨ **env-setup.md** - Environment configuration
6. ✨ **find-issues-system.md** - Code quality analysis
7. ✨ **git-workflow.md** - Git automation
8. ✨ **prelaunch-check-system.md** - Pre-deployment validation
9. ✨ **test-writer.md** - Test generation

### For nuvorank.com (7 missing from base):
1. ✨ **accessibility-audit.md** - Web accessibility compliance
2. ✨ **ci-builder.md** - CI/CD pipeline setup
3. ✨ **component-builder.md** - Component generation
4. ✨ **dependency-audit.md** - Dependency security
5. ✨ **env-setup.md** - Environment management
6. ✨ **git-workflow.md** - Git workflow automation
7. ✨ **test-writer.md** - Automated test creation

---

## Recommendations

### Standardization Strategy:
1. **Use termtools/claude-code-commands as the master repository** for all command prompts
2. **Sync common commands** across all projects with consistent naming
3. **Preserve project-specific commands** that add unique value
4. **Create a deployment script** to copy relevant commands to each project

### Priority Commands to Standardize:
1. **High Priority** (Security & Quality):
   - dependency-audit.md
   - accessibility-audit.md
   - find-issues-system.md

2. **Medium Priority** (Development Efficiency):
   - component-builder.md
   - test-writer.md
   - git-workflow.md

3. **Lower Priority** (Nice to Have):
   - ci-builder.md
   - env-setup.md

### Next Steps:
1. Copy missing essential commands from base to both projects
2. Standardize naming conventions (e.g., audit-security.md → security-scan.md)
3. Create a sync script to maintain consistency
4. Document command usage patterns for each project