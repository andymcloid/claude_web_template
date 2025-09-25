# WebAwesome (Compressed)

```yaml
CRITICAL: FREE_TIER_ONLY

SETUP:
  cdn:
    css: ["themes/default.css", "styles/utilities.css"]
    js: "webawesome.js"
    html_class: "wa-theme-default wa-palette-default wa-brand-blue wa-light"
  npm: "@webawesome/webawesome"

COMPONENTS_FREE:
  - wa-button
  - wa-input
  - wa-select
  - wa-checkbox
  - wa-radio
  - wa-textarea
  - wa-card
  - wa-badge
  - wa-alert
  - wa-dialog
  - wa-drawer
  - wa-dropdown
  - wa-menu
  - wa-tooltip
  - wa-progress-bar
  - wa-spinner
  - wa-icon
  - wa-avatar
  - wa-breadcrumb
  - wa-tag
  - wa-divider

FORBIDDEN_PRO:
  - wa-data-table
  - wa-chart
  - wa-calendar
  - wa-file-upload
  - wa-color-picker
  - wa-rich-text
  - premium-icons
  - advanced-themes

USAGE:
  wait_for_defined: "await customElements.whenDefined('wa-button')"
  basic_button: '<wa-button variant="primary">Click</wa-button>'
  with_icon: '<wa-button><wa-icon name="gear"></wa-icon>Settings</wa-button>'

THEMING:
  css_props: "var(--wa-color-primary-600)"
  tokens: ["--wa-space-*", "--wa-color-*", "--wa-font-*", "--wa-border-*"]
  custom_theme: "define :root variables"

ICONS_FREE:
  library: "bootstrap-icons"
  usage: '<wa-icon name="house"></wa-icon>'
  size: "font-size controls size"

FORMS:
  validation: "built-in HTML5"
  event: "wa-change"
  value: ".value property"

RULES:
  - no_pro_features
  - use_free_components_only
  - no_premium_icons
  - no_advanced_themes
  - css_props_for_styling
```