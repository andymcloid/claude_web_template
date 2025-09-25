# Technology Stack (Compressed)

```yaml
MANDATORY:
  runtime: node18+
  modules: ES2022+
  server: express4
  database: sqlite3
  ui: webawesome-free
  config: dotenv

FORBIDDEN:
  - typescript
  - commonjs  
  - webawesome-pro
  - react/vue/angular
  - sass/less
  - webpack
  - mongodb/postgresql

PACKAGE_JSON:
  type: module
  engines: ">=18.0.0"
  scripts:
    start: "node server.js"
    dev: "nodemon server.js" 
    lint: "eslint ."
    format: "prettier --write ."

DEPS:
  prod: [express, dotenv, sqlite3]
  dev: [nodemon, eslint, prettier]
  optional: [bcrypt, jsonwebtoken, cors, helmet]

WEBAWESOME:
  cdn: "https://early.webawesome.com/webawesome@3.0.0-beta.6/dist/"
  files: ["webawesome.css", "webawesome.loader.js"]
  npm: "webawesome"

BROWSERS: [modern, es2022+, no-ie11]

TOOLS:
  required: [node18+, npm, git]
  recommended: [vscode, eslint-ext, prettier-ext, sqlite-viewer]
  mcp: context7-auto

ENV_VARS:
  PORT: 3000
  NODE_ENV: development  
  DATABASE_PATH: "./database/app.db"
  SESSION_SECRET: "change-in-production"
  JWT_SECRET: "change-in-production"

RULES:
  - es-modules-everywhere
  - no-build-step
  - no-transpilation
  - sqlite-only
  - webawesome-free-only
```