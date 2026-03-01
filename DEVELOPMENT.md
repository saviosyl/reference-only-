# MetaMech Simulation Studio - Development Guide

Quick reference for developers working on MetaMech Simulation Studio.

---

## Quick Start

```bash
# Install all dependencies
npm run install:all

# Start development servers
npm run dev
# Frontend: http://localhost:5173
# Backend: http://localhost:3001

# Or start separately:
npm run dev:frontend
npm run dev:backend
```

---

## Project Structure Overview

```
metamech-simulation-studio/
├── backend/                 # Node.js + Express API
│   ├── src/
│   │   ├── routes/         # API endpoints
│   │   ├── middleware/     # Auth, validation
│   │   ├── database/       # DB connection
│   │   └── server.ts       # Express app
│   └── schema.sql          # Database schema
│
├── frontend/               # React + TypeScript
│   ├── src/
│   │   ├── components/     # Reusable components
│   │   │   └── editor/    # Editor-specific
│   │   ├── pages/         # Route pages
│   │   ├── stores/        # Zustand state
│   │   └── App.tsx        # Main app
│   └── public/            # Static assets
│
└── README.md              # Main documentation
```

---

## Key Technologies

### Frontend
- **React 18** - UI framework
- **TypeScript** - Type safety
- **Three.js** - 3D rendering
- **@react-three/fiber** - React Three.js
- **Zustand** - State management
- **Tailwind CSS** - Styling
- **Vite** - Build tool

### Backend
- **Node.js + Express** - API server
- **TypeScript** - Type safety
- **PostgreSQL** - Database
- **JWT** - Authentication
- **Multer** - File uploads

---

## State Management Architecture

### Zustand Stores

**1. authStore** (`frontend/src/stores/authStore.ts`)
- User authentication
- Login/logout/register
- Token management

```typescript
const { user, login, logout } = useAuthStore();
```

**2. projectStore** (`frontend/src/stores/projectStore.ts`)
- Project CRUD operations
- Current project state

```typescript
const { projects, createProject, updateProject } = useProjectStore();
```

**3. editorStore** (`frontend/src/stores/editorStore.ts`)
- Scene objects (nodes, assets, actors)
- Selection state
- Simulation controls

```typescript
const { processNodes, addProcessNode, selectedObjects } = useEditorStore();
```

---

## Adding New Process Module

### 1. Add to Module Definitions

**File:** `frontend/src/components/editor/LibraryPanel.tsx`

```typescript
const PROCESS_COMPONENTS: ComponentDefinition[] = [
  // ... existing modules
  {
    id: 'my-module',
    name: 'My Module',
    icon: MyIcon,
    description: 'Does something',
    category: 'Advanced'
  }
];
```

### 2. Add Default Parameters

```typescript
function getDefaultParams(type: string): Record<string, any> {
  const defaults: Record<string, any> = {
    // ... existing
    'my-module': { param1: 10, param2: 'value' }
  };
  return defaults[type] || {};
}
```

### 3. Add Visual Representation

**File:** `frontend/src/components/editor/SceneObjects.tsx`

```typescript
function ProcessNode({ node, isSelected }: any) {
  const getNodeVisual = () => {
    switch (node.type) {
      // ... existing cases
      case 'my-module':
        return (
          <Box args={[1, 1, 1]} castShadow>
            <meshStandardMaterial color="#color" />
          </Box>
        );
    }
  };
}
```

### 4. Add Simulation Logic

**File:** `frontend/public/simulation-worker.js`

```javascript
function simulateNode(node, dt) {
  switch (node.type) {
    // ... existing cases
    case 'my-module':
      simulateMyModule(node, dt);
      break;
  }
}

function simulateMyModule(node, dt) {
  // Implement simulation logic
}
```

---

## Adding New Environment Asset

Similar process to process modules:

1. Add to `ENVIRONMENT_COMPONENTS` in LibraryPanel
2. Add visual in SceneObjects `EnvironmentAsset` component
3. No simulation logic needed for static assets

---

## API Development

### Adding New Endpoint

**1. Create Route Handler**

**File:** `backend/src/routes/myroute.ts`

```typescript
import { Router } from 'express';
import { authMiddleware, AuthRequest } from '../middleware/auth';
import { query } from '../database/db';

const router = Router();
router.use(authMiddleware); // Require auth

router.get('/', async (req: AuthRequest, res) => {
  try {
    const result = await query('SELECT * FROM my_table');
    res.json({ data: result.rows });
  } catch (error) {
    res.status(500).json({ error: { message: 'Failed' } });
  }
});

export default router;
```

**2. Register Route**

**File:** `backend/src/server.ts`

```typescript
import myRoutes from './routes/myroute';
app.use('/api/myroute', myRoutes);
```

---

## Database Migrations

### Creating Migration

```bash
cd backend

# Create new migration file
cat > migrations/002_add_feature.sql << EOF
-- Add new table or modify existing
CREATE TABLE IF NOT EXISTS new_table (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
EOF
```

### Apply Migration

```bash
# Development
psql -d metamech_simulation -f migrations/002_add_feature.sql

# Production
psql -U metamech_user -d metamech_production -f migrations/002_add_feature.sql
```

---

## Testing

### Manual Testing

```bash
# Start dev servers
npm run dev

# Test in browser
open http://localhost:5173
```

### API Testing with curl

