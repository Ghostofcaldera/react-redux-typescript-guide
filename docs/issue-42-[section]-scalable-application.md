# Scalable Application Structure

Creating a scalable structure for a React-Redux application is crucial for long-term maintainability, team collaboration, and feature evolution. This section outlines a strategy focused on **Feature-Based Architecture**, which prioritizes grouping files by domain rather than by type.

## Core Goals

A scalable architecture should achieve the following:

1.  **Feature-First Grouping**: All files related to a specific business capability (feature) live together.
2.  **Modularity**: Features can be added or removed with minimal impact on the rest of the codebase.
3.  **Dynamic Enable/Disable**: Features can be toggled on or off at runtime or build time without refactoring core logic.
4.  **Reusability & Pluggability**: Features are self-contained units that can be reused across different Redux applications.

---

## The Feature-Based Directory Structure

Instead of the traditional "type-based" structure (e.g., `/actions`, `/reducers`, `/components`), we organize by **feature**.

### Recommended Layout

```text
src/
├── app/                  # App-level configuration, global styles, root reducer
│   ├── store.ts
│   ├── App.tsx
│   └── index.tsx
├── features/             # The core of the scalable structure
│   ├── auth/             # Feature: Authentication
│   │   ├── components/   # Components specific to Auth
│   │   ├── hooks/        # Custom hooks for Auth logic
│   │   ├── slices/       # Redux Toolkit slices (state, actions, reducers)
│   │   ├── services/     # API calls specific to Auth
│   │   ├── types.ts      # TypeScript interfaces for Auth
│   │   └── index.ts      # Public API for this feature
│   ├── dashboard/        # Feature: Dashboard
│   │   ├── components/
│   │   ├── slices/
│   │   └── index.ts
│   └── user-profile/     # Feature: User Profile
│       ├── components/
│       ├── slices/
│       └── index.ts
├── shared/               # Shared utilities, UI components, and types
│   ├── components/       # Generic UI components (Button, Modal)
│   ├── hooks/            # Generic hooks (useDebounce, useLocalStorage)
│   ├── utils/            # Helper functions
│   └── types.ts          # Global types
└── config/               # Environment variables, constants
```

### Why this structure?

-   **Cohesion**: When you need to change the "Auth" flow, you only look inside `features/auth`. You don't need to search through global `/actions` or `/reducers` folders.
-   **Encapsulation**: The internal implementation details of a feature are hidden. Other parts of the app interact with the feature only through its public `index.ts` exports.
-   **Scalability**: Adding a new feature is as simple as creating a new folder in `features/`.

---

## Implementing the Public API Pattern

To ensure features are **pluggable** and **reusable**, every feature folder must export a clean public API via its `index.ts` file. This prevents other parts of the application from importing internal implementation details.

### Example: `features/auth/index.ts`

```typescript
// features/auth/index.ts

// 1. Export the Slice (for reducer and actions)
export { authSlice, login, logout, fetchUser } from './slices/authSlice';

// 2. Export the Reducer (for root reducer composition)
export { authReducer } from './slices/authSlice';

// 3. Export Components (only what should be used externally)
export { LoginForm, UserProfile } from './components';

// 4. Export Hooks (for easy access to state and actions)
export { useAuth, useLoginMutation } from './hooks/useAuth';

// 5. Export Types
export type { AuthState, User } from './types';
```

**Usage in other parts of the app:**

```typescript
// ❌ BAD: Importing internal details
import { login } from './features/auth/slices/authSlice'; 

// ✅ GOOD: Importing via public API
import { login, useAuth } from './features/auth';
```

---

## Enabling/Disabling Features on Demand

To support dynamic feature toggling, we leverage the modular nature of the feature slices.

### 1. Build-Time Toggling (Environment Variables)

You can conditionally include features in the build process using environment variables.

