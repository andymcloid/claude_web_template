# Security Requirements

**This is the single source of truth for security practices. No other document should duplicate this information.**

## Environment Variables

### Never Commit Secrets
```bash
# ✅ CORRECT - In .env (gitignored)
JWT_SECRET=long-random-string-here
DATABASE_PASSWORD=secure-password

# ❌ WRONG - In code
const JWT_SECRET = "my-secret"; // NEVER DO THIS
```

### .env Template
```bash
# .env.example (commit this)
PORT=3000
NODE_ENV=development
JWT_SECRET=change-this-in-production
SESSION_SECRET=change-this-in-production
```

## Authentication

### Password Hashing
```javascript
// ✅ CORRECT - Use bcrypt
import bcrypt from 'bcrypt';

const hashPassword = async (password) => {
  return bcrypt.hash(password, 10);
};

const verifyPassword = async (password, hash) => {
  return bcrypt.compare(password, hash);
};

// ❌ WRONG - Plain text or weak hashing
const password = "plaintext"; // NEVER
const weakHash = md5(password); // NEVER
```

### JWT Implementation
```javascript
import jwt from 'jsonwebtoken';

// Generate token
const generateToken = (userId) => {
  return jwt.sign(
    { userId, type: 'access' },
    process.env.JWT_SECRET,
    { expiresIn: '24h' }
  );
};

// Verify token
const verifyToken = (token) => {
  try {
    return jwt.verify(token, process.env.JWT_SECRET);
  } catch (error) {
    return null;
  }
};
```

## Input Validation

### Sanitize All Inputs
```javascript
// ✅ CORRECT - Validate and sanitize
const validateEmail = (email) => {
  const cleaned = email.trim().toLowerCase();
  const regex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  if (!regex.test(cleaned)) {
    throw new Error('Invalid email format');
  }
  return cleaned;
};

// ❌ WRONG - Direct use
const email = req.body.email; // Unsafe
db.query(`SELECT * FROM users WHERE email = '${email}'`); // SQL Injection!
```

### SQL Injection Prevention
```javascript
// ✅ CORRECT - Parameterized queries
db.get('SELECT * FROM users WHERE id = ?', [userId]);

// ❌ WRONG - String concatenation
db.get('SELECT * FROM users WHERE id = ' + userId); // SQL Injection risk!
```

### XSS Prevention
```javascript
// ✅ CORRECT - Escape HTML
const escapeHtml = (text) => {
  const map = {
    '&': '&amp;',
    '<': '&lt;',
    '>': '&gt;',
    '"': '&quot;',
    "'": '&#039;'
  };
  return text.replace(/[&<>"']/g, m => map[m]);
};

// When rendering
element.textContent = userInput; // Safe
element.innerHTML = escapeHtml(userInput); // Escaped

// ❌ WRONG
element.innerHTML = userInput; // XSS vulnerability!
```

## Headers & CORS

### Security Headers
```javascript
import helmet from 'helmet';

app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      styleSrc: ["'self'", "'unsafe-inline'", "cdn.jsdelivr.net"],
      scriptSrc: ["'self'", "cdn.jsdelivr.net"],
      imgSrc: ["'self'", "data:", "https:"]
    }
  }
}));
```

### CORS Configuration
```javascript
import cors from 'cors';

const corsOptions = {
  origin: process.env.ALLOWED_ORIGINS?.split(',') || ['http://localhost:3000'],
  credentials: true,
  optionsSuccessStatus: 200
};

app.use(cors(corsOptions));
```

## Session Management

### Secure Sessions
```javascript
import session from 'express-session';

app.use(session({
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: {
    secure: process.env.NODE_ENV === 'production', // HTTPS only
    httpOnly: true, // No JS access
    maxAge: 24 * 60 * 60 * 1000 // 24 hours
  }
}));
```

## File Uploads

