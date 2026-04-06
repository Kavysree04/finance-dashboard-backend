=== finance-dashboard-backend combined source file ===

---
package.json
---
{
  "name": "finance-dashboard-backend",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "scripts": {
    "start": "node src/index.js",
    "dev": "nodemon src/index.js",
    "test": "echo \"No tests configured yet\" && exit 0"
  },
  "dependencies": {
    "better-sqlite3": "^8.4.0",
    "cors": "^2.8.5",
    "express": "^4.18.4",
    "nanoid": "^5.0.4"
  },
  "devDependencies": {
    "nodemon": "^3.0.1"
  }
}


---
.gitignore
---
node_modules/
data/
.DS_Store
npm-debug.log*
yarn-debug.log*
yarn-error.log*


---
README.md
---
# Finance Data Processing and Access Control Backend

A simple Node.js + Express backend for a finance dashboard assignment. The project demonstrates users with roles, financial records management, summary analytics, and role-based access control.

## Stack

- Node.js
- Express
- SQLite (`better-sqlite3`)
- Role-based access control middleware

## Features

- User management: create users, assign roles, manage active/inactive status
- Record CRUD: create, read, update, delete financial entries
- Dashboard summaries: total income, total expense, net balance, category totals, recent activity
- Access control:
  - `viewer`: read-only access
  - `analyst`: record view + summaries
  - `admin`: full management
- Simple token-based authentication via `Authorization: Bearer <token>`
- Validation and error handling for invalid payloads and permissions

## Setup

1. Install dependencies:

```bash
npm install
```

2. Start the server:

```bash
npm start
```

The backend runs on `http://localhost:4000` by default.

## Default Admin User

A default admin user is seeded when the database is first created.

- email: `admin@finance.local`
- token: `admintoken123`

Use this token in the `Authorization` header to manage users and records.

## API Overview

### Authentication

- `POST /auth/login` — login with `{ "email": "..." }`
- `GET /auth/me` — get authenticated user profile

### Users (admin only)

- `GET /users`
- `POST /users`
- `PATCH /users/:id`

### Records

- `GET /records`
- `GET /records/:id`
- `POST /records` (admin only)
- `PATCH /records/:id` (admin only)
- `DELETE /records/:id` (admin only)

### Summaries

- `GET /summaries`

## Assumptions

- Authentication is token-based and intentionally simple for a small assignment.
- Roles are stored as `viewer`, `analyst`, and `admin`.
- Records are persisted in an SQLite file under `data/finance.db`.
- The project is intentionally structured for clarity and maintainability.


---
src/index.js
---
import express from 'express';
import cors from 'cors';
import { initializeDatabase } from './db.js';
import authRoutes from './routes/auth.js';
import userRoutes from './routes/users.js';
import recordRoutes from './routes/records.js';
import summaryRoutes from './routes/summaries.js';
import { errorHandler } from './middleware/errorHandler.js';

const app = express();
const PORT = process.env.PORT || 4000;

app.use(cors());
app.use(express.json());

initializeDatabase();

app.use('/auth', authRoutes);
app.use('/users', userRoutes);
app.use('/records', recordRoutes);
app.use('/summaries', summaryRoutes);

app.use((req, res) => {
  res.status(404).json({ error: 'Endpoint not found' });
});

app.use(errorHandler);

app.listen(PORT, () => {
  console.log(`Finance backend running on http://localhost:${PORT}`);
});


---
src/db.js
---
import Database from 'better-sqlite3';
import fs from 'fs';
import path from 'path';
import { nanoid } from 'nanoid';

const __dirname = path.dirname(new URL(import.meta.url).pathname);
const dataDir = path.resolve(__dirname, '..', 'data');
const dbPath = path.resolve(dataDir, 'finance.db');

fs.mkdirSync(dataDir, { recursive: true });
const db = new Database(dbPath);

function initializeDatabase() {
  db.exec(`
    CREATE TABLE IF NOT EXISTS users (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      name TEXT NOT NULL,
      email TEXT NOT NULL UNIQUE,
      role TEXT NOT NULL CHECK(role IN ('viewer', 'analyst', 'admin')),
      status TEXT NOT NULL CHECK(status IN ('active', 'inactive')),
      token TEXT NOT NULL UNIQUE,
      created_at TEXT NOT NULL
    );

    CREATE TABLE IF NOT EXISTS records (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      amount REAL NOT NULL,
      type TEXT NOT NULL CHECK(type IN ('income', 'expense')),
      category TEXT NOT NULL,
      date TEXT NOT NULL,
      notes TEXT,
      created_by INTEGER NOT NULL,
      created_at TEXT NOT NULL,
      updated_at TEXT,
      FOREIGN KEY (created_by) REFERENCES users(id)
    );
  `);

  const existingAdmin = db.prepare('SELECT id FROM users WHERE role = ?').get('admin');
  if (!existingAdmin) {
    const now = new Date().toISOString();
    db.prepare(`
      INSERT INTO users (name, email, role, status, token, created_at)
      VALUES (?, ?, 'admin', 'active', ?, ?)
    `).run('Default Admin', 'admin@finance.local', 'admintoken123', now);
  }
}

