# Accessibility Audit System for Claude Code

Create a comprehensive accessibility testing tool that ensures WCAG compliance and inclusive design practices.

## Core Features

### 1. WCAG Compliance Checking
**Standards Coverage:**
- WCAG 2.1 Level A/AA/AAA
- Section 508 compliance
- ADA requirements
- ARIA best practices
- EN 301 549 (European)
- JIS X 8341 (Japanese)

### 2. Automated Testing
**Common Issues Detection:**
```
- Missing alt text on images
- Insufficient color contrast
- Missing form labels
- Keyboard navigation issues
- Missing ARIA labels
- Improper heading hierarchy
- Missing skip navigation
- Inaccessible modals/dropdowns
- Missing focus indicators
- Screen reader incompatibilities
```

### 3. Component Analysis
**React/Vue/Angular:**
- Interactive element roles
- Dynamic content announcements
- Focus management
- Live region updates
- Custom component accessibility
- Router accessibility
- Form validation messages

### 4. Interactive Report
```
=== Accessibility Audit ===

🔴 Critical (Level A) - 5 issues:
1. Images missing alt text (12 instances)
2. Form inputs without labels (3 instances)
3. No keyboard access to menu
4. Buttons without accessible names
5. Videos lacking captions

🟡 Important (Level AA) - 8 issues:
1. Color contrast 2.5:1 (needs 4.5:1)
2. Focus order illogical
3. Missing heading structure
4. No skip to main content
5. Timeout without warning

✅ Passed Checks (45):
- Page has title
- HTML lang attribute
- Unique IDs
- Valid ARIA attributes
```

### 5. Visual Testing
**Simulation Modes:**
- Color blindness types
- Low vision simulation
- Screen reader preview
- Keyboard-only navigation
- High contrast mode
- Reduced motion
- Voice control testing

### 6. Fix Generation
**Auto-Remediation:**
```javascript
// Before:
<img src="logo.png">

// After (generated):
<img src="logo.png" alt="Company logo">

// Before:
<div onclick="submit()">Submit</div>

// After (generated):
<button 
  type="submit"
  aria-label="Submit form"
  onClick={submit}
>
  Submit
</button>
```

### 7. Testing Tools
**Integration:**
- axe-core engine
- Pa11y testing
- WAVE API
- Lighthouse audits
- NVDA/JAWS testing
- VoiceOver testing
- Manual testing checklists

### 8. Reporting Features
**Documentation:**
- Executive summary
- Developer checklist
- Issue priority matrix
- Fix implementation guide
- Testing evidence
- Compliance certificate
- Progress tracking

### 9. CI/CD Integration
```yaml
# GitHub Action Example
- name: Accessibility Check
  uses: ./.claude/accessibility-audit
  with:
    level: 'AA'
    failOnError: true
    reportPath: './a11y-report.html'
```

### 10. Configuration
```json
{
  "accessibility": {
    "standard": "WCAG21AA",
    "ignore": ["color-contrast"],
    "includeWarnings": true,
    "viewports": ["mobile", "desktop"],
    "customRules": "./a11y-rules.json",
    "autoFix": true,
    "reportFormat": "html"
  }
}
```

## Implementation
Build with accessibility testing libraries, WCAG guidelines, and automated fix generation.