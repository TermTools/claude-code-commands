# TypeScript Error Resolution System for Claude Code

Build an intelligent TypeScript fixing system that automatically resolves type errors, improves type safety, and migrates JavaScript to TypeScript.

## Core System Architecture

### 1. File Structure
```
.claude/
├── commands/
│   ├── fix-typescript.md
│   └── handlers/
│       └── fix-typescript.js
└── typescript/
    ├── error-cache.json
    ├── type-improvements.json
    └── migration-progress.json
```

### 2. TypeScript Error Fixer

```javascript
class TypeScriptFixer {
  async analyzeAndFix() {
    console.log('🔧 TypeScript Error Resolution System\n')
    
    const operations = [
      { name: 'Compile & Detect Errors', handler: this.compileAndDetect },
      { name: 'Categorize Issues', handler: this.categorizeErrors },
      { name: 'Generate Fixes', handler: this.generateFixes },
      { name: 'Apply Solutions', handler: this.applySolutions },
      { name: 'Verify Compilation', handler: this.verifyFixes }
    ]
    
    for (const op of operations) {
      const result = await op.handler.call(this)
      if (!result.success) break
    }
  }

  async compileAndDetect() {
    const tsc = spawn('tsc', ['--noEmit', '--pretty', 'false'])
    const errors = []
    
    tsc.stderr.on('data', (data) => {
      const parsed = this.parseTypeScriptError(data.toString())
      if (parsed) errors.push(parsed)
    })
    
    return new Promise((resolve) => {
      tsc.on('close', (code) => {
        resolve({
          success: true,
          errors: this.groupErrorsByType(errors),
          totalErrors: errors.length
        })
      })
    })
  }

  parseTypeScriptError(output) {
    const errorRegex = /(.+)\((\d+),(\d+)\): error (TS\d+): (.+)/
    const match = output.match(errorRegex)
    
    if (match) {
      return {
        file: match[1],
        line: parseInt(match[2]),
        column: parseInt(match[3]),
        code: match[4],
        message: match[5],
        rawOutput: output
      }
    }
  }
}
```

### 3. Error Categories & Auto-Fixes

```javascript
const errorFixStrategies = {
  // Missing Type Annotations
  'TS7006': { // Parameter implicitly has 'any' type
    name: 'Missing Parameter Type',
    autoFix: async (error, code) => {
      const inferredType = await this.inferType(error.context)
      return code.replace(
        /(\w+)(?=\s*[,)])/,
        `$1: ${inferredType}`
      )
    }
  },
  
  // Property Does Not Exist
  'TS2339': {
    name: 'Property Does Not Exist',
    autoFix: async (error, code) => {
      // Add optional chaining
      return code.replace(
        /(\w+)\.(\w+)/,
        '$1?.$2'
      )
    }
  },
  
  // Type Assertion Needed
  'TS2345': {
    name: 'Argument Type Mismatch',
    autoFix: async (error, code) => {
      const expectedType = this.extractExpectedType(error.message)
      return `${code} as ${expectedType}`
    }
  },
  
  // Cannot find module
  'TS2307': {
    name: 'Missing Module Declaration',
    autoFix: async (error) => {
      await this.createModuleDeclaration(error.module)
    }
  }
}
```

### 4. Type Inference Engine

```javascript
class TypeInferenceEngine {
  async inferType(context) {
    // Analyze usage patterns
    const usageAnalysis = await this.analyzeUsage(context)
    
    if (usageAnalysis.isNumeric) return 'number'
    if (usageAnalysis.isString) return 'string'
    if (usageAnalysis.isBoolean) return 'boolean'
    if (usageAnalysis.isArray) {
      const elementType = await this.inferArrayType(context)
      return `${elementType}[]`
    }
    if (usageAnalysis.isObject) {
      return await this.generateInterface(context)
    }
    
    return 'unknown'
  }

  async generateInterface(objectUsage) {
    const properties = await this.extractProperties(objectUsage)
    
    const interfaceDef = `interface ${this.generateInterfaceName()} {
${properties.map(p => `  ${p.name}${p.optional ? '?' : ''}: ${p.type};`).join('\n')}
}`
    
    return interfaceDef
  }
}
```

### 5. Interactive Fix Mode

```javascript
class InteractiveTypeScriptFixer {
  async startInteractiveSession(errors) {
    console.log(`
╔═══════════════════════════════════════════════════════╗
║           TYPESCRIPT ERROR RESOLUTION                 ║
╠═══════════════════════════════════════════════════════╣
║                                                       ║
║  Total Errors: ${errors.length.toString().padEnd(38)}║
║  Auto-fixable: ${errors.filter(e => e.autoFixable).length.toString().padEnd(38)}║
║                                                       ║
╠═══════════════════════════════════════════════════════╣
║                    TOP ERRORS                        ║
╠═══════════════════════════════════════════════════════╣
${this.renderTopErrors(errors.slice(0, 5))}
╚═══════════════════════════════════════════════════════╝