export { db, initializeDatabase };


---
src/store.js
---
import { db } from './db.js';

const ROLE_SET = ['viewer', 'analyst', 'admin'];
const STATUS_SET = ['active', 'inactive'];
const RECORD_TYPES = ['income', 'expense'];

export function getUserByEmail(email) {
  return db.prepare('SELECT * FROM users WHERE email = ?').get(email.toLowerCase());
}

export function getUserByToken(token) {
  return db.prepare('SELECT id, name, email, role, status, token, created_at FROM users WHERE token = ?').get(token);
}

export function getUserById(id) {
  return db.prepare('SELECT id, name, email, role, status, token, created_at FROM users WHERE id = ?').get(id);
}

export function listUsers() {
  return db.prepare('SELECT id, name, email, role, status, created_at FROM users ORDER BY created_at DESC').all();
}

export function createUser({ name, email, role, status, token, createdAt }) {
  const stmt = db.prepare(`
    INSERT INTO users (name, email, role, status, token, created_at)
    VALUES (?, ?, ?, ?, ?, ?)
  `);
  const result = stmt.run(name, email.toLowerCase(), role, status, token, createdAt);
  return getUserById(result.lastInsertRowid);
}

export function updateUser(id, changes) {
  const existing = getUserById(id);
  if (!existing) return null;

  const updated = {
    name: changes.name ?? existing.name,
    email: changes.email ? changes.email.toLowerCase() : existing.email,
    role: changes.role ?? existing.role,
    status: changes.status ?? existing.status
  };

  db.prepare(`
    UPDATE users
    SET name = ?, email = ?, role = ?, status = ?
    WHERE id = ?
  `).run(updated.name, updated.email, updated.role, updated.status, id);

  return getUserById(id);
}

export function createRecord({ amount, type, category, date, notes, createdBy, createdAt }) {
  const stmt = db.prepare(`
    INSERT INTO records (amount, type, category, date, notes, created_by, created_at)
    VALUES (?, ?, ?, ?, ?, ?, ?)
  `);
  const result = stmt.run(amount, type, category, date, notes, createdBy, createdAt);
  return getRecordById(result.lastInsertRowid);
}

export function getRecordById(id) {
  return db.prepare(`
    SELECT r.*, u.name AS created_by_name, u.email AS created_by_email
    FROM records r
    JOIN users u ON u.id = r.created_by
    WHERE r.id = ?
  `).get(id);
}

export function updateRecord(id, changes) {
  const existing = db.prepare('SELECT * FROM records WHERE id = ?').get(id);
  if (!existing) return null;

  const updated = {
    amount: changes.amount ?? existing.amount,
    type: changes.type ?? existing.type,
    category: changes.category ?? existing.category,
    date: changes.date ?? existing.date,
    notes: changes.notes ?? existing.notes,
    updatedAt: new Date().toISOString()
  };

  db.prepare(`
    UPDATE records
    SET amount = ?, type = ?, category = ?, date = ?, notes = ?, updated_at = ?
    WHERE id = ?
  `).run(updated.amount, updated.type, updated.category, updated.date, updated.notes, updated.updatedAt, id);

  return getRecordById(id);
}

export function deleteRecord(id) {
  const result = db.prepare('DELETE FROM records WHERE id = ?').run(id);
  return result.changes > 0;
}

export function listRecords({ type, category, dateFrom, dateTo, search, limit = 50, offset = 0 }) {
  const conditions = [];
  const params = [];

  if (type && RECORD_TYPES.includes(type)) {
    conditions.push('r.type = ?');
    params.push(type);
  }
  if (category) {
    conditions.push('LOWER(r.category) = ?');
    params.push(category.toLowerCase());
  }
  if (dateFrom) {
    conditions.push('date(r.date) >= date(?)');
    params.push(dateFrom);
  }
  if (dateTo) {
    conditions.push('date(r.date) <= date(?)');
    params.push(dateTo);
  }
  if (search) {
    conditions.push('(LOWER(r.notes) LIKE ? OR LOWER(r.category) LIKE ?)');
    params.push(`%${search.toLowerCase()}%`, `%${search.toLowerCase()}%`);
  }

  const sql = `
    SELECT r.*, u.name AS created_by_name, u.email AS created_by_email
    FROM records r
    JOIN users u ON u.id = r.created_by
    ${conditions.length ? `WHERE ${conditions.join(' AND ')}` : ''}
    ORDER BY date(r.date) DESC, r.id DESC
    LIMIT ? OFFSET ?
  `;

  return db.prepare(sql).all(...params, limit, offset);
}

