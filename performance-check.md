# Performance Analyzer for Claude Code

Create a comprehensive performance analysis tool that detects bottlenecks, memory leaks, and optimization opportunities.

## Core Features

### 1. Runtime Performance Analysis
**Metrics Collection:**
- Function execution time
- Memory usage patterns
- CPU utilization
- Network request timing
- Database query performance
- Render performance (React/Vue)
- Bundle load times
- Cache hit rates

### 2. Code-Level Analysis
**Performance Anti-Patterns:**
```javascript
// Detected Issues:
- N+1 query problems
- Inefficient loops (O(n²))
- Memory leaks (event listeners)
- Unnecessary re-renders
- Large bundle imports
- Blocking synchronous calls
- Unoptimized images
- Missing lazy loading
- Inefficient algorithms
- Excessive DOM manipulation
```

### 3. Frontend Performance
**Web Vitals Monitoring:**
- Largest Contentful Paint (LCP)
- First Input Delay (FID)
- Cumulative Layout Shift (CLS)
- Time to Interactive (TTI)
- First Contentful Paint (FCP)
- Total Blocking Time (TBT)

### 4. Backend Performance
**API Analysis:**
- Response time distribution
- Database query optimization
- Caching opportunities
- Connection pooling
- Rate limiting analysis
- Queue processing times
- Memory leak detection

### 5. Interactive Report
```
=== Performance Report ===

🔴 Critical Issues (3):
1. Memory leak in UserComponent (500MB/hour)
2. N+1 queries in /api/posts (150ms → 2500ms)
3. Main bundle size 2.5MB (recommended < 500KB)

🟡 Warnings (5):
1. Slow function: calculateStats() - 850ms average
2. Unoptimized images: 15 files > 1MB
3. Missing React.memo on ExpensiveList
4. No caching headers on static assets
5. Synchronous localStorage calls in render

Optimization Impact:
📈 Potential 65% load time reduction
💾 Could save 1.8MB bundle size
⚡ 3x faster API responses possible
```

### 6. Optimization Suggestions
**Auto-Generated Fixes:**
- Add React.memo/useMemo
- Implement code splitting
- Add lazy loading
- Optimize database queries
- Implement caching strategies
- Convert to WebP images
- Add service workers
- Implement pagination

### 7. Profiling Tools
**Built-in Profilers:**
- CPU profiling
- Memory profiling
- Network waterfall
- Flame graphs
- Call stack analysis
- Heap snapshots
- Timeline recording

### 8. Benchmarking
**Performance Testing:**
```javascript
// Generated benchmarks
suite('UserService', () => {
  benchmark('findAll', async () => {
    await userService.findAll()
  })
  
  benchmark('create', async () => {
    await userService.create(testUser)
  })
})
```

### 9. Monitoring Integration
**Real-time Monitoring:**
- APM integration (New Relic, Datadog)
- Custom metrics export
- Performance budgets
- Regression detection
- Alert configuration
- Trend analysis

### 10. Configuration
```json
{
  "performance": {
    "budgets": {
      "bundle": "500KB",
      "images": "100KB",
      "scripts": "200KB"
    },
    "thresholds": {
      "LCP": 2500,
      "FID": 100,
      "CLS": 0.1
    },
    "analysis": {
      "depth": "deep",
      "includeThirdParty": true
    }
  }
}
```

## Implementation
Build with performance APIs, profiling tools, and optimization algorithms.