# Interactive React Component Builder for Claude Code

Create a powerful component generation system that creates production-ready React components with TypeScript, tests, and documentation through an interactive CLI experience.

## Core System Architecture

### 1. File Structure to Create
```
.claude/
├── commands/
│   ├── component-builder.md (documentation)
│   └── handlers/
│       └── component-builder.js (main implementation)
└── templates/
    └── components/ (component templates)
```

### 2. Interactive Component Builder Features

**Component Type Selection:**
- Functional Component (default)
- Class Component
- Custom Hook
- Higher-Order Component (HOC)
- Context Provider
- Layout Component

**Interactive Questions Flow:**
1. Component name? (PascalCase validation)
2. Component type? (list selection)
3. Include TypeScript? (Y/n)
4. Include props interface? (Y/n)
5. Include state management? (none/useState/useReducer/context)
6. Include lifecycle hooks? (multi-select)
7. Include styling? (CSS/SCSS/styled-components/CSS Modules/Tailwind)
8. Generate test file? (Y/n)
9. Generate Storybook story? (Y/n)
10. Component directory path? (auto-suggest based on project structure)

### 3. Core Implementation (component-builder.js)

**ComponentBuilder Class Structure:**
```javascript
class ComponentBuilder {
  constructor() {
    this.projectRoot = process.cwd()
    this.config = this.loadProjectConfig()
    this.templates = this.loadTemplates()
  }
  
  async startInteractiveSession() {
    // Main entry point for interactive mode
  }
  
  async gatherComponentRequirements() {
    // Interactive prompts using inquirer or readline
  }
  
  detectProjectStructure() {
    // Auto-detect React setup, TypeScript config, test framework
  }
  
  generateComponent(config) {
    // Generate component based on requirements
  }
  
  generateTests(componentName, props) {
    // Generate corresponding test file
  }
  
  generateStory(componentName, props) {
    // Generate Storybook story
  }
  
  updateIndexExports() {
    // Update barrel exports if they exist
  }
}
```

### 4. Template Generation System

**Base Component Template:**
```typescript
import React from 'react'
{{#if hasProps}}
import { {{componentName}}Props } from './types'
{{/if}}
{{#if hasStyles}}
import styles from './{{componentName}}.module.css'
{{/if}}

{{#if hasProps}}
interface {{componentName}}Props {
  // Define your props here
}
{{/if}}

export const {{componentName}}: React.FC<{{componentName}}Props> = ({
  // Destructure props here
}) => {
  {{#if hasState}}
  const [state, setState] = useState(initialState)
  {{/if}}
  
  {{#if hasEffects}}
  useEffect(() => {
    // Side effects here
  }, [])
  {{/if}}
  
  return (
    <div className={styles.container}>
      {/* Component content */}
    </div>
  )
}
```

### 5. Smart Detection Features

**Project Analysis:**
- Detect existing component patterns
- Find test framework (Jest/Vitest/Testing Library)
- Identify styling approach
- Locate component directories
- Check for TypeScript configuration
- Detect Storybook setup
- Find ESLint/Prettier configs

**Import Management:**
- Auto-detect available libraries
- Suggest common imports
- Add necessary dependencies to package.json
- Update tsconfig paths if needed

### 6. Advanced Features

**Prop Generation:**
- Interactive prop builder
- Type selection (string/number/boolean/object/function)
- Required/optional flags
- Default values
- JSDoc comments
- PropTypes or TypeScript interfaces

**State Management Integration:**
- useState hook setup
- useReducer with actions/reducer
- Context API boilerplate
- Redux/MobX integration
- Zustand store creation

**Hook Generation:**
- Custom hook templates
- Common patterns (useFetch, useLocalStorage, useDebounce)
- Hook testing utilities
- Documentation generation

### 7. Test File Generation

**Test Template:**
```typescript
import { render, screen, fireEvent } from '@testing-library/react'
import { {{componentName}} } from './{{componentName}}'

describe('{{componentName}}', () => {
  it('renders without crashing', () => {
    render(<{{componentName}} />)
  })
  
  {{#each props}}
  it('handles {{this.name}} prop correctly', () => {
    // Test implementation
  })
  {{/each}}
})
```

### 8. File Organization

**Generated Structure:**
```
src/components/
└── MyComponent/
    ├── index.ts (barrel export)
    ├── MyComponent.tsx
    ├── MyComponent.test.tsx
    ├── MyComponent.stories.tsx
    ├── MyComponent.module.css
    ├── types.ts
    └── README.md
```

### 9. Command Line Interface

**Commands:**
- No args: Interactive mode (default)
- `--name <name>`: Specify component name
- `--type <type>`: Component type
- `--path <path>`: Output directory
- `--no-test`: Skip test generation
- `--no-story`: Skip Storybook story
- `--template <name>`: Use specific template
- `--list-templates`: Show available templates

### 10. Quality Assurance

**Validation:**
- Component name validation (PascalCase)
- Path existence checking
- Duplicate component detection
- Import verification
- TypeScript compilation check

**Code Formatting:**
- Auto-format with Prettier if available
- Apply ESLint fixes
- Organize imports
- Add file headers if configured

### 11. Integration Features

**IDE Integration:**
- VS Code snippet generation
- Component catalog update
- Documentation generation
- Auto-open created files

**Git Integration:**
- Stage generated files
- Suggest commit message
- Update .gitignore if needed

### 12. Configuration

**Project Config (.claude/component-builder.config.json):**
```json
{
  "defaultType": "functional",
  "defaultPath": "src/components",
  "includeTests": true,
  "includeStories": false,
  "typescript": true,
  "styling": "css-modules",
  "templates": {
    "custom": "./templates/my-component.hbs"
  },
  "naming": {
    "component": "PascalCase",
    "files": "PascalCase",
    "directories": "PascalCase"
  }
}
```

## Implementation Notes

- Use modern Node.js with ES modules
- Support both JavaScript and TypeScript projects
- Integrate with existing build tools
- Provide helpful error messages
- Make templates customizable
- Ensure cross-platform compatibility
- Optimize for developer experience

Build this as a comprehensive component generation system that accelerates React development while maintaining code quality and consistency.