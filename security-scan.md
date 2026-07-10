# Security Scanner for Claude Code

Create a comprehensive security scanning system that identifies vulnerabilities, misconfigurations, and security anti-patterns in codebases.

## Core Features

### 1. Vulnerability Detection
**OWASP Top 10 Scanning:**
- SQL Injection patterns
- XSS vulnerabilities
- CSRF token validation
- Insecure deserialization
- Authentication flaws
- Sensitive data exposure
- XXE injection risks
- Broken access control
- Security misconfigurations
- Insufficient logging

### 2. Code Pattern Analysis
**Security Anti-Patterns:**
```javascript
// Detected Issues:
- Hardcoded secrets/API keys
- Weak cryptography (MD5/SHA1)
- eval() and Function() usage
- Unsafe regex (ReDoS)
- Command injection risks
- Path traversal vulnerabilities
- Insecure random generation
- Missing input validation
- Open redirects
- CORS misconfigurations
```

### 3. Framework-Specific Checks
**React Security:**
- dangerouslySetInnerHTML usage
- Missing CSP headers
- Unvalidated props
- State exposure risks

**Node.js Security:**
- Prototype pollution
- Event loop blocking
- Unhandled promises
- Process spawning risks

**API Security:**
- Missing rate limiting
- No authentication
- Exposed endpoints
- Missing HTTPS enforcement

### 4. Secret Detection
**Scanning Patterns:**
- API keys (AWS, Azure, GCP)
- Database credentials
- JWT secrets
- OAuth tokens
- Webhook URLs
- Private keys
- Password patterns
- Connection strings

### 5. Interactive Report
```
=== Security Scan Results ===

🔴 Critical (2):
1. Hardcoded AWS credentials in config.js:45
2. SQL injection in userController.js:78

🟡 High (5):
1. XSS vulnerability in renderHTML():122
2. Missing CSRF protection on /api/delete
3. Weak password hashing (MD5) in auth.js
4. eval() usage in processData():89
5. Exposed .env file in repository

🟢 Medium (8):
[Additional findings...]

Suggested Fixes:
→ Move credentials to environment variables
→ Use parameterized queries
→ Implement CSP headers
→ Add input validation
```

### 6. Auto-Remediation
**Fix Generation:**
- Generate secure code replacements
- Add validation functions
- Implement sanitization
- Configure security headers
- Create .gitignore rules
- Generate security policies

### 7. Compliance Checking
**Standards:**
- PCI DSS requirements
- GDPR compliance
- HIPAA standards
- SOC 2 controls
- ISO 27001
- NIST guidelines

### 8. CI/CD Integration
**Pipeline Security:**
- Pre-commit hooks
- PR security checks
- Build-time scanning
- Container scanning
- Dependency checking
- Infrastructure as Code scanning

### 9. Configuration
```json
{
  "security": {
    "severity": "medium",
    "scanners": ["secrets", "vulnerabilities", "dependencies"],
    "exclude": ["test/", "node_modules/"],
    "customRules": "./security-rules.json",
    "autoFix": false,
    "failOnCritical": true
  }
}
```

## Implementation
Build with static analysis, regex patterns, AST parsing, and security rule engines.