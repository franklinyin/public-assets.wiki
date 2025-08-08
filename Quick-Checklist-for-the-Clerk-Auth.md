

## **Copying work at first**

#### 1. Copy the wrapper file.

#### 2. Copy the `lib/` and `type/` paths.

#### 3. Copy the .env file with clerk key as `VITE_CLERK_PUBLISHABLE_KEY`.




## **Instructions**

#### 1. Make sure to have in `main.tsx`:

```
createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <ClerkProvider 
      publishableKey={CLERK_CONFIG.publishableKey}
      appearance={CLERK_CONFIG.appearance}
    >
      <AuthWrapper>
        {(user: User) => <App user={user} />}
      </AuthWrapper>
    </ClerkProvider>
  </StrictMode>
); 
```