Actions: [A]uto-fix All | [I]nteractive | [G]roup by Type | [S]kip
    `)
    
    const choice = await this.getUserChoice()
    
    switch(choice) {
      case 'A':
        await this.autoFixAll(errors)
        break
      case 'I':
        await this.interactiveFixMode(errors)
        break
      case 'G':
        await this.displayGroupedErrors(errors)
        break
    }
  }

  async interactiveFixMode(errors) {
    for (const error of errors) {
      console.clear()
      console.log(`\n📍 ${error.file}:${error.line}:${error.column}`)
      console.log(`Error ${error.code}: ${error.message}\n`)
      
      console.log('Current code:')
      console.log(this.highlightCode(error.context))
      
      if (error.autoFixable) {
        console.log('\nSuggested fix:')
        console.log(this.highlightCode(error.suggestedFix))
        
        const action = await this.prompt('[A]pply | [E]dit | [S]kip | [Q]uit: ')
        
        if (action === 'A') {
          await this.applyFix(error)
        } else if (action === 'E') {
          const customFix = await this.getCustomFix()
          await this.applyCustomFix(error, customFix)
        }
      }
    }
  }
}
```

### 6. JavaScript to TypeScript Migration

```javascript
class JSToTSMigrator {
  async migrateProject(options = {}) {
    const {
      incremental = true,
      strictMode = false,
      preserveJSDoc = true
    } = options
    
    console.log('🔄 Starting JavaScript to TypeScript migration\n')
    
    const files = await this.getJavaScriptFiles()
    const migrationPlan = await this.createMigrationPlan(files)
    
    for (const file of migrationPlan.files) {
      await this.migrateFile(file, { strictMode, preserveJSDoc })
    }
  }

  async migrateFile(filePath, options) {
    const content = await fs.readFile(filePath, 'utf-8')
    
    let migrated = content
    
    // Add type imports
    migrated = this.addTypeImports(migrated)
    
    // Convert functions
    migrated = await this.convertFunctions(migrated)
    
    // Add interfaces
    migrated = await this.generateInterfaces(migrated)
    
    // Convert class components
    migrated = await this.convertClasses(migrated)
    
    // Add return types
    migrated = await this.addReturnTypes(migrated)
    
    // Rename to .ts/.tsx
    const newPath = filePath.replace(/\.jsx?$/, filePath.includes('jsx') ? '.tsx' : '.ts')
    
    await fs.writeFile(newPath, migrated)
    await fs.unlink(filePath) // Remove old file
  }
}
```

### 7. Type Improvement Suggestions

```javascript
class TypeImprovementAnalyzer {
  async analyzeTypeQuality() {
    const improvements = []
    
    // Find 'any' types
    const anyTypes = await this.findAnyTypes()
    improvements.push(...anyTypes.map(a => ({
      type: 'replace-any',
      severity: 'medium',
      location: a.location,
      suggestion: this.suggestSpecificType(a)
    })))
    
    // Find missing generics
    const missingGenerics = await this.findMissingGenerics()
    improvements.push(...missingGenerics)
    
    // Find union types that could be enums
    const unionToEnum = await this.findUnionToEnumOpportunities()
    improvements.push(...unionToEnum)
    
    // Find missing readonly modifiers
    const missingReadonly = await this.findMissingReadonly()
    improvements.push(...missingReadonly)
    
    return improvements
  }

  async suggestStricterTypes() {
    return {
      'unknown-to-specific': await this.findUnknownTypes(),
      'widen-to-narrow': await this.findWideTypes(),
      'literal-types': await this.suggestLiteralTypes(),
      'discriminated-unions': await this.suggestDiscriminatedUnions()
    }
  }
}
```

### 8. Real-time Type Checking

```javascript
class RealtimeTypeChecker {
  async enableRealtimeChecking() {
    const watcher = chokidar.watch('**/*.{ts,tsx}', {
      persistent: true,
      ignoreInitial: true
    })
    
    watcher.on('change', async (path) => {
      const errors = await this.quickTypeCheck(path)
      
      if (errors.length > 0) {
        console.log(`\n⚠️ TypeScript errors in ${path}:`)
        errors.forEach(e => {
          console.log(`  Line ${e.line}: ${e.message}`)
        })
        
        if (errors.some(e => e.autoFixable)) {
          console.log('\n💡 Auto-fixes available. Run fix-typescript to apply.')
        }
      }
    })
  }
}
```

### 9. Configuration

```json
{
  "typescript": {
    "autoFix": {
      "enabled": true,
      "onSave": true,
      "categories": ["missing-types", "any-types", "assertions"]
    },
    "strictness": {
      "noImplicitAny": true,
      "strictNullChecks": true,
      "noUnusedParameters": true
    },
    "migration": {
      "incremental": true,
      "preserveComments": true,
      "generateTests": true
    }
  }
}
```

## Implementation Notes

Build this as a comprehensive TypeScript improvement system that makes codebases more type-safe and maintainable.