### Validate File Types
```javascript
import multer from 'multer';

const upload = multer({
  limits: {
    fileSize: 5 * 1024 * 1024 // 5MB max
  },
  fileFilter: (req, file, cb) => {
    const allowedTypes = ['image/jpeg', 'image/png', 'image/gif'];
    const allowedExtensions = ['.jpg', '.jpeg', '.png', '.gif'];
    
    const ext = path.extname(file.originalname).toLowerCase();
    
    if (allowedTypes.includes(file.mimetype) && 
        allowedExtensions.includes(ext)) {
      cb(null, true);
    } else {
      cb(new Error('Invalid file type'));
    }
  },
  storage: multer.diskStorage({
    destination: 'uploads/',
    filename: (req, file, cb) => {
      // Generate safe filename
      const uniqueName = `${Date.now()}-${Math.random().toString(36).substring(7)}${path.extname(file.originalname)}`;
      cb(null, uniqueName);
    }
  })
});
```

## Rate Limiting

```javascript
const rateLimits = new Map();

export function rateLimit(max = 100, windowMs = 60000) {
  return (req, res, next) => {
    const key = req.ip;
    const now = Date.now();
    
    if (!rateLimits.has(key)) {
      rateLimits.set(key, { count: 1, reset: now + windowMs });
      return next();
    }
    
    const limit = rateLimits.get(key);
    
    if (now > limit.reset) {
      limit.count = 1;
      limit.reset = now + windowMs;
      return next();
    }
    
    if (limit.count >= max) {
      return res.status(429).json({
        error: 'Too many requests'
      });
    }
    
    limit.count++;
    next();
  };
}

// Apply to routes
app.post('/api/login', rateLimit(5, 60000), loginHandler); // 5 attempts per minute
```

## Error Handling

### Never Expose Sensitive Info
```javascript
// ✅ CORRECT - Generic error in production
app.use((err, req, res, next) => {
  console.error(err); // Log full error
  
  const message = process.env.NODE_ENV === 'production'
    ? 'Internal server error'
    : err.message;
  
  res.status(500).json({ error: message });
});

// ❌ WRONG - Exposing stack trace
app.use((err, req, res, next) => {
  res.status(500).json({
    error: err.message,
    stack: err.stack // Never in production!
  });
});
```

## Logging

### Security Logging
```javascript
// Log security events
const logSecurityEvent = (event, details) => {
  console.log(`[SECURITY] ${event}:`, {
    timestamp: new Date().toISOString(),
    ...details,
    // Never log passwords or tokens!
    password: undefined,
    token: undefined
  });
};

// Usage
logSecurityEvent('LOGIN_ATTEMPT', { email, ip: req.ip });
logSecurityEvent('UNAUTHORIZED_ACCESS', { path: req.path, ip: req.ip });
```

## HTTPS Configuration

### Force HTTPS in Production
```javascript
if (process.env.NODE_ENV === 'production') {
  app.use((req, res, next) => {
    if (req.header('x-forwarded-proto') !== 'https') {
      res.redirect(`https://${req.header('host')}${req.url}`);
    } else {
      next();
    }
  });
}
```

## Security Checklist

### Before Deployment
- [ ] All secrets in .env file
- [ ] .env in .gitignore
- [ ] Passwords hashed with bcrypt
- [ ] SQL queries parameterized
- [ ] User inputs validated/sanitized
- [ ] File uploads validated
- [ ] Rate limiting implemented
- [ ] HTTPS enforced
- [ ] Security headers set
- [ ] CORS configured properly
- [ ] Error messages generic
- [ ] Logging excludes sensitive data
- [ ] Dependencies updated
- [ ] No console.logs with sensitive data

## Common Vulnerabilities

| Vulnerability | Prevention |
|--------------|------------|
| SQL Injection | Use parameterized queries |
| XSS | Escape HTML, use textContent |
| CSRF | Use CSRF tokens |
| Password Storage | Hash with bcrypt |
| Session Hijacking | Use secure, httpOnly cookies |
| File Upload | Validate type, size, name |
| Rate Limiting | Implement request limits |
| Information Disclosure | Generic error messages |