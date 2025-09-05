# Build a Complete Interactive Refactor Scout System for Claude Code

Create a sophisticated refactor scout that automatically detects code quality issues and provides an interactive fixing experience. This system should be production-ready with comprehensive detection algorithms, decision tracking, and seamless Claude Code integration.

## Core System Architecture

### 1. File Structure to Create
```
.claude/
├── commands/
│   ├── refactor-scout.md (documentation)
│   └── handlers/
│       └── refactor-scout.js (main implementation)
└── refactor-tracking.json (persistent state)
```

### 2. Command Documentation (refactor-scout.md)
Create comprehensive documentation explaining:
- Interactive session workflow (default behavior)
- All command options (--scan, --list, --apply, --skip, --stats, --reset)
- Example usage patterns with sample outputs
- Detection categories and safety guarantees
- Risk assessment levels (no-brainer only)
- Integration with TypeScript compilation checks

### 3. Core Implementation (refactor-scout.js)
Build a Node.js class-based system with these capabilities:

**RefactorScout Class Structure:**
- Constructor: Initialize tracking file paths and load existing data
- `loadTracking()`: Parse JSON state or create default structure
- `saveTracking()`: Persist state with timestamps
- `scan()`: Main detection engine that finds all opportunities
- `displayOpportunitiesInteractive()`: Present top 3 prioritized fixes
- `scanAndStartSession()`: Default interactive mode entry point

**Detection Algorithms (implement each):**
1. **Magic Numbers Detection**:
   - Scan for hardcoded setTimeout/setInterval values
   - Find repeated numeric constants (>3 occurrences)
   - Suggest meaningful constant names
   - Track file locations and usage counts

2. **Toast/Timer Bug Detection**:
   - Look for unreasonably large timeout values (>60000ms)
   - Detect toast timeouts that prevent dismissal
   - Flag user experience issues

3. **Unused Props/Imports Detection**:
   - Parse TypeScript interfaces for unused parameters
   - Find imported modules never referenced
   - Detect destructured props that aren't used

4. **Console Statement Cleanup**:
   - Find console.log, console.error in production code
   - Count occurrences per file
   - Suggest proper logging alternatives

5. **API Inconsistency Detection**:
   - Find window.location usage patterns
   - Detect mixed API patterns (>5 different approaches)
   - Suggest utility function consolidation

6. **Type Improvement Detection**:
   - Find 'any' types that can be specific
   - Locate error handlers with loose typing
   - Suggest proper TypeScript interfaces

**Interactive Session Logic:**
- Default mode: scan → prioritize → present top 3 → await user input
- Support natural language commands: "fix 1", "skip 2", "fix all trivial"
- Batch operations for safe changes
- Real-time application of fixes with git tracking

**File Scanning Implementation:**
- Recursive directory traversal of frontend code
- File type filtering (.tsx, .ts, .js, .jsx)
- Line-by-line analysis with regex patterns
- AST parsing for accurate detection
- Path resolution for import analysis

### 4. Tracking System (refactor-tracking.json)
Design comprehensive state management:

```json
{
  "version": "1.0.0",
  "lastScan": "ISO timestamp",
  "opportunities": [
    {
      "id": "unique integer",
      "category": "magic-numbers|bug-fix|unused-code|production-cleanup|api-consistency|type-improvements",
      "title": "Human readable title",
      "description": "Detailed explanation",
      "files": ["array of affected file paths"],
      "risk": "no-brainer|low-risk|medium-risk",
      "effort": "trivial|low|medium",
      "fix": "Suggested fix description",
      "autoFixable": "boolean flag",
      "priority": "calculated score"
    }
  ],
  "applied": ["array of applied opportunity IDs"],
  "skipped": ["array of skipped opportunity IDs"],
  "statistics": {
    "totalFound": "number",
    "totalApplied": "number", 
    "totalSkipped": "number",
    "lastUpdate": "ISO timestamp",
    "successRate": "calculated percentage"
  },
  "settings": {
    "autoApplySafe": "boolean",
    "skipCategories": ["array of categories to ignore"],
    "riskThreshold": "no-brainer-only|include-low-risk",
    "frontendPath": "configurable scan directory"
  }
}
```

### 5. Command Line Interface
Implement full CLI with argument parsing:
- No args: Interactive session (default)
- `--scan`: Scan only, no interaction
- `--list`: Display current opportunities
- `--apply <ids>`: Apply specific fixes by ID
- `--skip <ids>`: Skip specific opportunities
- `--stats`: Show statistics dashboard
- `--reset`: Clear all tracking data

### 6. Safety & Quality Features
**Risk Assessment:**
- TypeScript compilation verification
- No logic changes, only cleanup/consistency
- All changes must be reversible
- Clear risk level marking

**Error Handling:**
- Graceful handling of file read failures
- JSON parsing error recovery
- Invalid file path handling
- Permission error management

**Performance Optimization:**
- Efficient file scanning algorithms
- Caching of expensive operations
- Progress indication for large codebases
- Memory management for large file sets

### 7. Integration Requirements
**Claude Code Integration:**
- Proper slash command registration
- Help text integration
- Error reporting to Claude Code console
- Respect Claude Code's file access patterns

**Git Integration:**
- All changes should be git-trackable
- Provide commit message suggestions
- Support rollback operations
- Preserve git history integrity

### 8. Advanced Features
**Batch Operations:**
- "fix all trivial" command support
- Smart grouping of related changes
- Dependency-aware fix ordering
- Rollback capability for batch operations

**Reporting:**
- Detailed statistics dashboard
- Progress tracking over time
- Impact measurement
- Success rate analytics

**Configuration:**
- User preferences for detection sensitivity
- Custom detection rules
- Project-specific overrides
- Team sharing capabilities

### 9. Testing & Validation
Include basic validation:
- Verify file creation works
- Test JSON parsing/serialization
- Validate detection algorithms with sample code
- Ensure command line argument parsing works

### 10. Documentation Integration
The system should integrate with existing documentation patterns and provide clear help text for users unfamiliar with the tool.

## Implementation Notes
- Use modern JavaScript/Node.js features
- Follow existing code style in the project
- Include comprehensive error messages
- Make the system extensible for future detection rules
- Ensure cross-platform compatibility
- Optimize for developer experience and speed

Build this as a complete, production-ready system that feels native to Claude Code and provides immediate value through interactive code quality improvements.