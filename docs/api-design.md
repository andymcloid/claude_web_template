# API Design

**This is the single source of truth for API patterns. No other document should duplicate this information.**

## API Structure

### Base Controller Pattern
```javascript
// api/BaseApi.js
export class BaseApi {
  static mount(app) {
    throw new Error('mount() must be implemented by subclass');
  }
  
  static sendSuccess(res, data, status = 200) {
    res.status(status).json({
      success: true,
      data
    });
  }
  
  static sendError(res, message, status = 400) {
    res.status(status).json({
      success: false,
      error: message
    });
  }
}
```

### Controller Implementation
```javascript
// api/UserApi.js
import { BaseApi } from './BaseApi.js';
import { UserModel } from '../database/models/UserModel.js';

export class UserApi extends BaseApi {
  static mount(app) {
    // REST routes
    app.get('/api/users', this.list.bind(this));
    app.get('/api/users/:id', this.get.bind(this));
    app.post('/api/users', this.create.bind(this));
    app.put('/api/users/:id', this.update.bind(this));
    app.delete('/api/users/:id', this.delete.bind(this));
  }
  
  static async list(req, res) {
    try {
      const users = await UserModel.findAll();
      this.sendSuccess(res, users);
    } catch (error) {
      this.sendError(res, 'Failed to fetch users', 500);
    }
  }
  
  static async get(req, res) {
    try {
      const user = await UserModel.findById(req.params.id);
      if (!user) {
        return this.sendError(res, 'User not found', 404);
      }
      this.sendSuccess(res, user);
    } catch (error) {
      this.sendError(res, 'Failed to fetch user', 500);
    }
  }
}
```

## REST Conventions

### URL Structure
```
GET    /api/resources          # List all
GET    /api/resources/:id      # Get one
POST   /api/resources          # Create
PUT    /api/resources/:id      # Update (full)
PATCH  /api/resources/:id      # Update (partial)
DELETE /api/resources/:id      # Delete
```

### Response Format
```javascript
// Success response
{
  "success": true,
  "data": { /* resource data */ }
}

// Error response
{
  "success": false,
  "error": "Error message"
}

// List response with pagination
{
  "success": true,
  "data": {
    "items": [...],
    "total": 100,
    "page": 1,
    "pageSize": 20
  }
}
```

## Status Codes

| Code | Usage |
|------|-------|
| 200 | Success (GET, PUT, PATCH) |
| 201 | Created (POST) |
| 204 | No Content (DELETE) |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 422 | Validation Error |
| 500 | Server Error |

## Validation

### Input Validation
```javascript
static async create(req, res) {
  // Validate required fields
  const { email, name } = req.body;
  
  if (!email || !name) {
    return this.sendError(res, 'Email and name are required', 400);
  }
  
  // Validate email format
  if (!this.isValidEmail(email)) {
    return this.sendError(res, 'Invalid email format', 422);
  }
  
  // Continue with creation...
}

static isValidEmail(email) {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}
```

## Authentication

### JWT Pattern
```javascript
// api/AuthApi.js
import jwt from 'jsonwebtoken';

export class AuthApi extends BaseApi {
  static generateToken(userId) {
    return jwt.sign(
      { userId },
      process.env.JWT_SECRET,
      { expiresIn: '24h' }
    );
  }
  
  static verifyToken(token) {
    try {
      return jwt.verify(token, process.env.JWT_SECRET);
    } catch (error) {
      return null;
    }
  }
}
```

### Auth Middleware
```javascript
// api/middleware/auth.js
export function requireAuth(req, res, next) {
  const token = req.headers.authorization?.split(' ')[1];
  
  if (!token) {
    return res.status(401).json({
      success: false,
      error: 'No token provided'
    });
  }
  
  const payload = AuthApi.verifyToken(token);
  if (!payload) {
    return res.status(401).json({
      success: false,
      error: 'Invalid token'
    });
  }
  
  req.userId = payload.userId;
  next();
}
```

## Error Handling

### Global Error Handler
```javascript
// In server.js
app.use((err, req, res, next) => {
  console.error('Error:', err);
  
  // Don't leak error details in production
  const message = process.env.NODE_ENV === 'production'
    ? 'Internal server error'
    : err.message;
  
  res.status(err.status || 500).json({
    success: false,
    error: message
  });
});
```

### Custom Error Classes
```javascript
// api/errors/ApiError.js
export class ApiError extends Error {
  constructor(message, status = 400) {
    super(message);
    this.status = status;
  }
}

export class NotFoundError extends ApiError {
  constructor(resource) {
    super(`${resource} not found`, 404);
  }
}

export class ValidationError extends ApiError {
  constructor(message) {
    super(message, 422);
  }
}
```

## Pagination

```javascript
static async list(req, res) {
  const page = parseInt(req.query.page) || 1;
  const pageSize = parseInt(req.query.pageSize) || 20;
  const offset = (page - 1) * pageSize;
  
  try {
    const { items, total } = await UserModel.findPaginated(offset, pageSize);
    
    this.sendSuccess(res, {
      items,
      total,
      page,
      pageSize,
      totalPages: Math.ceil(total / pageSize)
    });
  } catch (error) {
    this.sendError(res, 'Failed to fetch users', 500);
  }
}
```

## Filtering and Sorting

```javascript
static async list(req, res) {
  const {
    sort = 'createdAt',
    order = 'desc',
    filter = {}
  } = req.query;
  
  try {
    const users = await UserModel.findFiltered({
      filter: JSON.parse(filter),
      sort,
      order
    });
    
    this.sendSuccess(res, users);
  } catch (error) {
    this.sendError(res, 'Failed to fetch users', 500);
  }
}
```

## File Uploads

```javascript
// Using multer for file uploads
import multer from 'multer';

const upload = multer({
  dest: 'uploads/',
  limits: { fileSize: 5 * 1024 * 1024 }, // 5MB
  fileFilter: (req, file, cb) => {
    const allowedTypes = ['image/jpeg', 'image/png'];
    if (allowedTypes.includes(file.mimetype)) {
      cb(null, true);
    } else {
      cb(new Error('Invalid file type'));
    }
  }
});

// In API controller
static mount(app) {
  app.post('/api/upload', upload.single('file'), this.upload.bind(this));
}

static async upload(req, res) {
  if (!req.file) {
    return this.sendError(res, 'No file uploaded', 400);
  }
  
  this.sendSuccess(res, {
    filename: req.file.filename,
    size: req.file.size
  });
}
```

## Rate Limiting

```javascript
// Simple in-memory rate limiter
const requestCounts = new Map();

export function rateLimit(maxRequests = 100, windowMs = 60000) {
  return (req, res, next) => {
    const key = req.ip;
    const now = Date.now();
    
    if (!requestCounts.has(key)) {
      requestCounts.set(key, { count: 1, resetTime: now + windowMs });
      return next();
    }
    
    const record = requestCounts.get(key);
    
    if (now > record.resetTime) {
      record.count = 1;
      record.resetTime = now + windowMs;
      return next();
    }
    
    if (record.count >= maxRequests) {
      return res.status(429).json({
        success: false,
        error: 'Too many requests'
      });
    }
    
    record.count++;
    next();
  };
}
```

## Testing APIs

```javascript
// Simple API test
async function testUserApi() {
  const response = await fetch('http://localhost:3000/api/users');
  const data = await response.json();
  
  console.assert(response.status === 200, 'Should return 200');
  console.assert(data.success === true, 'Should be successful');
  console.assert(Array.isArray(data.data), 'Should return array');
}
```