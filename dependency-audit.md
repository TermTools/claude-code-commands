# Dependency Audit & Management System for Claude Code

Create a comprehensive dependency auditing tool that checks for vulnerabilities, outdated packages, and optimization opportunities.

## Core Features

### 1. Security Scanning
**Vulnerability Detection:**
- CVE database checking
- npm audit integration
- Snyk vulnerability database
- OWASP dependency check
- License compliance scanning
- Known exploit detection
- Supply chain attack detection

### 2. Update Management
**Smart Updates:**
- Semantic versioning analysis
- Breaking change detection
- Changelog summarization
- Update impact assessment
- Batch update strategies
- Rollback planning
- Dependency graph visualization

### 3. Performance Analysis
**Bundle Optimization:**
- Bundle size analysis
- Duplicate dependency detection
- Tree-shaking opportunities
- Lazy loading candidates
- Alternative package suggestions
- Unused dependency removal
- Sub-dependency optimization

### 4. Interactive Dashboard
```
=== Dependency Audit Report ===

Critical Issues (3):
❌ lodash@3.10.1 - High severity vulnerability (CVE-2021-23337)
❌ webpack@4.0.0 - 127 vulnerabilities, 45 high severity
❌ react-scripts@3.0.0 - Outdated by 2 major versions

Warnings (5):
⚠️ moment.js - Large bundle size (67kb), consider date-fns
⚠️ axios@0.19.0 - Minor update available (0.19.0 → 0.27.2)
⚠️ Duplicate: webpack (3 versions detected)

Optimization Opportunities:
💡 Remove unused: @types/jest (no test files found)
💡 Replace lodash with lodash-es for better tree-shaking
💡 5 devDependencies in production build
```

### 5. Auto-Fix Capabilities
- Generate update commands
- Create migration scripts
- Update lock files
- Fix audit issues
- Remove duplicates
- Clean cache
- Reinstall packages

### 6. Monitoring Features
**Continuous Monitoring:**
- Scheduled scans
- CI/CD integration
- Slack/email alerts
- GitHub security advisories
- Update PR generation
- Dependency drift tracking
- License change detection

### 7. Reporting
**Export Formats:**
- HTML dashboard
- JSON report
- Markdown summary
- CSV for spreadsheets
- SARIF for IDEs
- JUnit XML
- Custom templates

### 8. Configuration
```json
{
  "audit": {
    "severity": "moderate",
    "autoFix": true,
    "exclude": ["dev-dependencies"],
    "allowedLicenses": ["MIT", "Apache-2.0"],
    "maxBundleSize": "500kb",
    "updateStrategy": "conservative"
  }
}
```

## Implementation
Build with npm/yarn/pnpm APIs, vulnerability databases, and bundle analyzers.