# State Management: Hooks & Context

**Navigation:** [← Previous: State Management Overview](state-management-overview.md) | [Next: Redux Toolkit →](state-management-redux.md)

---

## Table of Contents

1. [Introduction](#introduction)
2. [useState Deep Dive](#usestate-deep-dive)
3. [useReducer Deep Dive](#usereducer-deep-dive)
4. [Context API Fundamentals](#context-api-fundamentals)
5. [When Context Is Enough](#when-context-is-enough)
6. [Performance Pitfalls & Re-renders](#performance-pitfalls--re-renders)
7. [Splitting Contexts](#splitting-contexts)
8. [Building a Production Auth Context](#building-a-production-auth-context)
9. [Interview Questions & Answers](#interview-questions--answers)
10. [Key Takeaways](#key-takeaways)

---

## Introduction

React ships with powerful built-in tools for state management: **`useState`**, **`useReducer`**, and the **Context API**. For many React Native apps — especially small to medium ones — these primitives are sufficient without Redux or Zustand.

This guide covers how each hook works, when to combine them, and how to avoid the performance traps that cause unnecessary re-renders in production apps.

---

## useState Deep Dive

`useState` returns a state value and a setter function. Updates trigger re-renders of the component and its children (unless memoized).

### Basic Usage

```typescript
import React, { useState } from 'react';
import { View, Text, Pressable, StyleSheet } from 'react-native';

export function CounterScreen() {
  const [count, setCount] = useState(0);

  return (
    <View style={styles.container}>
      <Text style={styles.count}>{count}</Text>
      <Pressable
        style={styles.button}
        onPress={() => setCount((prev) => prev + 1)}
      >
        <Text style={styles.buttonText}>Increment</Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', alignItems: 'center' },
  count: { fontSize: 48, fontWeight: '700' },
  button: { marginTop: 16, backgroundColor: '#007AFF', padding: 12, borderRadius: 8 },
  buttonText: { color: '#fff', fontWeight: '600' },
});
```

### Functional Updates

Always use the functional form when the new state depends on the previous state — especially in rapid event handlers or closures.

```typescript
// ✅ Correct — uses latest state
setCount((prev) => prev + 1);

// ❌ Risky in async/batched scenarios
setCount(count + 1);
```

### Lazy Initialization

Pass a function to `useState` when initial state is expensive to compute.

```typescript
function loadInitialFilters(): FilterState {
  // Expensive read from MMKV or computation
  return { category: 'all', sort: 'newest', page: 1 };
}

function ProductListScreen() {
  const [filters, setFilters] = useState(loadInitialFilters);
  // loadInitialFilters runs only on first mount
}
```

### Multiple State Variables vs Single Object

```typescript
// ✅ Separate concerns — updating email won't re-render logic tied only to password
const [email, setEmail] = useState('');
const [password, setPassword] = useState('');

// ⚠️ Object state — must spread to avoid mutation
const [form, setForm] = useState({ email: '', password: '' });
setForm((prev) => ({ ...prev, email: 'user@example.com' }));
```

### useState with TypeScript

```typescript
type LoadingState = 'idle' | 'loading' | 'success' | 'error';

interface User {
  id: string;
  name: string;
}

function ProfileHeader() {
  const [status, setStatus] = useState<LoadingState>('idle');
  const [user, setUser] = useState<User | null>(null);
  const [error, setError] = useState<string | null>(null);
}
```

---

## useReducer Deep Dive

`useReducer` manages complex state transitions with a predictable `(state, action) => newState` pattern. Ideal for forms, wizards, and state machines.

### Basic Pattern

```typescript
import React, { useReducer } from 'react';
import { View, TextInput, Text, StyleSheet } from 'react-native';

interface FormState {
  email: string;
  password: string;
  errors: Record<string, string>;
  isSubmitting: boolean;
}

type FormAction =
  | { type: 'SET_FIELD'; field: 'email' | 'password'; value: string }
  | { type: 'SET_ERRORS'; errors: Record<string, string> }
  | { type: 'SUBMIT_START' }
  | { type: 'SUBMIT_SUCCESS' }
  | { type: 'RESET' };

const initialState: FormState = {
  email: '',
  password: '',
  errors: {},
  isSubmitting: false,
};

function formReducer(state: FormState, action: FormAction): FormState {
  switch (action.type) {
    case 'SET_FIELD':
      return {
        ...state,
        [action.field]: action.value,
        errors: { ...state.errors, [action.field]: '' },
      };
    case 'SET_ERRORS':
      return { ...state, errors: action.errors, isSubmitting: false };
    case 'SUBMIT_START':
      return { ...state, isSubmitting: true };
    case 'SUBMIT_SUCCESS':
      return { ...initialState };
    case 'RESET':
      return initialState;
    default:
      return state;
  }
}

export function LoginForm() {
  const [state, dispatch] = useReducer(formReducer, initialState);

  const handleSubmit = async () => {
    dispatch({ type: 'SUBMIT_START' });
    // validation and API call...
  };

  return (
    <View style={styles.container}>
      <TextInput
        value={state.email}
        onChangeText={(value) =>
          dispatch({ type: 'SET_FIELD', field: 'email', value })
        }
        placeholder="Email"
        style={styles.input}
        keyboardType="email-address"
        autoCapitalize="none"
      />
      {state.errors.email ? (
        <Text style={styles.error}>{state.errors.email}</Text>
      ) : null}
      <TextInput
        value={state.password}
        onChangeText={(value) =>
          dispatch({ type: 'SET_FIELD', field: 'password', value })
        }
        placeholder="Password"
        style={styles.input}
        secureTextEntry
      />
    </View>
  );
}

const styles = StyleSheet.create({
  container: { padding: 16 },
  input: { borderWidth: 1, borderColor: '#ddd', borderRadius: 8, padding: 12, marginBottom: 8 },
  error: { color: 'red', fontSize: 12 },
});
```

### useReducer with Context

Combine reducer + context to share complex state without prop drilling.

```typescript
const CartStateContext = React.createContext<FormState | null>(null);
const CartDispatchContext = React.createContext<React.Dispatch<FormAction> | null>(null);

export function CartProvider({ children }: { children: React.ReactNode }) {
  const [state, dispatch] = useReducer(formReducer, initialState);

  return (
    <CartDispatchContext.Provider value={dispatch}>
      <CartStateContext.Provider value={state}>{children}</CartStateContext.Provider>
    </CartDispatchContext.Provider>
  );
}
```

### When to Prefer useReducer Over useState

| useState | useReducer |
|----------|------------|
| 1–3 independent values | Many interdependent fields |
| Simple toggles | State machines / workflows |
| No complex transitions | Next state depends on action type |
| Local component only | Shared via context |

---

## Context API Fundamentals

Context provides a way to pass data through the component tree without manually threading props.

### Creating Context

```typescript
import React, { createContext, useContext, useMemo, useState, useCallback } from 'react';

interface Theme {
  mode: 'light' | 'dark';
  colors: {
    background: string;
    text: string;
    primary: string;
  };
}

interface ThemeContextValue {
  theme: Theme;
  toggleMode: () => void;
}

const lightTheme: Theme = {
  mode: 'light',
  colors: { background: '#FFFFFF', text: '#000000', primary: '#007AFF' },
};

const darkTheme: Theme = {
  mode: 'dark',
  colors: { background: '#000000', text: '#FFFFFF', primary: '#0A84FF' },
};

const ThemeContext = createContext<ThemeContextValue | null>(null);

export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [mode, setMode] = useState<'light' | 'dark'>('light');

  const theme = mode === 'light' ? lightTheme : darkTheme;

  const toggleMode = useCallback(() => {
    setMode((prev) => (prev === 'light' ? 'dark' : 'light'));
  }, []);

  const value = useMemo(() => ({ theme, toggleMode }), [theme, toggleMode]);

  return (
    <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>
  );
}

export function useTheme(): ThemeContextValue {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within ThemeProvider');
  }
  return context;
}
```

### Consuming Context

```typescript
import { View, Text, Pressable, StyleSheet } from 'react-native';
import { useTheme } from './ThemeContext';

export function SettingsRow() {
  const { theme, toggleMode } = useTheme();

  return (
    <Pressable onPress={toggleMode} style={[styles.row, { backgroundColor: theme.colors.background }]}>
      <Text style={{ color: theme.colors.text }}>
        Current mode: {theme.mode}
      </Text>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  row: { padding: 16, borderBottomWidth: StyleSheet.hairlineWidth, borderBottomColor: '#ccc' },
});
```

### Default Context Values

```typescript
// Optional: provide default for testing or partial trees
const LocaleContext = createContext<string>('en');
```

---

## When Context Is Enough

Context is sufficient when:

1. **Update frequency is low** — theme, locale, auth session changes infrequently
2. **Consumer count is moderate** — not thousands of high-frequency subscribers
3. **State shape is simple** — no complex middleware or time-travel debugging needed
4. **Team prefers built-in APIs** — zero dependencies

### Good Context Use Cases

| Use Case | Why Context Works |
|----------|-------------------|
| Authentication session | Infrequent updates, many consumers |
| Theme / appearance | Low frequency, app-wide |
| Localization (i18n) | Changes rarely |
| Feature flags (dev) | Static during session |
| Navigation helpers | Stable references |

### When Context Is NOT Enough

- High-frequency updates (live counters, animations driving global state)
- Complex async orchestration with middleware
- Need for DevTools time-travel
- Very large teams requiring strict flux patterns
- Fine-grained subscriptions without manual optimization

```typescript
// Context works well for auth — login/logout happens rarely
interface AuthContextValue {
  user: User | null;
  token: string | null;
  signIn: (credentials: Credentials) => Promise<void>;
  signOut: () => Promise<void>;
  isLoading: boolean;
}
```

---

## Performance Pitfalls & Re-renders

### The Core Problem

When a Context **value** changes, **all consumers** of that context re-render — even if they only use a subset of the data.

```typescript
// ❌ BAD: new object every render causes all consumers to re-render
function AppProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState<User | null>(null);
  const [theme, setTheme] = useState('light');

  return (
    <AppContext.Provider value={{ user, setUser, theme, setTheme }}>
      {children}
    </AppContext.Provider>
  );
}
```

### Fix 1: Memoize the Context Value

```typescript
const value = useMemo(
  () => ({ user, setUser, theme, setTheme }),
  [user, theme]
);

return <AppContext.Provider value={value}>{children}</AppContext.Provider>;
```

Note: `setUser` and `setTheme` from `useState` are stable — including them in deps is optional but harmless.

### Fix 2: Stabilize Callbacks with useCallback

```typescript
const signOut = useCallback(async () => {
  await SecureStore.deleteItemAsync('token');
  setUser(null);
}, []);
```

### Fix 3: Split State and Dispatch Contexts

Consumers that only dispatch shouldn't re-render when state changes (covered in next section).

### Fix 4: React.memo on Consumer Components

```typescript
export const ExpensiveList = React.memo(function ExpensiveList({ items }: { items: Item[] }) {
  // Only re-renders when items prop changes
  return (/* ... */);
});
```

### Fix 5: Selectors via useContextSelector (Third-Party)

The `use-context-selector` library enables granular subscriptions:

```typescript
import { useContextSelector } from 'use-context-selector';

const userName = useContextSelector(AuthContext, (ctx) => ctx.user?.name);
// Re-renders only when user.name changes
```

### Measuring Re-renders

```typescript
import { useRef, useEffect } from 'react';

function useRenderCount(componentName: string) {
  const count = useRef(0);
  useEffect(() => {
    count.current += 1;
    console.log(`${componentName} rendered ${count.current} times`);
  });
}
```

---

## Splitting Contexts

Split contexts by **domain** and by **state vs dispatch** to minimize re-renders.

### Domain Splitting

```typescript
// Separate auth from theme — theme toggle won't re-render auth consumers
<AuthProvider>
  <ThemeProvider>
    <App />
  </ThemeProvider>
</AuthProvider>
```

### State vs Dispatch Splitting

```typescript
import React, { createContext, useContext, useReducer, useMemo } from 'react';

interface Todo {
  id: string;
  title: string;
  completed: boolean;
}

interface TodoState {
  todos: Todo[];
}

type TodoAction =
  | { type: 'ADD'; title: string }
  | { type: 'TOGGLE'; id: string }
  | { type: 'REMOVE'; id: string };

const TodoStateContext = createContext<TodoState | null>(null);
const TodoDispatchContext = createContext<React.Dispatch<TodoAction> | null>(null);

function todoReducer(state: TodoState, action: TodoAction): TodoState {
  switch (action.type) {
    case 'ADD':
      return {
        todos: [...state.todos, { id: Date.now().toString(), title: action.title, completed: false }],
      };
    case 'TOGGLE':
      return {
        todos: state.todos.map((t) =>
          t.id === action.id ? { ...t, completed: !t.completed } : t
        ),
      };
    case 'REMOVE':
      return { todos: state.todos.filter((t) => t.id !== action.id) };
    default:
      return state;
  }
}

export function TodoProvider({ children }: { children: React.ReactNode }) {
  const [state, dispatch] = useReducer(todoReducer, { todos: [] });

  return (
    <TodoDispatchContext.Provider value={dispatch}>
      <TodoStateContext.Provider value={state}>{children}</TodoStateContext.Provider>
    </TodoDispatchContext.Provider>
  );
}

export function useTodos() {
  const ctx = useContext(TodoStateContext);
  if (!ctx) throw new Error('useTodos requires TodoProvider');
  return ctx;
}

export function useTodoDispatch() {
  const ctx = useContext(TodoDispatchContext);
  if (!ctx) throw new Error('useTodoDispatch requires TodoProvider');
  return ctx;
}

// AddTodoButton only uses dispatch — won't re-render when todos change
export function AddTodoButton() {
  const dispatch = useTodoDispatch();

  return (
    <Pressable onPress={() => dispatch({ type: 'ADD', title: 'New Task' })}>
      <Text>Add Todo</Text>
    </Pressable>
  );
}
```

### Splitting Checklist

- [ ] Separate frequently changing state from stable config
- [ ] Split dispatch from state contexts
- [ ] Memoize provider values
- [ ] Keep provider scope as narrow as possible
- [ ] Avoid putting server cache in the same context as UI toggles

---

## Building a Production Auth Context

```typescript
import React, {
  createContext,
  useCallback,
  useContext,
  useEffect,
  useMemo,
  useState,
} from 'react';
import * as SecureStore from 'expo-secure-store';

interface User {
  id: string;
  email: string;
  displayName: string;
}

interface Credentials {
  email: string;
  password: string;
}

interface AuthContextValue {
  user: User | null;
  isAuthenticated: boolean;
  isLoading: boolean;
  signIn: (credentials: Credentials) => Promise<void>;
  signOut: () => Promise<void>;
}

const AuthContext = createContext<AuthContextValue | null>(null);
const TOKEN_KEY = 'auth_token';

async function fetchCurrentUser(token: string): Promise<User> {
  const response = await fetch('https://api.example.com/me', {
    headers: { Authorization: `Bearer ${token}` },
  });
  if (!response.ok) throw new Error('Failed to fetch user');
  return response.json();
}

export function AuthProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState<User | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    let mounted = true;

    async function restoreSession() {
      try {
        const token = await SecureStore.getItemAsync(TOKEN_KEY);
        if (token && mounted) {
          const currentUser = await fetchCurrentUser(token);
          setUser(currentUser);
        }
      } catch {
        await SecureStore.deleteItemAsync(TOKEN_KEY);
      } finally {
        if (mounted) setIsLoading(false);
      }
    }

    restoreSession();
    return () => {
      mounted = false;
    };
  }, []);

  const signIn = useCallback(async (credentials: Credentials) => {
    const response = await fetch('https://api.example.com/login', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(credentials),
    });
    if (!response.ok) throw new Error('Invalid credentials');
    const { token, user: loggedInUser } = await response.json();
    await SecureStore.setItemAsync(TOKEN_KEY, token);
    setUser(loggedInUser);
  }, []);

  const signOut = useCallback(async () => {
    await SecureStore.deleteItemAsync(TOKEN_KEY);
    setUser(null);
  }, []);

  const value = useMemo<AuthContextValue>(
    () => ({
      user,
      isAuthenticated: user !== null,
      isLoading,
      signIn,
      signOut,
    }),
    [user, isLoading, signIn, signOut]
  );

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
}

export function useAuth(): AuthContextValue {
  const ctx = useContext(AuthContext);
  if (!ctx) throw new Error('useAuth must be used within AuthProvider');
  return ctx;
}
```

---

## Interview Questions & Answers

### Q1: Explain useState and when you would use functional updates.

**Answer:**

`useState` hook returns `[state, setState]`. Calling `setState` schedules a re-render with the new value.

**Functional updates** pass a function: `setState(prev => prev + 1)`. Use them when:

1. New state depends on previous state
2. Updates happen inside closures (timeouts, event handlers fired rapidly)
3. Multiple updates may batch in the same event loop

React 18+ batches state updates automatically in event handlers, timeouts, and promises — but functional updates still guarantee you read the latest committed state.

For TypeScript, always type nullable or union states explicitly: `useState<User | null>(null)`.

---

### Q2: What is useReducer, and when should you prefer it over useState?

**Answer:**

`useReducer(reducer, initialState, init?)` returns `[state, dispatch]`. The reducer is a pure function `(state, action) => newState`.

**Prefer useReducer when:**

- State has multiple sub-values that update together
- Next state depends on action type (state machine)
- Logic is complex enough to extract and unit test separately
- You want to colocate transition logic instead of many `setX` calls

**Prefer useState when:**

- State is simple and independent
- Fewer lines of code aid readability
- No shared transition logic across actions

`useReducer` pairs naturally with Context: state in one provider, dispatch in another to optimize re-renders.

---

### Q3: How does the Context API work, and what problem does it solve?

**Answer:**

Context creates a **Provider** that holds a value and **Consumers** (via `useContext`) that read it anywhere in the subtree — bypassing intermediate components.

It solves **prop drilling**: passing props through layers that don't need them.

Flow:
1. `createContext(defaultValue)` creates the context object
2. Provider wraps subtree: `<MyContext.Provider value={...}>`
3. Any descendant calls `useContext(MyContext)` to read the value

Context does **not** prevent re-renders — it only avoids prop threading. Performance optimization (memoization, splitting) is still required.

Always create custom hooks (`useAuth`, `useTheme`) that throw if used outside Provider — improves DX and catches bugs early.

---

### Q4: When is Context alone sufficient for state management in React Native?

**Answer:**

Context is sufficient when:

- **Low update frequency** — auth, theme, locale (not live game scores)
- **Moderate consumer count** — with proper splitting/memoization
- **Simple state shape** — no need for middleware, sagas, or time-travel
- **Small/medium app** — team can maintain patterns without heavy tooling
- **Dependency minimization** — no extra library bundle size

Combine `useReducer + Context` for moderately complex shared state (shopping cart, multi-step flow status).

Escalate to Zustand/Redux when re-render optimization becomes unwieldy, DevTools are needed, or async middleware requirements grow.

---

### Q5: What performance pitfalls exist with Context, and how do you fix them?

**Answer:**

**Pitfall 1: Unstable provider value** — inline object `{}` recreated every render → all consumers re-render.

**Fix:** Wrap value in `useMemo`; stabilize callbacks with `useCallback`.

**Pitfall 2: Monolithic context** — one giant context mixing auth, theme, cart → any change re-renders everyone.

**Fix:** Split by domain (AuthProvider, ThemeProvider) and by state/dispatch.

**Pitfall 3: Putting high-frequency state in context** — scroll position, keystrokes.

**Fix:** Keep high-frequency state local or use Zustand/MobX with selectors.

**Pitfall 4: Missing React.memo** on expensive child components fed by context.

**Fix:** Memoize components; pass primitive props down rather than whole context objects.

Use React DevTools Profiler or render counters to verify fixes.

---

### Q6: What is context splitting, and why does splitting state from dispatch help?

**Answer:**

**Context splitting** divides one large context into smaller, focused contexts.

**State/Dispatch split:** Provide `StateContext` and `DispatchContext` separately.

- Components that only **read** state subscribe to StateContext
- Components that only **dispatch** actions subscribe to DispatchContext
- Dispatch function from `useReducer` is stable — dispatch-only components never re-render on state changes

Example: `AddToCartButton` uses dispatch only; `CartBadge` reads state only. Adding an item re-renders badge but not every dispatch-only button elsewhere.

Also split by **domain**: ThemeContext vs AuthContext — toggling dark mode won't re-render auth-dependent screens unnecessarily (unless they also consume theme).

---

### Q7: How do useState, useReducer, and Context compare for a shopping cart feature?

**Answer:**

| Approach | Pros | Cons |
|----------|------|------|
| **useState in parent** | Simplest | Prop drilling to product cards, tab bar badge |
| **useReducer + Context** | Centralized logic, testable reducer, no extra deps | All state consumers re-render on any cart change unless split |
| **Zustand/Redux** | Selectors, DevTools, middleware | Added dependency & learning curve |

**Recommendation for interviews:**

- **Small app:** `useReducer + split Context`
- **Production e-commerce:** Zustand or Redux for cart + TanStack Query for product catalog (server state)

Cart actions (`ADD_ITEM`, `REMOVE_ITEM`, `UPDATE_QTY`) map cleanly to reducer actions. Derived values (`total`, `itemCount`) should be computed via selectors/`useMemo`, not stored separately.

---

### Q8: How would you test components that use Context?

**Answer:**

**Strategy 1: Test wrapper utility**

```typescript
function renderWithAuth(ui: React.ReactElement, authOverrides?: Partial<AuthContextValue>) {
  const value: AuthContextValue = {
    user: { id: '1', email: 'test@test.com', displayName: 'Test' },
    isAuthenticated: true,
    isLoading: false,
    signIn: jest.fn(),
    signOut: jest.fn(),
    ...authOverrides,
  };

  return render(
    <AuthContext.Provider value={value}>{ui}</AuthContext.Provider>
  );
}
```

**Strategy 2: Test Provider + hook integration** — mount `AuthProvider` with mocked SecureStore/fetch.

**Strategy 3: Test reducer in isolation** — pure function tests without React:

```typescript
expect(todoReducer({ todos: [] }, { type: 'ADD', title: 'Buy milk' }).todos).toHaveLength(1);
```

Best practice: export reducer and initial state for unit tests; keep Provider thin.

Use `@testing-library/react-native` and mock network/storage boundaries.

---

## Key Takeaways

1. **`useState`** for simple local state; use functional updates when depending on prior state
2. **`useReducer`** for complex transitions; pair with Context for shared state
3. **Context** eliminates prop drilling but requires performance discipline
4. **Memoize provider values** and **split contexts** by domain and state/dispatch
5. **Context is enough** for auth, theme, locale — not for high-frequency or server cache
6. **Test reducers separately**; wrap components with mock providers for integration tests

---

**Navigation:** [← Previous: State Management Overview](state-management-overview.md) | [Next: Redux Toolkit →](state-management-redux.md)