export function getSummaryOverview() {
  const income = db.prepare("SELECT IFNULL(SUM(amount), 0) AS total FROM records WHERE type = 'income'").get().total;
  const expense = db.prepare("SELECT IFNULL(SUM(amount), 0) AS total FROM records WHERE type = 'expense'").get().total;
  return {
    totalIncome: income,
    totalExpense: expense,
    netBalance: income - expense
  };
}

export function getCategoryTotals() {
  return db.prepare(`
    SELECT category,
      SUM(CASE WHEN type = 'income' THEN amount ELSE 0 END) AS income,
      SUM(CASE WHEN type = 'expense' THEN amount ELSE 0 END) AS expense,
      SUM(CASE WHEN type = 'income' THEN amount ELSE -amount END) AS net
    FROM records
    GROUP BY category
    ORDER BY net DESC
  `).all();
}

export function getRecentRecords(limit = 5) {
  return db.prepare(`
    SELECT r.*, u.name AS created_by_name, u.email AS created_by_email
    FROM records r
    JOIN users u ON u.id = r.created_by
    ORDER BY date(r.date) DESC, r.id DESC
    LIMIT ?
  `).all(limit);
}

export function validateUserPayload(payload) {
  const errors = [];
  if (!payload.name || typeof payload.name !== 'string') {
    errors.push('name is required');
  }
  if (!payload.email || typeof payload.email !== 'string' || !payload.email.includes('@')) {
    errors.push('valid email is required');
  }
  if (!ROLE_SET.includes(payload.role)) {
    errors.push(`role must be one of ${ROLE_SET.join(', ')}`);
  }
  if (!STATUS_SET.includes(payload.status)) {
    errors.push(`status must be one of ${STATUS_SET.join(', ')}`);
  }
  return errors;
}

export function validateRecordPayload(payload, allowPartial = false) {
  const errors = [];
  if (!allowPartial || payload.amount !== undefined) {
    if (typeof payload.amount !== 'number' || Number.isNaN(payload.amount) || payload.amount <= 0) {
      errors.push('amount must be a positive number');
    }
  }
  if (!allowPartial || payload.type !== undefined) {
    if (!RECORD_TYPES.includes(payload.type)) {
      errors.push(`type must be one of ${RECORD_TYPES.join(', ')}`);
    }
  }
  if (!allowPartial || payload.category !== undefined) {
    if (!payload.category || typeof payload.category !== 'string') {
      errors.push('category is required');
    }
  }
  if (!allowPartial || payload.date !== undefined) {
    const date = new Date(payload.date);
    if (Number.isNaN(date.getTime())) {
      errors.push('date must be a valid ISO date string');
    }
  }
  if (payload.notes !== undefined && typeof payload.notes !== 'string') {
    errors.push('notes must be a string');
  }
  return errors;
}


---
src/middleware/auth.js
---
import { getUserByToken } from '../store.js';

function extractBearerToken(header) {
  if (!header) return null;
  const matches = header.match(/^Bearer\s+(.+)$/i);
  return matches ? matches[1] : null;
}

export async function authMiddleware(req, res, next) {
  try {
    const token = extractBearerToken(req.headers.authorization || '');
    if (!token) {
      return res.status(401).json({ error: 'Missing Authorization token' });
    }

    const user = getUserByToken(token);
    if (!user) {
      return res.status(401).json({ error: 'Invalid token' });
    }

    if (user.status !== 'active') {
      return res.status(403).json({ error: 'User account is inactive' });
    }

    req.user = user;
    next();
  } catch (error) {
    next(error);
  }
}

export function requireRole(...allowedRoles) {
  return (req, res, next) => {
    if (!req.user) {
      return res.status(401).json({ error: 'Not authenticated' });
    }
    if (!allowedRoles.includes(req.user.role)) {
      return res.status(403).json({ error: 'Access denied' });
    }
    next();
  };
}


---
src/middleware/errorHandler.js
---
export function errorHandler(err, req, res, next) {
  console.error(err);
  const status = err.status || 500;
  res.status(status).json({ error: err.message || 'Internal server error' });
}


---
src/routes/auth.js
---
import express from 'express';
import { getUserByEmail } from '../store.js';
import { authMiddleware } from '../middleware/auth.js';

const router = express.Router();

router.post('/login', (req, res) => {
  const { email } = req.body;
  if (!email || typeof email !== 'string') {
    return res.status(400).json({ error: 'Email is required' });
  }

  const user = getUserByEmail(email);
  if (!user) {
    return res.status(401).json({ error: 'User not found' });
  }
  if (user.status !== 'active') {
    return res.status(403).json({ error: 'User account is inactive' });
  }

  return res.json({
    id: user.id,
    name: user.name,
    email: user.email,
    role: user.role,
    token: user.token
  });
});

