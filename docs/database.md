# Database Architecture

**This is the single source of truth for database patterns. No other document should duplicate this information.**

## Technology

- **SQLite** - File-based database
- **Location** - All DB logic in `/database/` folder
- **No ORM** - Direct SQL queries for simplicity

## Connection Setup

```javascript
// database/connection.js
import sqlite3 from 'sqlite3';
import path from 'path';
import { fileURLToPath } from 'url';

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

const dbPath = process.env.DATABASE_PATH || path.join(__dirname, 'app.db');

export const db = new sqlite3.Database(dbPath, (err) => {
  if (err) {
    console.error('Database connection failed:', err);
    process.exit(1);
  }
  console.log('Connected to SQLite database');
});

// Enable foreign keys
db.run('PRAGMA foreign_keys = ON');

// Promisify for async/await
export function runQuery(sql, params = []) {
  return new Promise((resolve, reject) => {
    db.run(sql, params, function(err) {
      if (err) reject(err);
      else resolve({ id: this.lastID, changes: this.changes });
    });
  });
}

export function getOne(sql, params = []) {
  return new Promise((resolve, reject) => {
    db.get(sql, params, (err, row) => {
      if (err) reject(err);
      else resolve(row);
    });
  });
}

export function getAll(sql, params = []) {
  return new Promise((resolve, reject) => {
    db.all(sql, params, (err, rows) => {
      if (err) reject(err);
      else resolve(rows);
    });
  });
}
```

## Model Pattern

```javascript
// database/models/UserModel.js
import { runQuery, getOne, getAll } from '../connection.js';

export class UserModel {
  static async createTable() {
    const sql = `
      CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        email TEXT UNIQUE NOT NULL,
        name TEXT NOT NULL,
        password_hash TEXT NOT NULL,
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
      )
    `;
    return runQuery(sql);
  }
  
  static async findAll() {
    return getAll('SELECT id, email, name, created_at FROM users');
  }
  
  static async findById(id) {
    return getOne('SELECT id, email, name, created_at FROM users WHERE id = ?', [id]);
  }
  
  static async findByEmail(email) {
    return getOne('SELECT * FROM users WHERE email = ?', [email]);
  }
  
  static async create(data) {
    const { email, name, passwordHash } = data;
    const sql = 'INSERT INTO users (email, name, password_hash) VALUES (?, ?, ?)';
    const result = await runQuery(sql, [email, name, passwordHash]);
    return { id: result.id, email, name };
  }
  
  static async update(id, data) {
    const { email, name } = data;
    const sql = `
      UPDATE users 
      SET email = ?, name = ?, updated_at = CURRENT_TIMESTAMP 
      WHERE id = ?
    `;
    await runQuery(sql, [email, name, id]);
    return this.findById(id);
  }
  
  static async delete(id) {
    return runQuery('DELETE FROM users WHERE id = ?', [id]);
  }
}
```

## Migrations

### Migration Structure
```javascript
// database/migrations/001_create_users.js
export const up = async (db) => {
  await db.run(`
    CREATE TABLE users (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      email TEXT UNIQUE NOT NULL,
      name TEXT NOT NULL
    )
  `);
};

export const down = async (db) => {
  await db.run('DROP TABLE IF EXISTS users');
};
```

### Migration Runner
```javascript
// database/migrate.js
import { db } from './connection.js';
import fs from 'fs/promises';
import path from 'path';

export async function runMigrations() {
  // Create migrations table
  await runQuery(`
    CREATE TABLE IF NOT EXISTS migrations (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      filename TEXT UNIQUE NOT NULL,
      executed_at DATETIME DEFAULT CURRENT_TIMESTAMP
    )
  `);
  
  // Get executed migrations
  const executed = await getAll('SELECT filename FROM migrations');
  const executedFiles = new Set(executed.map(m => m.filename));
  
  // Read migration files
  const migrationDir = path.join(__dirname, 'migrations');
  const files = await fs.readdir(migrationDir);
  const migrations = files.filter(f => f.endsWith('.js')).sort();
  
  // Run pending migrations
  for (const file of migrations) {
    if (!executedFiles.has(file)) {
      console.log(`Running migration: ${file}`);
      const migration = await import(`./migrations/${file}`);
      await migration.up(db);
      await runQuery('INSERT INTO migrations (filename) VALUES (?)', [file]);
    }
  }
}
```

## Relationships

### One-to-Many
```javascript
// Users have many posts
CREATE TABLE posts (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  user_id INTEGER NOT NULL,
  title TEXT NOT NULL,
  content TEXT,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

// Query with join
static async findUserWithPosts(userId) {
  const user = await getOne('SELECT * FROM users WHERE id = ?', [userId]);
  if (user) {
    user.posts = await getAll('SELECT * FROM posts WHERE user_id = ?', [userId]);
  }
  return user;
}
```

### Many-to-Many
```javascript
// Users and roles (many-to-many)
CREATE TABLE roles (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name TEXT UNIQUE NOT NULL
);

CREATE TABLE user_roles (
  user_id INTEGER NOT NULL,
  role_id INTEGER NOT NULL,
  PRIMARY KEY (user_id, role_id),
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (role_id) REFERENCES roles(id) ON DELETE CASCADE
);

// Query with joins
static async findUserRoles(userId) {
  return getAll(`
    SELECT r.* FROM roles r
    JOIN user_roles ur ON r.id = ur.role_id
    WHERE ur.user_id = ?
  `, [userId]);
}
```

## Transactions

```javascript
export function transaction(callback) {
  return new Promise((resolve, reject) => {
    db.serialize(() => {
      db.run('BEGIN TRANSACTION');
      
      try {
        const result = callback();
        db.run('COMMIT');
        resolve(result);
      } catch (error) {
        db.run('ROLLBACK');
        reject(error);
      }
    });
  });
}

// Usage
await transaction(async () => {
  await UserModel.create(userData);
  await PostModel.create(postData);
});
```

## Indexes

```sql
-- Add indexes for frequently queried columns
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_posts_user_id ON posts(user_id);
CREATE INDEX idx_posts_created_at ON posts(created_at);
```

## Seeds

```javascript
// database/seeds/users.js
export async function seedUsers() {
  const users = [
    { email: 'admin@example.com', name: 'Admin', passwordHash: '...' },
    { email: 'user@example.com', name: 'User', passwordHash: '...' }
  ];
  
  for (const user of users) {
    await UserModel.create(user);
  }
}
```

## Backup Strategy

```javascript
// database/backup.js
import fs from 'fs';
import path from 'path';

export function backupDatabase() {
  const timestamp = new Date().toISOString().replace(/[:.]/g, '-');
  const backupPath = path.join(__dirname, 'backups', `backup-${timestamp}.db`);
  
  fs.copyFileSync(
    process.env.DATABASE_PATH,
    backupPath
  );
  
  console.log(`Database backed up to: ${backupPath}`);
}
```

## Best Practices

### DO ✅
- Use parameterized queries (prevent SQL injection)
- Create indexes for foreign keys
- Use transactions for multi-table operations
- Backup database regularly
- Use migrations for schema changes

### DON'T ❌
- Store passwords as plain text
- Use string concatenation for queries
- Delete records without cascade consideration
- Modify production DB without backup
- Use SELECT * in production code