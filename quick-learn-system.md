# Rapid Codebase Learning System for Claude Code

Build an intelligent system that quickly analyzes and learns codebases, providing instant understanding of architecture, patterns, and key components.

## Core System Architecture

### 1. Quick Learn Implementation

```javascript
class QuickLearnSystem {
  async analyzeCodebase() {
    console.log('🧠 Quick Learn - Rapid Codebase Analysis\n')
    
    const analysis = {
      overview: await this.getProjectOverview(),
      architecture: await this.analyzeArchitecture(),
      keyFiles: await this.identifyKeyFiles(),
      patterns: await this.detectPatterns(),
      dependencies: await this.analyzeDependencies(),
      dataFlow: await this.traceDataFlow(),
      entryPoints: await this.findEntryPoints()
    }
    
    await this.generateSummary(analysis)
    await this.createMentalModel(analysis)
    
    return analysis
  }

  async getProjectOverview() {
    return {
      type: await this.detectProjectType(), // React, Vue, Node, etc
      size: await this.calculateProjectSize(),
      languages: await this.detectLanguages(),
      framework: await this.detectFrameworks(),
      structure: await this.analyzeDirectoryStructure()
    }
  }
}
```

### 2. Interactive Learning Mode

```javascript
class InteractiveLearning {
  async startSession() {
    console.log(`
╔═══════════════════════════════════════════════════════╗
║             QUICK LEARN - CODEBASE ANALYSIS          ║
╠═══════════════════════════════════════════════════════╣
║                                                       ║
║  What would you like to understand?                  ║
║                                                       ║
║  [1] 🏗️  Architecture Overview                       ║
║  [2] 🔄 Data Flow & State Management                ║
║  [3] 🛣️  User Journey Paths                         ║
║  [4] 🔌 API Endpoints & Integration                 ║
║  [5] 🎨 Component Hierarchy                         ║
║  [6] 🔐 Authentication Flow                         ║
║  [7] 💾 Database Schema & Models                    ║
║  [8] 🚀 Build & Deployment Process                  ║
║                                                       ║
╚═══════════════════════════════════════════════════════╝
    `)
    
    const choice = await this.getUserChoice()
    await this.executeAnalysis(choice)
  }

  async analyzeArchitecture() {
    const layers = {
      presentation: await this.findPresentationLayer(),
      business: await this.findBusinessLogic(),
      data: await this.findDataLayer(),
      infrastructure: await this.findInfrastructure()
    }
    
    console.log(`
📊 Architecture Analysis:

Presentation Layer:
  - Framework: ${layers.presentation.framework}
  - Components: ${layers.presentation.componentCount}
  - Routing: ${layers.presentation.routingType}

Business Logic:
  - Services: ${layers.business.serviceCount}
  - State Management: ${layers.business.stateManagement}
  - Patterns: ${layers.business.patterns.join(', ')}

Data Layer:
  - Database: ${layers.data.database}
  - ORM/ODM: ${layers.data.orm}
  - Models: ${layers.data.modelCount}
    `)
  }
}
```

### 3. Pattern Detection

```javascript
class PatternDetector {
  async detectPatterns() {
    const patterns = {
      design: await this.detectDesignPatterns(),
      architectural: await this.detectArchitecturalPatterns(),
      react: await this.detectReactPatterns(),
      testing: await this.detectTestingPatterns()
    }
    
    return patterns
  }

  async detectDesignPatterns() {
    const detected = []
    
    // Singleton
    if (await this.findPattern(/class\s+\w+\s*{[\s\S]*static\s+instance/)) {
      detected.push('Singleton')
    }
    
    // Factory
    if (await this.findPattern(/create\w+|factory|builder/i)) {
      detected.push('Factory/Builder')
    }
    
    // Observer
    if (await this.findPattern(/subscribe|unsubscribe|emit|on|off/)) {
      detected.push('Observer/PubSub')
    }
    
    // Repository
    if (await this.findPattern(/Repository|DataAccess|DAO/)) {
      detected.push('Repository')
    }
    
    return detected
  }
}
```

### 4. Key File Identification

