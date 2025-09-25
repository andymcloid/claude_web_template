# Context7 MCP Integration

**Context7 provides automatic library documentation and code assistance through Claude Code's MCP integration.**

## What is Context7?

Context7 is an MCP (Model Context Protocol) server that provides:
- Up-to-date library documentation
- Code examples and patterns
- API reference materials
- Framework-specific best practices

## Automatic Usage

Context7 is automatically used by Claude Code when:
- Working with external libraries (Express, SQLite, etc.)
- Implementing API integrations
- Setting up new dependencies
- Following framework conventions
- Generating code examples

**No explicit requests needed** - Claude Code proactively uses Context7 for library-related tasks.

## Example Scenarios

### Library Setup
When adding a new dependency:
```bash
npm install express
```

Claude Code automatically:
1. Resolves Express library ID via Context7
2. Fetches current Express documentation
3. Provides setup examples following our ES modules standard
4. Ensures compatibility with our tech stack

### API Integration
When implementing external APIs:
- Context7 provides current API documentation
- Shows authentication patterns
- Demonstrates error handling
- Ensures security best practices

### Component Development
When building WebAwesome components:
- Context7 fetches WebAwesome documentation
- Provides component examples
- Shows design token usage
- Ensures free-tier compliance

## Benefits for This Template

### Technology Stack Compliance
- **ES Modules**: Context7 examples follow ES module patterns
- **WebAwesome Free**: Only shows free-tier components
- **Node.js Best Practices**: Modern async/await patterns
- **Security Standards**: Proper error handling and validation

### Code Quality
- **Current Documentation**: Always uses latest library versions
- **Framework Conventions**: Follows established patterns
- **Performance Optimization**: Includes efficiency best practices
- **Error Handling**: Robust error management examples

## Integration Points

### During Development
```javascript
// Context7 automatically provides current patterns for:
import express from 'express';           // Express setup
import sqlite3 from 'sqlite3';          // SQLite operations
import { WebComponent } from 'webawesome'; // WebAwesome components
```

### API Documentation
```javascript
// Context7 provides up-to-date API references for:
app.get('/api/users', async (req, res) => {
  // Current Express patterns
  // SQLite best practices
  // Error handling standards
});
```

### Component Patterns
```javascript
// Context7 ensures WebAwesome free-tier compliance:
class UserCard extends WebComponent {
  // Current component patterns
  // Design token usage
  // Accessibility standards
}
```

## Template-Specific Guidelines

### Always Check Context7 For:
1. **Library Updates** - New API methods or deprecations
2. **Security Patches** - Updated security recommendations
3. **Performance Improvements** - Optimized patterns
4. **Best Practices** - Current community standards

### Context7 Respects Our Rules:
- ✅ Provides ES module examples only
- ✅ Shows WebAwesome free components only
- ✅ Follows our file structure conventions
- ✅ Includes proper error handling
- ✅ Uses environment variables for secrets

### Workflow Integration
1. **Code Generation** - Context7 examples match our standards
2. **Documentation** - Always current and accurate
3. **Troubleshooting** - Up-to-date solutions
4. **Optimization** - Performance improvements

## No Configuration Required

Context7 works automatically with Claude Code:
- No setup files needed
- No API keys to manage
- No manual documentation searches
- No outdated examples

## Quality Assurance

Context7 ensures:
- **Accuracy** - Documentation matches current library versions
- **Consistency** - All examples follow template standards
- **Security** - Current security best practices
- **Performance** - Optimized code patterns

---

**Remember**: Context7 integration is transparent - it enhances development without changing your workflow or requiring additional setup.