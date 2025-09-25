# Git Workflow

**This is the single source of truth for version control practices. No other document should duplicate this information.**

## Branch Strategy

### Branch Naming
```bash
# Feature branches
feature/user-authentication
feature/payment-integration

# Bug fixes
bugfix/login-error
bugfix/database-connection

# Hotfixes (urgent production fixes)
hotfix/security-patch
hotfix/critical-bug

# Refactoring
refactor/api-structure
refactor/component-architecture
```

### Branch Flow
```
main (production)
│
├── develop (staging)
│   │
│   ├── feature/new-feature
│   ├── bugfix/fix-bug
│   └── refactor/improve-code
│
└── hotfix/urgent-fix
```

## Commit Messages

### Format
```
<type>: <subject>

<body>

<footer>
```

### Types
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code formatting (no logic changes)
- `refactor`: Code restructuring
- `test`: Adding tests
- `chore`: Maintenance tasks
- `perf`: Performance improvements

### Examples
```bash
# ✅ GOOD
git commit -m "feat: add user authentication with JWT"
git commit -m "fix: resolve database connection timeout"
git commit -m "docs: update API documentation"
git commit -m "refactor: extract validation logic to helper"

# ❌ BAD
git commit -m "fixed stuff"
git commit -m "WIP"
git commit -m "updates"
git commit -m "asdf"
```

## Git Commands

### Daily Workflow
```bash
# Start new feature
git checkout -b feature/my-feature

# Make changes and commit
git add .
git commit -m "feat: implement new feature"

# Push to remote
git push -u origin feature/my-feature

# Create pull request
# (Use GitHub/GitLab UI or CLI)
```

### Syncing with Main
```bash
# Update local main
git checkout main
git pull origin main

# Merge main into feature branch
git checkout feature/my-feature
git merge main

# Or rebase (cleaner history)
git rebase main
```

### Stashing Changes
```bash
# Save work temporarily
git stash

# List stashes
git stash list

# Apply latest stash
git stash pop

# Apply specific stash
git stash apply stash@{2}
```

## Pull Request Guidelines

### PR Template
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Refactoring
- [ ] Documentation

## Testing
- [ ] Unit tests pass
- [ ] Manual testing completed
- [ ] No console errors

## Checklist
- [ ] Code follows project standards
- [ ] Documentation updated
- [ ] No hardcoded values
- [ ] No sensitive data exposed
```

### PR Title Format
```
[TYPE] Brief description

Examples:
[FEAT] Add user profile page
[FIX] Resolve login timeout issue
[DOCS] Update README with setup instructions
```

## .gitignore

### Standard .gitignore
```gitignore
# Dependencies
node_modules/
package-lock.json

# Environment
.env
.env.local
.env.*.local

# Database
*.db
*.sqlite
database/*.db

# Logs
logs/
*.log
npm-debug.log*

# OS Files
.DS_Store
Thumbs.db

# IDE
.vscode/
.idea/
*.swp
*.swo

# Build/Output
dist/
build/
*.min.js
*.min.css

# Uploads
uploads/
public/uploads/

# Temp
tmp/
temp/
*.tmp

# Test Coverage
coverage/
.nyc_output/
```

## Merge Conflicts

### Resolving Conflicts
```bash
# 1. Pull latest changes
git pull origin main

# 2. See conflict files
git status

# 3. Open files and resolve
# Look for <<<<<<< HEAD

# 4. Mark as resolved
git add <resolved-file>

# 5. Continue merge
git commit
```

### Conflict Markers
```javascript
<<<<<<< HEAD
// Your changes
const myFunction = () => {
  return 'my version';
};
=======
// Their changes
const myFunction = () => {
  return 'their version';
};
>>>>>>> feature/other-branch
```

## Useful Git Aliases

### Setup Aliases
```bash
# Short status
git config --global alias.st status

# Pretty log
git config --global alias.lg "log --oneline --graph --all"

# Undo last commit (keep changes)
git config --global alias.undo "reset HEAD~1 --soft"

# Amend without editing message
git config --global alias.amend "commit --amend --no-edit"
```

## Code Review

### What to Check
- [ ] Code follows project standards
- [ ] No duplicated code
- [ ] Clear variable/function names
- [ ] Proper error handling
- [ ] No hardcoded secrets
- [ ] Tests included/updated
- [ ] Documentation updated
- [ ] Performance considerations

### Review Comments
```markdown
# ✅ Constructive
"Consider extracting this logic to a helper function for reusability"
"This could cause a memory leak. Try using cleanup in useEffect"

# ❌ Avoid
"This is wrong"
"Bad code"
```

## Rollback Strategies

### Revert Commit
```bash
# Revert specific commit
git revert <commit-hash>

# Revert merge commit
git revert -m 1 <merge-commit-hash>
```

### Reset Branch
```bash
# Soft reset (keep changes)
git reset --soft HEAD~1

# Hard reset (discard changes)
git reset --hard HEAD~1

# Reset to specific commit
git reset --hard <commit-hash>
```

## Git Hooks

### Pre-commit Hook
```bash
# .git/hooks/pre-commit
#!/bin/sh

# Run linting
npm run lint

# Check for console.log
if grep -r "console.log" --include="*.js" .; then
  echo "Remove console.log statements"
  exit 1
fi
```

## Release Process

### Version Tags
```bash
# Create version tag
git tag -a v1.0.0 -m "Release version 1.0.0"

# Push tags
git push origin --tags

# List tags
git tag -l
```

### Semantic Versioning
```
MAJOR.MINOR.PATCH

1.0.0 - Initial release
1.0.1 - Bug fixes
1.1.0 - New features (backward compatible)
2.0.0 - Breaking changes
```

## Emergency Procedures

### Accidentally Committed Secret
```bash
# 1. Remove from history
git filter-branch --force --index-filter \
  "git rm --cached --ignore-unmatch .env" \
  --prune-empty --tag-name-filter cat -- --all

# 2. Force push
git push origin --force --all

# 3. Rotate the exposed secret immediately!
```

### Lost Commits
```bash
# Find lost commits
git reflog

# Recover commit
git checkout <commit-hash>
```

## Best Practices

### DO ✅
- Commit frequently with clear messages
- Pull before pushing
- Review your own code before PR
- Keep commits atomic (one change per commit)
- Update documentation with code changes
- Test before committing

### DON'T ❌
- Commit directly to main
- Force push to shared branches
- Commit large files (use .gitignore)
- Commit secrets or passwords
- Leave commented-out code
- Mix feature changes with formatting