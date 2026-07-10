# CI/CD Pipeline Builder for Claude Code

Create an intelligent CI/CD pipeline generator that creates optimized workflows for GitHub Actions, GitLab CI, Jenkins, and other platforms.

## Core Features

### 1. Platform Detection
**Supported Platforms:**
- GitHub Actions
- GitLab CI/CD
- Jenkins
- CircleCI
- Azure DevOps
- Bitbucket Pipelines
- Travis CI
- AWS CodePipeline

### 2. Interactive Pipeline Builder
```
=== CI/CD Pipeline Configuration ===

Detected: Node.js project with React

Select pipeline stages:
[x] Install dependencies
[x] Lint code
[x] Run tests
[x] Build application
[x] Security scanning
[ ] Deploy to staging
[ ] Deploy to production
[ ] Performance testing

Select triggers:
[x] On push to main
[x] On pull request
[ ] On tag creation
[ ] Scheduled (cron)
```

### 3. GitHub Actions Generation
**.github/workflows/ci.yml:**
```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [18.x, 20.x]
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: ${{ matrix.node-version }}
        cache: 'npm'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Lint
      run: npm run lint
    
    - name: Test
      run: npm test -- --coverage
    
    - name: Build
      run: npm run build
    
    - name: Upload coverage
      uses: codecov/codecov-action@v3

  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
    - name: Deploy to production
      run: |
        # Deployment commands
```

### 4. Optimization Features
**Smart Caching:**
- Dependency caching
- Build artifact caching
- Docker layer caching
- Test result caching
- Custom cache keys

**Parallel Execution:**
- Matrix builds
- Job dependencies
- Conditional execution
- Fan-out/fan-in patterns

### 5. Docker Integration
**Container Workflows:**
```dockerfile
# Generated Dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```

### 6. Deployment Strategies
**Deployment Options:**
- Blue-green deployment
- Canary releases
- Rolling updates
- Feature flags
- Rollback automation
- Environment promotion

### 7. Secret Management
**Secure Configuration:**
```yaml
env:
  NODE_ENV: production
  API_KEY: ${{ secrets.API_KEY }}
  DATABASE_URL: ${{ secrets.DATABASE_URL }}

# Vault integration
- name: Get secrets from Vault
  uses: hashicorp/vault-action@v2
  with:
    url: ${{ secrets.VAULT_URL }}
    token: ${{ secrets.VAULT_TOKEN }}
```

### 8. Monitoring & Notifications
**Integration Options:**
- Slack notifications
- Email alerts
- Discord webhooks
- Teams messages
- PagerDuty alerts
- Status badges

### 9. Quality Gates
**Automated Checks:**
```yaml
quality-gate:
  rules:
    - coverage: '>= 80%'
    - vulnerabilities: '0 critical'
    - code-smells: '< 10'
    - duplications: '< 5%'
    - performance: 'lighthouse > 90'
```

### 10. Multi-Environment Setup
**Environment Pipeline:**
```
Development → Staging → Production

Dev:
  - On every commit
  - Fast feedback
  - Skip expensive tests

Staging:
  - On PR merge
  - Full test suite
  - Integration tests

Production:
  - Manual approval
  - Blue-green deploy
  - Smoke tests
```

### 11. Cost Optimization
**Resource Management:**
- Self-hosted runners setup
- Spot instances usage
- Build time optimization
- Artifact retention policies
- Parallel job limits

### 12. Pipeline Analytics
**Generated Metrics:**
- Build duration trends
- Success/failure rates
- Deployment frequency
- Lead time for changes
- Mean time to recovery
- Test coverage trends

### 13. Configuration File
**.ci-builder.json:**
```json
{
  "platform": "github-actions",
  "language": "javascript",
  "framework": "react",
  "stages": {
    "test": {
      "parallel": true,
      "matrix": ["18.x", "20.x"]
    },
    "deploy": {
      "environments": ["staging", "production"],
      "strategy": "blue-green"
    }
  },
  "caching": {
    "dependencies": true,
    "build": true
  },
  "notifications": {
    "slack": "#deployments",
    "onFailure": true
  }
}
```

## Implementation
Build with YAML generators, platform APIs, and optimization algorithms.