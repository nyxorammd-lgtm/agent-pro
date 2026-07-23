# Migration Guides

## Express to Fastify

### Step 1: Install Dependencies
```bash
npm install fastify @fastify/cors @fastify/helmet
npm uninstall express
```

### Step 2: Update Entry Point
```typescript
// Before (Express)
import express from 'express';
const app = express();
app.use(express.json());
app.listen(3000);

// After (Fastify)
import Fastify from 'fastify';
const app = Fastify({ logger: true });
await app.listen({ port: 3000, host: '0.0.0.0' });
```

### Step 3: Update Routes
```typescript
// Before (Express)
app.get('/users', (req, res) => {
  res.json(users);
});

// After (Fastify)
app.get('/users', async (request, reply) => {
  return users;
});
```

### Step 4: Update Middleware
```typescript
// Before (Express)
app.use(cors());

// After (Fastify)
await app.register(cors);
```

---

## JavaScript to TypeScript

### Step 1: Install TypeScript
```bash
npm install -D typescript @types/node @types/express
npx tsc --init
```

### Step 2: Update Configuration
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "outDir": "./dist"
  }
}
```

### Step 3: Rename Files
```bash
# Rename .js to .ts
mv app.js app.ts
mv routes.js routes.ts
mv models.js models.ts
```

### Step 4: Add Types
```typescript
// Before (JavaScript)
function createUser(data) {
  return db.user.create(data);
}

// After (TypeScript)
interface CreateUserInput {
  email: string;
  name: string;
}

function createUser(data: CreateUserInput) {
  return db.user.create(data);
}
```

---

## REST to GraphQL

### Step 1: Install Dependencies
```bash
npm install @apollo/server graphql
```

### Step 2: Define Schema
```graphql
type User {
  id: ID!
  name: String!
  email: String!
  posts: [Post!]!
}

type Post {
  id: ID!
  title: String!
  content: String!
  author: User!
}

type Query {
  users: [User!]!
  user(id: ID!): User
  posts: [Post!]!
}

type Mutation {
  createUser(name: String!, email: String!): User!
  createPost(title: String!, content: String!, authorId: ID!): Post!
}
```

### Step 3: Implement Resolvers
```typescript
const resolvers = {
  Query: {
    users: () => db.user.findMany(),
    user: (_, { id }) => db.user.findUnique({ where: { id } }),
    posts: () => db.post.findMany(),
  },
  Mutation: {
    createUser: (_, { name, email }) => db.user.create({ data: { name, email } }),
    createPost: (_, { title, content, authorId }) =>
      db.post.create({ data: { title, content, authorId } }),
  },
  User: {
    posts: (user) => db.post.findMany({ where: { authorId: user.id } }),
  },
  Post: {
    author: (post) => db.user.findUnique({ where: { id: post.authorId } }),
  },
};
```

---

## MongoDB to PostgreSQL

### Step 1: Install Prisma
```bash
npm install prisma @prisma/client
npx prisma init
```

### Step 2: Define Schema
```prisma
// Before (MongoDB - Mongoose)
// userSchema = new Schema({ name: String, email: String })

// After (PostgreSQL - Prisma)
model User {
  id        String   @id @default(uuid())
  name      String
  email     String   @unique
  posts     Post[]
  createdAt DateTime @default(now())
}

model Post {
  id        String   @id @default(uuid())
  title     String
  content   String
  author    User     @relation(fields: [authorId], references: [id])
  authorId  String
  createdAt DateTime @default(now())
}
```

### Step 3: Update Queries
```typescript
// Before (MongoDB)
const users = await User.find({});
const user = await User.findById(id);
const user = await User.findOne({ email });

// After (PostgreSQL)
const users = await prisma.user.findMany();
const user = await prisma.user.findUnique({ where: { id } });
const user = await prisma.user.findUnique({ where: { email } });
```

---

## Webpack to Vite

### Step 1: Install Vite
```bash
npm install -D vite @vitejs/plugin-react
npm uninstall webpack webpack-cli webpack-dev-server
```

### Step 2: Create Vite Config
```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  server: {
    port: 3000,
    open: true,
  },
  build: {
    outDir: 'dist',
  },
});
```

### Step 3: Update Package.json
```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

### Step 4: Update Index.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>App</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.tsx"></script>
</body>
</html>
```

---

## Redux to Zustand

### Step 1: Install Zustand
```bash
npm install zustand
npm uninstall @reduxjs/toolkit react-redux
```

### Step 2: Create Store
```typescript
// Before (Redux Toolkit)
import { configureStore, createSlice } from '@reduxjs/toolkit';

const userSlice = createSlice({
  name: 'user',
  initialState: { user: null },
  reducers: {
    setUser: (state, action) => { state.user = action.payload; },
  },
});

export const store = configureStore({ reducer: { user: userSlice.reducer } });

// After (Zustand)
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

interface UserStore {
  user: User | null;
  setUser: (user: User | null) => void;
}

export const useUserStore = create<UserStore>()(
  persist(
    (set) => ({
      user: null,
      setUser: (user) => set({ user }),
    }),
    { name: 'user-storage' }
  )
);
```

### Step 3: Update Components
```typescript
// Before (Redux)
import { useSelector, useDispatch } from 'react-redux';
import { setUser } from './store';

function Component() {
  const user = useSelector(state => state.user);
  const dispatch = useDispatch();
  
  return <button onClick={() => dispatch(setUser(newUser))}>Set User</button>;
}

// After (Zustand)
import { useUserStore } from './store';

function Component() {
  const user = useUserStore(state => state.user);
  const setUser = useUserStore(state => state.setUser);
  
  return <button onClick={() => setUser(newUser)}>Set User</button>;
}
```

---

## Class Components to Hooks

### Step 1: Convert Class to Function
```typescript
// Before (Class Component)
class UserCard extends React.Component {
  state = { loading: true, user: null };
  
  componentDidMount() {
    fetchUser(this.props.id).then(user => this.setState({ user, loading: false }));
  }
  
  render() {
    if (this.state.loading) return <Spinner />;
    return <div>{this.state.user.name}</div>;
  }
}

// After (Function Component with Hooks)
function UserCard({ id }: { id: string }) {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    fetchUser(id).then(user => {
      setUser(user);
      setLoading(false);
    });
  }, [id]);
  
  if (loading) return <Spinner />;
  return <div>{user?.name}</div>;
}
```

---

## Common Patterns

### Before/After Comparison

| Before | After | Benefit |
|--------|-------|---------|
| Express | Fastify | 2-3x faster |
| JavaScript | TypeScript | Type safety |
| REST | GraphQL | Flexible queries |
| MongoDB | PostgreSQL | ACID compliance |
| Webpack | Vite | Faster dev server |
| Redux | Zustand | Less boilerplate |
| Class Components | Hooks | Cleaner code |

## References

- Fastify Migration Guide
- TypeScript Handbook
- GraphQL Documentation
- Prisma Documentation
- Vite Documentation
- Zustand Documentation
