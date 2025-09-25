# Project Structure (Compressed)

```yaml
STRUCTURE:
  root:
    docs: "project documentation"
    assets: "images, fonts, static files"
    components: "ui components (paired js+css)"
    css: "global styles, webawesome overrides"
    database: "all db logic"
    js: "app entry points"
    modules: "reusable utilities"
    api: "backend controllers"
    public: "static files for express"
    views: "html templates"
    files: [".env", ".gitignore", "CLAUDE.md", "package.json", "server.js"]

COMPONENT_STRUCTURE:
  pattern: "components/[name]/[name].js + [name].css"
  paired: true
  no_mixed_files: true

API_STRUCTURE:
  controllers_only: true
  extends: "BaseApi.js"
  no_db_logic: true

DATABASE_STRUCTURE:
  isolation: complete
  models: "database/models/"
  migrations: "database/migrations/"
  connection: "database/connection.js"

MODULES_STRUCTURE:
  reusable_only: true
  helpers: "modules/helpers/"
  no_component_specific: true

FILE_MAPPING:
  ui_components: "components/[name]/"
  component_styles: "components/[name]/"
  global_css: "css/"
  images: "assets/"
  api_controllers: "api/"
  db_models: "database/models/"
  helpers: "modules/helpers/"
  templates: "views/"
  client_js: "js/"
  static: "public/"

REQUIRED_FILES: [server.js, CLAUDE.md, package.json, .env, .gitignore]

SETUP_COMMANDS:
  - "mkdir -p assets components css database/migrations database/models"
  - "mkdir -p js modules/helpers api public views docs"
  - "npm init -y"
  - "npm pkg set type=module"

RULES:
  - never_deviate_structure
  - no_typescript_files
  - components_always_paired
  - database_isolated
  - single_entry_point
```