router.get('/me', authMiddleware, (req, res) => {
  res.json(req.user);
});

export default router;


---
src/routes/users.js
---
import express from 'express';
import { nanoid } from 'nanoid';
import { authMiddleware, requireRole } from '../middleware/auth.js';
import { createUser, listUsers, getUserById, updateUser, validateUserPayload, getUserByEmail } from '../store.js';

const router = express.Router();
router.use(authMiddleware);

router.get('/', requireRole('admin'), (req, res) => {
  const users = listUsers();
  res.json(users);
});

router.post('/', requireRole('admin'), (req, res) => {
  const errors = validateUserPayload(req.body);
  if (errors.length) {
    return res.status(400).json({ error: errors.join(', ') });
  }

  const existing = getUserByEmail(req.body.email);
  if (existing) {
    return res.status(409).json({ error: 'A user with that email already exists' });
  }

  const user = createUser({
    name: req.body.name,
    email: req.body.email,
    role: req.body.role,
    status: req.body.status,
    token: nanoid(24),
    createdAt: new Date().toISOString()
  });

  res.status(201).json(user);
});

router.get('/:id', requireRole('admin'), (req, res) => {
  const user = getUserById(req.params.id);
  if (!user) {
    return res.status(404).json({ error: 'User not found' });
  }
  res.json(user);
});

router.patch('/:id', requireRole('admin'), (req, res) => {
  const patchPayload = {
    role: req.body.role,
    status: req.body.status,
    name: req.body.name,
    email: req.body.email
  };

  const errors = validateUserPayload({
    name: patchPayload.name ?? 'dummy',
    email: patchPayload.email ?? 'dummy@example.com',
    role: patchPayload.role ?? 'viewer',
    status: patchPayload.status ?? 'active'
  });
  if (errors.length) {
    return res.status(400).json({ error: errors.join(', ') });
  }

  const updated = updateUser(req.params.id, patchPayload);
  if (!updated) {
    return res.status(404).json({ error: 'User not found' });
  }
  res.json(updated);
});

export default router;


---
src/routes/records.js
---
import express from 'express';
import { authMiddleware, requireRole } from '../middleware/auth.js';
import { createRecord, getRecordById, updateRecord, deleteRecord, listRecords, validateRecordPayload } from '../store.js';

const router = express.Router();
router.use(authMiddleware);

router.get('/', (req, res) => {
  const filters = {
    type: req.query.type,
    category: req.query.category,
    dateFrom: req.query.dateFrom,
    dateTo: req.query.dateTo,
    search: req.query.search,
    limit: Number(req.query.limit) || 50,
    offset: Number(req.query.offset) || 0
  };
  const records = listRecords(filters);
  res.json(records);
});

router.post('/', requireRole('admin'), (req, res) => {
  const errors = validateRecordPayload(req.body);
  if (errors.length) {
    return res.status(400).json({ error: errors.join(', ') });
  }

  const record = createRecord({
    amount: req.body.amount,
    type: req.body.type,
    category: req.body.category,
    date: new Date(req.body.date).toISOString(),
    notes: req.body.notes || '',
    createdBy: req.user.id,
    createdAt: new Date().toISOString()
  });
  res.status(201).json(record);
});

router.get('/:id', (req, res) => {
  const record = getRecordById(req.params.id);
  if (!record) {
    return res.status(404).json({ error: 'Record not found' });
  }
  res.json(record);
});

router.patch('/:id', requireRole('admin'), (req, res) => {
  const errors = validateRecordPayload(req.body, true);
  if (errors.length) {
    return res.status(400).json({ error: errors.join(', ') });
  }

  const changes = {
    amount: req.body.amount,
    type: req.body.type,
    category: req.body.category,
    date: req.body.date ? new Date(req.body.date).toISOString() : undefined,
    notes: req.body.notes
  };

  const record = updateRecord(req.params.id, changes);
  if (!record) {
    return res.status(404).json({ error: 'Record not found' });
  }
  res.json(record);
});

router.delete('/:id', requireRole('admin'), (req, res) => {
  const success = deleteRecord(req.params.id);
  if (!success) {
    return res.status(404).json({ error: 'Record not found' });
  }
  res.status(204).send();
});

export default router;


---
src/routes/summaries.js
---
import express from 'express';
import { authMiddleware } from '../middleware/auth.js';
import { getSummaryOverview, getCategoryTotals, getRecentRecords } from '../store.js';

const router = express.Router();
router.use(authMiddleware);

router.get('/', (req, res) => {
  const overview = getSummaryOverview();
  const categoryTotals = getCategoryTotals();
  const recentActivity = getRecentRecords(5);

  res.json({
    overview,
    categoryTotals,
    recentActivity
  });
});

export default router;


