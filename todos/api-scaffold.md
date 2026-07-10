# REST API Endpoint Scaffold Generator for Claude Code

Create a comprehensive API scaffolding system that generates complete REST endpoints with TypeScript types, validation, middleware, and documentation.

## Core Features

### 1. Interactive API Builder
**Questions Flow:**
- Endpoint path? (e.g., /api/users)
- HTTP methods? (GET/POST/PUT/DELETE/PATCH)
- Authentication required? (Y/n)
- Request body schema? (interactive builder)
- Response schema? (interactive builder)
- Include validation? (Y/n)
- Generate OpenAPI spec? (Y/n)
- Database integration? (none/prisma/mongoose/typeorm)

### 2. File Generation
```
api/
├── routes/
│   └── users.ts
├── controllers/
│   └── userController.ts
├── services/
│   └── userService.ts
├── validators/
│   └── userValidator.ts
├── types/
│   └── user.types.ts
└── tests/
    └── users.test.ts
```

### 3. Smart Features
- Auto-detect framework (Express/Fastify/Koa/Next.js)
- Generate TypeScript interfaces from schemas
- Create Zod/Joi validation schemas
- Add error handling middleware
- Generate Swagger documentation
- Create Postman collection
- Database query generation
- Rate limiting setup
- CORS configuration

### 4. Code Templates
**Controller:**
```typescript
export const createUser = async (req: Request, res: Response) => {
  try {
    const validated = userSchema.parse(req.body)
    const user = await userService.create(validated)
    res.status(201).json(user)
  } catch (error) {
    handleError(error, res)
  }
}
```

### 5. Advanced Options
- GraphQL resolver generation
- WebSocket endpoint setup
- File upload handling
- Pagination utilities
- Search/filter query builders
- Caching layer integration
- Queue job creation
- Event emission setup

## Implementation
Build as Node.js CLI tool with template engine, schema validation, and framework detection.