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

### 3a. Create a database

#### 1. Go the Instances and Select the one.

#### 2. Go to Database and Create a new one.


### 3b. Using existing ones

---

### **4. Have Clerk linked to the database.**



#### 1. Clerk Setup & Configuration

Installation needed:

```bash
npm install @clerk/clerk-react
```

Clerk Provider Setup (`src/main.tsx`):
```
import { ClerkProvider } from '@clerk/clerk-react';

const clerkPubKey = import.meta.env.VITE_CLERK_PUBLISHABLE_KEY;

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <ClerkProvider publishableKey={clerkPubKey}>
      <App />
    </ClerkProvider>
  </StrictMode>
);
```

Configuration (`src/lib/clerk.ts`):
- Defines the Clerk publishable key from environment variables
- Sets up predefined system users with their roles
- Configures UI appearance (blue theme, etc.)



#### 2. Top Right Icon (UserButton)

The top right icon is the **Clerk UserButton** component, which appears in the header:

```150:160:src/components/AuthWrapper.tsx
<div className="flex items-center space-x-4">
  <div className="text-sm text-gray-600">
    Welcome, <span className="font-medium">{systemUser.name}</span>
    <span className="ml-2 px-2 py-1 bg-blue-100 text-blue-800 rounded-full text-xs">
      {systemUser.role}
    </span>
  </div>
  <UserButton afterSignOutUrl="/" />
</div>
```

The `UserButton` component:
- Shows user avatar/name
- Provides dropdown menu for profile management
- Handles sign-out functionality
- Redirects to home page after sign-out

---


#### 🔍 **Authentication Flow (Database-First)**

#### Step 1: Check Database First
```37:45:src/components/AuthWrapper.tsx
// First, check if this user exists in our system
const { data: existingUser, error: fetchError } = await findUserByEmail(email);

if (fetchError) throw fetchError;

let user: User;

if (existingUser) {
  // User exists, use it
  user = existingUser;
```

#### Step 2: If User Exists in Database
- The system uses the existing user from your Google Cloud database
- It links the Clerk user ID to the database user
- The user gets their role from the database, not the predefined list

#### Step 3: Only if User NOT in Database
```50:65:src/components/AuthWrapper.tsx
} else {
  // Check if this is a predefined system user
  const systemUserConfig = SYSTEM_USERS.find(u => u.email === email);
  
  if (!systemUserConfig) {
    setError(`Access denied. Email ${email} is not authorized for this system.`);
    setLoading(false);
    return;
  }

  // Create new user in the system
  const newUserData = {
    email: email,
    name: systemUserConfig.name,
    role: systemUserConfig.role,
    clerk_user_id: clerkUser.id,
    is_active: true,
  };
```

## **So the Real Flow Is:**

1. **User signs in with Clerk** → Gets authenticated
2. **System checks Google Cloud database** → Looks for user by email
3. **If user exists in database** → Uses that user (with their role from database)
4. **If user doesn't exist in database** → Only then checks the predefined `SYSTEM_USERS` list
5. **If in predefined list** → Creates new user in database
6. **If not in predefined list** → Access denied

## **Database Integration**

The `findUserByEmail` function calls your API server:

```30:45:api_server.js
app.get('/api/users/by-email/:email', async (req, res) => {
  try {
    const { email } = req.params;
    const result = await pool.query(
      'SELECT id, name, role, email, clerk_user_id, is_active, created_at, updated_at FROM users WHERE email = $1',
      [email]
    );
    
    if (result.rows.length === 0) {
      return res.status(404).json({ error: 'User not found' });
    }
    
    res.json(result.rows[0]);
  } catch (error) {
    console.error('Error fetching user by email:', error);
    res.status(500).json({ error: 'Failed to fetch user' });
  }
});
```


#### **Summary**

The system:
1. **Primarily checks your Google Cloud database** for existing users
2. **Uses roles from the database**, not the predefined list
3. **Only falls back to predefined list** if user doesn't exist in database


