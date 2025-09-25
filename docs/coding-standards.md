# Coding Standards (Compressed)

```yaml
PRINCIPLES: [SOLID, DRY, KISS, YAGNI]

JS_MODULES:
  correct: "import/export"
  wrong: "require/module.exports"

CLASSES:
  single_responsibility: true
  mixed_concerns: false

ASYNC:
  use: "async/await"
  avoid: "callbacks"

CSS:
  scoped: "component-level"
  tokens: "var(--wa-*)"
  bem: "block__element--modifier"

NAMING:
  files: "kebab-case"
  classes: "PascalCase" 
  functions: "camelCase"
  constants: "UPPER_SNAKE_CASE"
  private: "_prefix"

IMPORTS:
  order: [node-builtins, external, internal, relative]

LIMITS:
  function_lines: 30
  file_lines: 100
  nesting_depth: 3

DOCS:
  jsdoc: required
  comments: "explain WHY not WHAT"

ERROR_HANDLING:
  specific: true
  generic_catch: false

ESLINT:
  indent: 2
  quotes: "single"
  semi: true
  no_unused_vars: "warn"
  no_console: ["warn", {allow: ["warn", "error"]}]

PRETTIER:
  semi: true
  singleQuote: true
  tabWidth: 2
  trailingComma: "none"
  printWidth: 100

COMMITS:
  format: "type: description"
  types: [feat, fix, docs, refactor]

FORBIDDEN:
  - console.log in production
  - commented-out code
  - TODO without tickets
  - magic numbers
  - deep nesting
  - starting servers

WORKFLOW:
  user_starts_server: true
  ai_edits_only: true
  no_port_conflicts: true
  context7_auto: true

ALLOWED_COMMANDS: [npm run lint, npm run test, npm run build]
FORBIDDEN_COMMANDS: [npm start, npm run dev, node server.js]
```