```javascript
class KeyFileAnalyzer {
  async identifyKeyFiles() {
    const importance = await this.calculateFileImportance()
    
    return {
      entryPoints: await this.findEntryPoints(),
      configuration: await this.findConfigFiles(),
      core: importance.slice(0, 10),
      hotspots: await this.findHotspots(),
      complex: await this.findComplexFiles()
    }
  }

  async calculateFileImportance() {
    const files = await this.getAllSourceFiles()
    const scores = []
    
    for (const file of files) {
      const score = {
        file,
        imports: await this.countImports(file),
        exported: await this.countExports(file),
        references: await this.countReferences(file),
        complexity: await this.calculateComplexity(file),
        changes: await this.getChangeFrequency(file)
      }
      
      score.total = this.calculateImportanceScore(score)
      scores.push(score)
    }
    
    return scores.sort((a, b) => b.total - a.total)
  }
}
```

### 5. Visual Dependency Graph

```javascript
class DependencyVisualizer {
  async generateDependencyGraph() {
    const dependencies = await this.analyzeDependencies()
    
    console.log(`
📦 Dependency Graph:

Frontend:
  React (18.2.0)
  ├── react-router-dom (6.8.0)
  ├── @reduxjs/toolkit (1.9.0)
  │   └── redux (4.2.0)
  ├── axios (1.3.0)
  └── @mui/material (5.11.0)
      └── @emotion/react (11.10.0)

Backend:
  Express (4.18.0)
  ├── cors (2.8.5)
  ├── jsonwebtoken (9.0.0)
  ├── bcryptjs (2.4.3)
  └── mongoose (7.0.0)
      └── mongodb (5.1.0)
    `)
    
    return dependencies
  }
}
```

### 6. Codebase Summary Generator

```javascript
class CodebaseSummary {
  async generateExecutiveSummary(analysis) {
    console.log(`
═══════════════════════════════════════════════════════════
                    CODEBASE SUMMARY
═══════════════════════════════════════════════════════════

📁 Project: ${analysis.name}
📊 Type: ${analysis.type}
📏 Size: ${analysis.stats.totalLines} lines across ${analysis.stats.fileCount} files

🏗️ ARCHITECTURE:
• Pattern: ${analysis.architecture.pattern}
• Frontend: ${analysis.frontend.framework} with ${analysis.frontend.stateManagement}
• Backend: ${analysis.backend.framework} (${analysis.backend.language})
• Database: ${analysis.database.type}

🔑 KEY COMPONENTS:
${analysis.keyComponents.map(c => `• ${c.name}: ${c.description}`).join('\n')}

🔄 DATA FLOW:
1. User interacts with ${analysis.dataFlow.entry}
2. State managed by ${analysis.dataFlow.stateManager}
3. API calls through ${analysis.dataFlow.apiLayer}
4. Data persisted in ${analysis.dataFlow.storage}

⚡ QUICK START:
• Entry point: ${analysis.entryPoint}
• Dev server: ${analysis.scripts.dev}
• Build: ${analysis.scripts.build}
• Test: ${analysis.scripts.test}

🎯 MAIN FEATURES:
${analysis.features.map(f => `• ${f}`).join('\n')}

📝 NOTES:
${analysis.notes.join('\n')}
═══════════════════════════════════════════════════════════
    `)
  }
}
```

### 7. Learning Paths

```javascript
class LearningPathGenerator {
  async generateLearningPath(goal) {
    const paths = {
      'bug-fix': [
        'Understand error handling patterns',
        'Trace data flow',
        'Identify test coverage',
        'Review recent changes'
      ],
      'new-feature': [
        'Study existing similar features',
        'Understand component structure',
        'Review API patterns',
        'Check state management'
      ],
      'performance': [
        'Identify bottlenecks',
        'Review bundle size',
        'Check render patterns',
        'Analyze database queries'
      ],
      'refactor': [
        'Map dependencies',
        'Identify code smells',
        'Review test coverage',
        'Document current behavior'
      ]
    }
    
    return paths[goal] || paths['new-feature']
  }
}
```

### 8. Quick Learn Configuration

```json
{
  "quickLearn": {
    "depth": "standard",
    "focus": ["architecture", "patterns", "dependencies"],
    "ignore": ["node_modules", "build", "dist"],
    "output": {
      "format": "markdown",
      "includeVisuals": true,
      "saveTo": ".claude/codebase-analysis.md"
    }
  }
}
```

## Implementation Notes

Build this as a rapid learning system that provides instant codebase understanding for efficient development.