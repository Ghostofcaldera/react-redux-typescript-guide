# Scalable Application Structure

Creating a scalable structure for a React-Redux application is crucial for long-term maintainability, team collaboration, and code reusability. This section outlines a feature-based architecture that allows you to easily add, remove, enable, or disable features on demand while ensuring they remain pluggable across different Redux applications.

## Core Goals

1.  **Feature-Based Grouping**: All files related to a specific feature (components, actions, reducers, selectors, types, tests) are co-located.
2.  **Modularity**: Features are self-contained units that can be added or removed without affecting the core application logic.
3.  **Dynamic Feature Toggling**: Features can be enabled or disabled at runtime or build time.
4.  **Reusability & Pluggability**: Features are designed to be reusable across different projects with minimal configuration.

## Recommended Directory Structure

Instead of grouping files by type (e.g., all `actions/`, all `reducers/`), group them by **feature**.

```text
src/
├── app/                  # Core app setup, providers, global styles
│   ├── index.tsx
│   ├── store.ts          # Root store configuration
│   └── App.tsx
├── features/             # Feature modules
│   ├── auth/             # Authentication feature
│   │   ├── components/
│   │   │   ├── LoginForm.tsx
│   │   │   └── AuthGuard.tsx
│   │   ├── slices/
│   │   │   └── authSlice.ts
│   │   ├── hooks/
│   │   │   └── useAuth.ts
│   │   ├── types.ts
│   │   └── index.ts      # Public API for this feature
│   ├── dashboard/        # Dashboard feature
│   │   ├── components/
│   │   ├── slices/
│   │   ├── hooks/
│   │   └── index.ts
│   └── settings/         # Settings feature
│       └── ...
├── shared/               # Shared utilities, types, and components
│   ├── components/       # Generic UI components (Button, Input)
│   ├── hooks/            # Generic hooks
│   ├── types/            # Shared TypeScript types
│   └── utils/            # Helper functions
└── config/               # Environment configs, feature flags
    └── featureFlags.ts
```

## Implementing Feature Modules

Each feature should expose a clean public API via its `index.ts` file. This encapsulates internal implementation details and simplifies integration.

### Example: `features/auth/index.ts`

```typescript
// features/auth/index.ts
export { authSlice, authReducer, setCredentials, logout } from './slices/authSlice';
export type { AuthState, AuthAction } from './types';
export { useAuth } from './hooks/useAuth';
export { LoginForm, AuthGuard } from './components';
```

### Example: `features/auth/slices/authSlice.ts`

```typescript
// features/auth/slices/authSlice.ts
import { createSlice, PayloadAction } from '@reduxjs/toolkit';

export interface AuthState {
  user: { id: string; name: string } | null;
  isAuthenticated: boolean;
}

const initialState: AuthState = {
  user: null,
  isAuthenticated: false,
};

export const authSlice = createSlice({
  name: 'auth',
  initialState,
  reducers: {
    setCredentials: (state, action: PayloadAction<{ id: string; name: string }>) => {
      state.user = action.payload;
      state.isAuthenticated = true;
    },
    logout: (state) => {
      state.user = null;
      state.isAuthenticated = false;
    },
  },
});

export const { setCredentials, logout } = authSlice.actions;
export const authReducer = authSlice.reducer;
```

## Configuring the Root Store

The root store should dynamically include feature reducers. This allows you to easily add or remove features by modifying the store configuration.

### Example: `app/store.ts`

```typescript
// app/store.ts
import { configureStore } from '@reduxjs/toolkit';
import { authReducer } from '../features/auth';
import { dashboardReducer } from '../features/dashboard';
import { settingsReducer } from '../features/settings';

// Feature flags can be used to conditionally include reducers
const featureFlags = {
  enableAuth: true,
  enableDashboard: true,
  enableSettings: false,
};

const reducerMap: Record<string, any> = {};

if (featureFlags.enableAuth) {
  reducerMap.auth = authReducer;
}

if (featureFlags.enableDashboard) {
  reducerMap.dashboard = dashboardReducer;
}

if (featureFlags.enableSettings) {
  reducerMap.settings = settingsReducer;
}

export const store = configureStore({
  reducer: reducerMap,
});

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

## Enabling/Disabling Features

Features can be toggled in multiple ways:

1.  **Build-Time**: Use environment variables (e.g., `REACT_APP_ENABLE_DASHBOARD=true`) to conditionally include reducers.
2.  **Runtime**: Use a configuration object (as shown above) to dynamically load reducers.
3.  **Code Splitting**: Load feature reducers and components only when needed using dynamic imports.

### Example: Build-Time Toggling

```typescript
// app/store.ts
const enableDashboard = process.env.REACT_APP_ENABLE_DASHBOARD === 'true';

const reducerMap: Record<string, any> = {};

if (process.env.REACT_APP_ENABLE_AUTH === 'true') {
  reducerMap.auth = authReducer;
}

if (enableDashboard) {
  reducerMap.dashboard = dashboardReducer;
}
```

## Reusability and Pluggability

To make features reusable across different applications:

1.  **Encapsulate Logic**: Keep feature logic self-contained within the feature folder.
2.  **Avoid Global State Dependencies**: Features should not depend on other features' state directly. Use selectors or context if necessary.
3.  **Provide Configuration Options**: Allow features to accept configuration props or options during initialization.
4.  **Export Clean APIs**: Ensure `index.ts` exports only what is necessary for integration.

### Example: Pluggable Feature with Configuration

```typescript
// features/settings/slices/settingsSlice.ts
import { createSlice, PayloadAction } from '@reduxjs/toolkit';

interface SettingsState {
  theme: 'light' | 'dark';
  notifications: boolean;
}

interface SettingsConfig {
  defaultTheme?: 'light' | 'dark';
  defaultNotifications?: boolean;
}

const initialState = (config: SettingsConfig): SettingsState => ({
  theme: config.defaultTheme || 'light',
  notifications: config.defaultNotifications ?? true,
});

export const createSettingsSlice = (config: SettingsConfig) => {
  return createSlice({
    name: 'settings',
    initialState: initialState(config),
    reducers: {
      setTheme: (state, action: PayloadAction<'light' | 'dark'>) => {
        state.theme = action.payload;
      },
      toggleNotifications: (state) => {
        state.notifications = !state.notifications;
      },
    },
  });
};
```

## Benefits of This Structure

- **Scalability**: Adding new features doesn't require restructuring existing code.
- **Maintainability**: Related code is co-located, making it easier to understand and modify.
- **Testability**: Features can be tested in isolation.
- **Flexibility**: Features can be enabled, disabled, or replaced without affecting the rest of the application.
- **Reusability**: Well-defined feature modules can be shared across projects.

By adopting this feature-based architecture, you ensure that your React-Redux application remains scalable, maintainable, and adaptable to changing requirements.