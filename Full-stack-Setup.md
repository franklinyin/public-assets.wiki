## Full stack Setup Flowchart

### 1. Bolt.new to generate sth significant

### 2. Having a (`src/services/api.ts`):

#### 1. Config and env setup:

```src/services/api.ts
const getApiBaseUrl = () => {
  if (import.meta.env.PROD) {
    // Vite automatically made this true during build
    return import.meta.env.VITE_API_BASE_URL || '<your-service.run.app>';
  }
  // Vite automatically made this false during development
  return import.meta.env.VITE_API_BASE_URL || 'http://localhost:<your-back-end-port>';
};
```
#### 2. TypeScript Interface
#### 3. API Service Methods

---

### 3. Create a database

---

### 4. Have Clerk linked to the database.

