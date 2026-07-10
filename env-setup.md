# Development Environment Setup for Claude Code

Create an intelligent environment configuration system that detects, installs, and configures development tools and dependencies.

## Core Features

### 1. Environment Detection
**System Analysis:**
- OS detection (Windows/Mac/Linux)
- Shell environment (bash/zsh/fish)
- Installed languages/runtimes
- IDE/editor detection
- Package managers available
- Docker/container setup
- Git configuration
- SSH keys status

### 2. Interactive Setup Wizard
**Configuration Flow:**
```
=== Development Environment Setup ===

Detected System: macOS 14.0, zsh shell
Detected Tools: Node.js 18.x, Git 2.40

What would you like to set up?
[x] Node.js environment
[x] Python environment
[ ] Docker containers
[x] VS Code configuration
[x] Git configuration
[ ] Database (PostgreSQL/MySQL/MongoDB)
[x] Environment variables
[ ] CI/CD tools
```

### 3. Language Environments
**Node.js Setup:**
- Install Node via nvm/fnm
- Configure npm/yarn/pnpm
- Set up .nvmrc file
- Install global packages
- Configure package registries

**Python Setup:**
- Install Python via pyenv
- Virtual environment setup
- Poetry/pipenv configuration
- Jupyter notebook setup
- Common packages installation

### 4. Tool Installation
**Developer Tools:**
```bash
# Generated installation script
#!/bin/bash

# Package managers
brew install nvm yarn pnpm

# Development tools
brew install git gh docker
brew install postgresql redis

# CLI tools
npm install -g typescript eslint prettier
npm install -g nodemon concurrently

# VS Code extensions
code --install-extension dbaeumer.vscode-eslint
code --install-extension esbenp.prettier-vscode
```

### 5. Configuration Files
**Auto-Generated Configs:**
```
project/
├── .envrc (direnv config)
├── .env.example
├── .gitignore
├── .editorconfig
├── .prettierrc
├── .eslintrc.json
├── .nvmrc
├── tsconfig.json
├── jest.config.js
└── .vscode/
    ├── settings.json
    ├── launch.json
    └── extensions.json
```

### 6. Environment Variables
**Secure Setup:**
- Generate .env template
- Set up dotenv
- Configure secrets management
- Add to .gitignore
- Create env validation
- Set up different environments

### 7. Git Configuration
**Repository Setup:**
- Configure user name/email
- Set up GPG signing
- Configure SSH keys
- Add git aliases
- Set up hooks (husky)
- Configure branch protection
- Add commit templates

### 8. IDE Configuration
**VS Code Setup:**
```json
{
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "typescript.preferences.importModuleSpecifier": "relative",
  "files.autoSave": "onFocusChange"
}
```

### 9. Docker Setup
**Container Configuration:**
- Generate Dockerfile
- Create docker-compose.yml
- Set up development volumes
- Configure networking
- Add health checks
- Create .dockerignore

### 10. Database Setup
**Local Database:**
- Install database server
- Create development database
- Set up migrations
- Configure connection pooling
- Add seed data
- Create backup scripts

### 11. Shell Enhancements
**Productivity Tools:**
```bash
# Aliases
alias gs='git status'
alias gp='git push'
alias nr='npm run'

# Functions
function mkcd() { mkdir -p "$1" && cd "$1" }
function serve() { python -m http.server ${1:-8000} }
```

### 12. Health Checks
**Verification:**
```
=== Environment Health Check ===

✅ Node.js 20.9.0 installed
✅ npm 10.1.0 installed
✅ Git 2.42.0 configured
✅ VS Code with extensions
✅ PostgreSQL 15 running
✅ Environment variables loaded
⚠️ Docker not running
❌ Redis not installed

Run 'env-setup --fix' to resolve issues
```

## Implementation
Build with system detection, package manager APIs, and configuration templates.