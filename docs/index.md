# Documentation Index (Compressed)

🚨 **ALL RULES IN [../CLAUDE.md](../CLAUDE.md) YAML SECTION**

```yaml
DOCS_COMPRESSED:
  project-structure.md: "folder structure (YAML)"
  technology-stack.md: "tech choices (YAML)"
  coding-standards.md: "code style (YAML)"
  webawesome.md: "ui framework (YAML)"
  
DOCS_VERBOSE:
  components.md: "component patterns"
  api-design.md: "backend api"
  database.md: "data layer"
  security.md: "security rules"
  git-workflow.md: "version control"
  context7-integration.md: "mcp integration"

READING_ORDER:
  new_projects: [technology-stack.md, project-structure.md, coding-standards.md]
  ui_dev: [webawesome.md, components.md]
  backend_dev: [api-design.md, database.md]

CRITICAL_RULES:
  - no_typescript
  - no_webawesome_pro
  - no_inline_styles
  - no_hardcoded_secrets
  - no_mixed_concerns
  - no_starting_applications

CONTEXT7: automatic_for_libraries

CHECKLIST:
  - structure_followed
  - tech_stack_approved
  - coding_standards_met
  - components_structured
  - webawesome_free_only
  - api_patterns_followed
  - security_met
  - git_workflow_followed
```