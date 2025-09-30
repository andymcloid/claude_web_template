# Claude Code Project Context

## 🚨 SINGLE SOURCE OF TRUTH - RULES
```yaml
# CRITICAL - PROJECT BREAKING RULES
NEVER:
  exec: [npm start, npm run dev, node server.js, nodemon]
  lang: [typescript, .ts, tsc, tsx]
  ui: [webawesome-pro, premium-icons, advanced-components]
  secrets: [hardcoded-keys, inline-tokens, plain-passwords]
  styles: [inline-style, style-attr, embedded-css]

ALWAYS:
  modules: ES
  context7: auto
  env: .env
  css: tailwind

STACK: [node18+, express, sqlite, tailwindcss, webawesome-free, dotenv]

WORKFLOW:
  user_starts_apps: true
  ai_edits_only: true
  no_port_conflicts: true
  
STRUCTURE:
  components: "kebab-case/component.js"
  styles: "tailwind-classes"
  no_typescript_files: true
  single_entry_point: "server.js"

CONTEXT7:
  auto_library_help: true
  no_manual_requests: true
```

## 🏗️ Mode
- TEMPLATE.md exists = template mode  
- Missing = project mode

## 📚 Docs
Compressed YAML docs in `docs/` folder - only read if needed

## 🎯 Project-Specific Notes

<!-- Add project-specific configuration, API endpoints, or special requirements here -->

### Tailwind CSS Setup
- Use Tailwind CSS utility classes for all styling
- Configure in `tailwind.config.js`
- Include via `@tailwind` directives in main CSS file
- Build process handles CSS compilation

### Development Commands
```bash
npm start    # Start server
npm run dev  # Development mode
npm test     # Run tests
npm run lint # Check code style
```

### Environment Status
- [ ] .env file configured
- [ ] Database initialized
- [ ] Dependencies installed

---

**Remember**: The `/docs/` folder is the single source of truth. If you see conflicting information elsewhere, the docs folder takes precedence.