```bash
# Register
curl -X POST http://localhost:3001/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123"}'

# Login
curl -X POST http://localhost:3001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123"}'

# Get projects (with token)
curl http://localhost:3001/api/projects \
  -H "Authorization: Bearer YOUR_TOKEN"
```

---

## Common Development Tasks

### Add New Scene Preset

**File:** `frontend/src/components/editor/ViewportCanvas.tsx`

```typescript
const getEnvironmentPreset = () => {
  switch (scenePreset) {
    // Add new case
    case 'my-preset':
      return 'sunset';
  }
};
```

Update editorStore type:

```typescript
scenePreset: 'factory' | 'studio' | 'dark' | 'transparent' | 'my-preset';
```

### Modify KPI Calculations

**File:** `frontend/src/components/editor/KPIPanel.tsx`

```typescript
const calculateKPIs = () => {
  // Add new KPI calculation
  const myNewKPI = calculateMyKPI(processNodes);
  
  setKpiData({
    ...existing,
    myNewKPI
  });
};
```

### Add Custom Tailwind Colors

**File:** `frontend/tailwind.config.js`

```javascript
theme: {
  extend: {
    colors: {
      metamech: {
        // Add new color
        'new-color': '#hexcode'
      }
    }
  }
}
```

---

## Debugging

### Backend Debugging

```bash
# View logs
cd backend
npm run dev
# Logs appear in terminal

# Debug with Chrome DevTools
node --inspect dist/server.js
# Open chrome://inspect
```

### Frontend Debugging

```bash
# React DevTools
# Install browser extension

# Redux DevTools for Zustand
# Already configured in stores
```

### Database Debugging

```bash
# Connect to database
psql -d metamech_simulation

# View all tables
\dt

# View table structure
\d projects

# View data
SELECT * FROM projects LIMIT 10;

# View active connections
SELECT * FROM pg_stat_activity;
```

---

## Performance Profiling

### Frontend Performance

```javascript
// React DevTools Profiler
// 1. Open React DevTools
// 2. Go to Profiler tab
// 3. Click record
// 4. Perform actions
// 5. Stop recording

// Three.js Stats
// Add to viewport:
import { Stats } from '@react-three/drei';
<Stats />
```

### Backend Performance

```typescript
// Add timing middleware
app.use((req, res, next) => {
  const start = Date.now();
  res.on('finish', () => {
    const duration = Date.now() - start;
    console.log(`${req.method} ${req.path}: ${duration}ms`);
  });
  next();
});
```

---

## Code Style Guide

### TypeScript

```typescript
// Use interfaces for objects
interface User {
  id: string;
  email: string;
}

// Use type for unions
type Status = 'idle' | 'loading' | 'error';

// Prefer const over let
const value = 10;

// Use arrow functions
const myFunction = (arg: string): void => {
  console.log(arg);
};
```

### React Components

```typescript
// Functional components with TypeScript
interface Props {
  title: string;
  onClose: () => void;
}

export default function MyComponent({ title, onClose }: Props) {
  return <div>{title}</div>;
}
```

### File Naming

- Components: `PascalCase.tsx`
- Utilities: `camelCase.ts`
- Constants: `UPPER_SNAKE_CASE.ts`
- Styles: `camelCase.css`

---

## Git Workflow

```bash
# Create feature branch
git checkout -b feature/my-feature

# Make changes and commit
git add .
git commit -m "feat: add my feature"

# Push to remote
git push origin feature/my-feature

# Create pull request on GitHub/GitLab
```

### Commit Message Convention

```
feat: add new feature
fix: fix bug in component
docs: update documentation
style: format code
refactor: refactor function
perf: improve performance
test: add tests
chore: update dependencies
```

---

## Troubleshooting Development Issues

### Port Already in Use

```bash
# Find process on port
lsof -i :3001

# Kill process
kill -9 <PID>
```

### Database Connection Failed

```bash
# Check if PostgreSQL is running
sudo systemctl status postgresql

# Restart PostgreSQL
sudo systemctl restart postgresql

# Check .env file has correct credentials
```

### Frontend Build Fails

```bash
# Clear cache
rm -rf node_modules
npm install

# Clear Vite cache
rm -rf frontend/.vite
```

### TypeScript Errors

```bash
# Regenerate types
npm run build

# Check tsconfig.json is correct
```

---

## Useful Commands

```bash
# Frontend
npm run dev              # Start dev server
npm run build           # Build for production
npm run preview         # Preview production build
npm run lint           # Run ESLint

# Backend
npm run dev            # Start dev server
npm run build         # Build TypeScript
npm start            # Run production build

# Database
npm run migrate      # Run migrations (if configured)
```

---

## Resources

### Documentation
- [Three.js Docs](https://threejs.org/docs/)
- [React Three Fiber](https://docs.pmnd.rs/react-three-fiber/)
- [Zustand](https://docs.pmnd.rs/zustand/)
- [PostgreSQL](https://www.postgresql.org/docs/)

### Internal Resources
- [API Documentation](./API.md)
- [Database Schema](./backend/schema.sql)
- [Deployment Guide](./DEPLOYMENT.md)

---

## Getting Help

- **Slack:** #metamech-dev
- **Email:** dev@metamechsolutions.com
- **Wiki:** [Internal Dev Wiki]

---

Happy Coding! 🚀

**MetaMech Solutions Engineering Team**
