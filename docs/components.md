# Component Architecture

**This is the single source of truth for component patterns. No other document should duplicate this information.**

## Component Structure

### File Organization
```
components/
└── user-card/
    ├── user-card.js    # Component logic
    └── user-card.css   # Component styles
```

### Basic Component Template
```javascript
// components/user-card/user-card.js
export class UserCard extends HTMLElement {
  constructor() {
    super();
    this.data = null;
  }

  connectedCallback() {
    this.render();
    this.attachEvents();
  }

  disconnectedCallback() {
    this.cleanup();
  }

  render() {
    this.innerHTML = `
      <wa-card>
        <div slot="header">
          <wa-avatar label="${this.data?.name}"></wa-avatar>
        </div>
        <p>${this.data?.bio || 'No bio available'}</p>
      </wa-card>
    `;
  }

  attachEvents() {
    // Event listeners here
  }

  cleanup() {
    // Remove event listeners
  }
}

// Register component
customElements.define('user-card', UserCard);
```

## Component Rules

### 1. Always Extend WebAwesome
```javascript
// ✅ CORRECT - Use WebAwesome components
render() {
  return `
    <wa-card>
      <wa-button variant="brand">Click</wa-button>
    </wa-card>
  `;
}

// ❌ WRONG - Custom HTML
render() {
  return `
    <div class="card">
      <button style="color: blue">Click</button>
    </div>
  `;
}
```

### 2. Paired Files
```
✅ CORRECT
user-card/
  user-card.js      # Logic
  user-card.css     # Styles

❌ WRONG
user-card.js        # Inline styles
UserCard.jsx        # Wrong extension
user-card.ts        # TypeScript
```

### 3. Component Lifecycle
```javascript
class MyComponent extends HTMLElement {
  // 1. Constructor - initialization
  constructor() {
    super();
    this.state = {};
  }

  // 2. Connected - DOM insertion
  connectedCallback() {
    this.render();
    this.attachEvents();
  }

  // 3. Disconnected - DOM removal
  disconnectedCallback() {
    this.cleanup();
  }

  // 4. Attribute changed
  static get observedAttributes() {
    return ['data-user'];
  }

  attributeChangedCallback(name, oldValue, newValue) {
    if (oldValue !== newValue) {
      this.handleAttributeChange(name, newValue);
    }
  }
}
```

## Component Categories

### Display Components
Components that show data without user interaction:
```javascript
// components/info-panel/info-panel.js
export class InfoPanel extends HTMLElement {
  render() {
    return `
      <wa-card>
        <h3 slot="header">${this.title}</h3>
        <p>${this.content}</p>
      </wa-card>
    `;
  }
}
```

### Form Components
Components that handle user input:
```javascript
// components/login-form/login-form.js
export class LoginForm extends HTMLElement {
  render() {
    return `
      <form>
        <wa-input label="Email" type="email" required></wa-input>
        <wa-input label="Password" type="password" required></wa-input>
        <wa-button type="submit" variant="brand">Login</wa-button>
      </form>
    `;
  }

  handleSubmit(event) {
    event.preventDefault();
    // Validate and submit
  }
}
```

### Container Components
Components that organize other components:
```javascript
// components/dashboard/dashboard.js
export class Dashboard extends HTMLElement {
  render() {
    return `
      <div class="dashboard-grid">
        <user-stats></user-stats>
        <activity-feed></activity-feed>
        <quick-actions></quick-actions>
      </div>
    `;
  }
}
```

## Data Handling

### Props via Attributes
```javascript
// Setting data
<user-card data-user='{"name":"John","id":123}'></user-card>

// Reading data
class UserCard extends HTMLElement {
  connectedCallback() {
    const userData = JSON.parse(this.dataset.user || '{}');
    this.render(userData);
  }
}
```

### Events and Communication
```javascript
// Dispatching custom events
class UserCard extends HTMLElement {
  selectUser() {
    this.dispatchEvent(new CustomEvent('user-selected', {
      detail: { userId: this.userId },
      bubbles: true,
      composed: true
    }));
  }
}

// Listening to events
document.addEventListener('user-selected', (event) => {
  console.log('User selected:', event.detail.userId);
});
```

## Styling Components

### Component CSS
```css
/* components/user-card/user-card.css */

/* Scope styles to component */
user-card {
  display: block;
  margin: var(--wa-space-m);
}

/* Use BEM for internal elements */
.user-card__header {
  padding: var(--wa-space-s);
  background: var(--wa-color-neutral-50);
}

.user-card__title {
  font-size: var(--wa-font-size-l);
  color: var(--wa-color-brand-600);
}

/* Never use global selectors */
/* ❌ WRONG */
h1 { font-size: 32px; }
.title { color: red; }
```

### Loading Component Styles
```javascript
// In component
class UserCard extends HTMLElement {
  connectedCallback() {
    // Load component CSS
    if (!document.querySelector('#user-card-styles')) {
      const link = document.createElement('link');
      link.id = 'user-card-styles';
      link.rel = 'stylesheet';
      link.href = '/components/user-card/user-card.css';
      document.head.appendChild(link);
    }
    
    this.render();
  }
}
```

## Best Practices

### DO ✅
- Keep components small and focused
- Use WebAwesome components as base
- Maintain clear separation of concerns
- Document component API with JSDoc
- Handle loading and error states
- Clean up event listeners

### DON'T ❌
- Mix business logic with UI
- Create deeply nested components
- Use inline styles
- Access DOM outside component
- Make API calls directly
- Store sensitive data in attributes

## Component Testing Pattern
```javascript
// Simple component test
async function testUserCard() {
  // Create component
  const card = document.createElement('user-card');
  card.dataset.user = JSON.stringify({
    name: 'Test User',
    bio: 'Test bio'
  });
  
  // Add to DOM
  document.body.appendChild(card);
  
  // Wait for render
  await customElements.whenDefined('user-card');
  
  // Assert
  const avatar = card.querySelector('wa-avatar');
  console.assert(avatar?.label === 'Test User', 'Avatar label should match');
  
  // Cleanup
  card.remove();
}
```

## Import/Export Pattern
```javascript
// Export component
// components/user-card/user-card.js
export class UserCard extends HTMLElement { }
customElements.define('user-card', UserCard);

// Import and use
// js/app.js
import { UserCard } from '../components/user-card/user-card.js';

// Component is auto-registered, just use in HTML
document.body.innerHTML = '<user-card></user-card>';
```