```typescript
// src/app/store.ts
import { configureStore } from '@reduxjs/toolkit';
import { authReducer } from '../features/auth';
import { dashboardReducer } from '../features/dashboard';

const isDashboardEnabled = process.env.REACT_APP_ENABLE_DASHBOARD === 'true';

const rootReducer = {
  auth: authReducer,
  ...(isDashboardEnabled && { dashboard: dashboardReducer }),
};

export const store = configureStore({
  reducer: rootReducer,
});
```

### 2. Runtime Toggling (Dynamic Reducer Injection)

For features that need to be enabled/disabled while the app is running (e.g., based on user roles or feature flags), use Redux Toolkit's `store.injectReducer` (available in RTK 1.9+).

```typescript
// src/features/user-profile/slices/userProfileSlice.ts
import { createSlice, PayloadAction } from '@reduxjs/toolkit';

const userProfileSlice = createSlice({
  name: 'userProfile',
  initialState: { data: null, loading: false },
  reducers: {
    // ...
  },
});

export const { fetchProfile } = userProfileSlice.actions;
export const userProfileReducer = userProfileSlice.reducer;

// Export a function to inject the reducer dynamically
export const injectUserProfileReducer = (store: any) => {
  if (!store.hasReducer('userProfile')) {
    store.injectReducer('userProfile', userProfileReducer);
  }
};

export default userProfileSlice;
```

**Usage in a Feature Flag Component:**

```typescript
// src/components/FeatureToggle.tsx
import { useEffect } from 'react';
import { useAppDispatch, useAppSelector } from '../app/hooks';
import { injectUserProfileReducer } from '../features/user-profile';

const FeatureToggle = () => {
  const dispatch = useAppDispatch();
  const isProfileEnabled = useAppSelector((state: any) => state.featureFlags?.userProfile);

  useEffect(() => {
    if (isProfileEnabled) {
      // Inject the reducer only when the feature is enabled
      injectUserProfileReducer(dispatch);
    }
  }, [isProfileEnabled, dispatch]);

  if (!isProfileEnabled) return null;

  return <UserProfile />;
};
```

---

## Making Features Reusable and Pluggable

To make a feature truly pluggable across different applications:

1.  **Avoid Global State Dependencies**: A feature should not assume the existence of other specific features. It should only depend on the global store structure it defines.
2.  **Use Dependency Injection for Services**: If a feature needs to call an API, pass the API client or service function as a dependency or use a context, rather than hardcoding imports.
3.  **Strict TypeScript Interfaces**: Define clear input/output types in `types.ts`. This ensures that when you plug the feature into a new app, the compiler will catch mismatches immediately.
4.  **Self-Contained Routing**: If a feature has its own routes, define them in a way that they can be easily merged into the main router (e.g., returning an array of route objects).

### Example: Pluggable Route Configuration

```typescript
// features/dashboard/routes.tsx
import { RouteObject } from 'react-router-dom';
import { DashboardLayout } from './components';
import { Analytics } from './components/Analytics';

export const dashboardRoutes: RouteObject[] = [
  {
    path: 'dashboard',
    element: <DashboardLayout />,
    children: [
      { index: true, element: <Analytics /> },
      // ...
    ],
  },
];
```

**Merging in the main App:**

```typescript
// src/app/App.tsx
import { dashboardRoutes } from '../features/dashboard';
import { authRoutes } from '../features/auth';

const routes = [
  ...authRoutes,
  ...(process.env.ENABLE_DASHBOARD ? dashboardRoutes : []),
];
```

## Summary

By adopting a **Feature-Based Structure**:
-   **Grouping**: Files are organized by business capability, not file type.
-   **Modularity**: Adding/removing features is a matter of adding/removing a folder.
-   **Dynamic Control**: Features can be toggled via environment variables or runtime injection.
-   **Reusability**: Strict public APIs and dependency isolation make features portable across projects.

This approach transforms your Redux application from a monolithic codebase into a collection of independent, composable, and scalable building blocks.