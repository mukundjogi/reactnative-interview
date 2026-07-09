# State Management: Zustand

**Navigation:** [← Previous: Redux Toolkit](state-management-redux.md) | [Next: MobX →](state-management-mobx.md)

---

## Table of Contents

1. [Introduction](#introduction)
2. [Why Zustand?](#why-zustand)
3. [Creating a Store](#creating-a-store)
4. [Using Stores in Components](#using-stores-in-components)
5. [Selectors and Shallow Comparison](#selectors-and-shallow-comparison)
6. [Actions and Async Logic](#actions-and-async-logic)
7. [Persist Middleware](#persist-middleware)
8. [DevTools Integration](#devtools-integration)
9. [Zustand vs Redux](#zustand-vs-redux)
10. [Production Patterns](#production-patterns)
11. [Interview Questions & Answers](#interview-questions--answers)
12. [Key Takeaways](#key-takeaways)

---

## Introduction

**Zustand** (German for "state") is a minimal, fast state management library for React and React Native. It provides a simple API — create a store, subscribe with hooks — without the boilerplate of Redux or the Provider requirement of Context.

Zustand has become one of the most popular choices for client state in modern React Native apps, often paired with TanStack Query for server state.

```bash
npm install zustand
```

---

## Why Zustand?

| Feature | Zustand |
|---------|---------|
| Bundle size | ~1 KB gzipped |
| Boilerplate | Minimal |
| Provider required | No |
| Selective subscriptions | Yes (built-in) |
| TypeScript support | Excellent |
| Learning curve | Low |
| DevTools | Via middleware |
| Persistence | Via middleware |

Zustand fits the "start simple, scale when needed" philosophy. Many teams migrate from Context to Zustand when context re-render issues become painful, or from Redux when boilerplate outweighs benefits.

---

## Creating a Store

### Basic Store

```typescript
import { create } from 'zustand';

interface BearState {
  bears: number;
  increase: () => void;
  decrease: () => void;
  reset: () => void;
}

export const useBearStore = create<BearState>((set) => ({
  bears: 0,
  increase: () => set((state) => ({ bears: state.bears + 1 })),
  decrease: () => set((state) => ({ bears: Math.max(0, state.bears - 1) })),
  reset: () => set({ bears: 0 }),
}));
```

### Store with TypeScript and Complex State

```typescript
import { create } from 'zustand';

interface User {
  id: string;
  email: string;
  displayName: string;
}

interface AuthState {
  user: User | null;
  token: string | null;
  isLoading: boolean;
  error: string | null;
  signIn: (email: string, password: string) => Promise<void>;
  signOut: () => void;
  clearError: () => void;
}

export const useAuthStore = create<AuthState>((set, get) => ({
  user: null,
  token: null,
  isLoading: false,
  error: null,

  signIn: async (email, password) => {
    set({ isLoading: true, error: null });
    try {
      const response = await fetch('https://api.example.com/login', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ email, password }),
      });
      if (!response.ok) throw new Error('Invalid credentials');
      const { user, token } = await response.json();
      set({ user, token, isLoading: false });
    } catch (err) {
      set({
        error: err instanceof Error ? err.message : 'Sign in failed',
        isLoading: false,
      });
    }
  },

  signOut: () => {
    set({ user: null, token: null, error: null });
  },

  clearError: () => set({ error: null }),
}));
```

### Multiple Stores vs Single Store

```typescript
// ✅ Feature-split stores (recommended)
export const useAuthStore = create<AuthState>(/* ... */);
export const useCartStore = create<CartState>(/* ... */);
export const useSettingsStore = create<SettingsState>(/* ... */);

// ⚠️ Single god store — harder to maintain at scale
export const useAppStore = create<AppState>(/* everything */);
```

---

## Using Stores in Components

```typescript
import React from 'react';
import { View, Text, Pressable, ActivityIndicator, StyleSheet } from 'react-native';
import { useAuthStore } from '../stores/authStore';

export function ProfileHeader() {
  const user = useAuthStore((state) => state.user);
  const signOut = useAuthStore((state) => state.signOut);

  if (!user) return null;

  return (
    <View style={styles.container}>
      <Text style={styles.name}>{user.displayName}</Text>
      <Text style={styles.email}>{user.email}</Text>
      <Pressable onPress={signOut} style={styles.button}>
        <Text style={styles.buttonText}>Sign Out</Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { padding: 16 },
  name: { fontSize: 20, fontWeight: '700' },
  email: { color: '#666', marginTop: 4 },
  button: { marginTop: 12, padding: 10, backgroundColor: '#FF3B30', borderRadius: 8 },
  buttonText: { color: '#fff', textAlign: 'center' },
});
```

### Accessing Store Outside React

```typescript
// Imperative access — useful in interceptors, navigation guards
const token = useAuthStore.getState().token;
useAuthStore.getState().signOut();

// Subscribe to changes outside React
const unsubscribe = useAuthStore.subscribe(
  (state) => state.token,
  (token) => console.log('Token changed:', token)
);
```

---

## Selectors and Shallow Comparison

Zustand re-renders a component only when the **selected slice** changes (strict equality by default).

### Primitive Selectors (Best Performance)

```typescript
// ✅ Re-renders only when bears count changes
const bears = useBearStore((state) => state.bears);
```

### Object Selectors Need shallow

```typescript
import { shallow } from 'zustand/shallow';
import { useCartStore } from '../stores/cartStore';

export function CartSummary() {
  const { items, total } = useCartStore(
    (state) => ({
      items: state.items,
      total: state.items.reduce((sum, i) => sum + i.price * i.quantity, 0),
    }),
    shallow
  );

  return (
    <View>
      <Text>{items.length} items</Text>
      <Text>Total: ${total.toFixed(2)}</Text>
    </View>
  );
}
```

### Separate Selectors Pattern

```typescript
// ✅ Often better than object + shallow
const items = useCartStore((s) => s.items);
const addItem = useCartStore((s) => s.addItem);
```

### Computed Values with subscribeWithSelector

```typescript
import { subscribeWithSelector } from 'zustand/middleware';

interface CartState {
  items: CartItem[];
  addItem: (item: CartItem) => void;
}

export const useCartStore = create(
  subscribeWithSelector<CartState>((set) => ({
    items: [],
    addItem: (item) => set((state) => ({ items: [...state.items, item] })),
  }))
);

// External listener for analytics
useCartStore.subscribe(
  (state) => state.items.length,
  (count) => analytics.track('cart_count_changed', { count })
);
```

---

## Actions and Async Logic

Actions live inside the store — no separate action types or dispatch.

### Shopping Cart Store

```typescript
import { create } from 'zustand';

interface CartItem {
  productId: string;
  name: string;
  price: number;
  quantity: number;
}

interface CartStore {
  items: CartItem[];
  addItem: (item: Omit<CartItem, 'quantity'>) => void;
  removeItem: (productId: string) => void;
  updateQuantity: (productId: string, quantity: number) => void;
  clearCart: () => void;
  getTotal: () => number;
  getItemCount: () => number;
}

export const useCartStore = create<CartStore>((set, get) => ({
  items: [],

  addItem: (item) =>
    set((state) => {
      const existing = state.items.find((i) => i.productId === item.productId);
      if (existing) {
        return {
          items: state.items.map((i) =>
            i.productId === item.productId ? { ...i, quantity: i.quantity + 1 } : i
          ),
        };
      }
      return { items: [...state.items, { ...item, quantity: 1 }] };
    }),

  removeItem: (productId) =>
    set((state) => ({
      items: state.items.filter((i) => i.productId !== productId),
    })),

  updateQuantity: (productId, quantity) =>
    set((state) => ({
      items: state.items.map((i) =>
        i.productId === productId ? { ...i, quantity: Math.max(1, quantity) } : i
      ),
    })),

  clearCart: () => set({ items: [] }),

  getTotal: () =>
    get().items.reduce((sum, item) => sum + item.price * item.quantity, 0),

  getItemCount: () =>
    get().items.reduce((sum, item) => sum + item.quantity, 0),
}));
```

### Cart Badge Component

```typescript
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';
import { useCartStore } from '../stores/cartStore';

export function CartBadge() {
  const itemCount = useCartStore((s) =>
    s.items.reduce((sum, item) => sum + item.quantity, 0)
  );

  if (itemCount === 0) return null;

  return (
    <View style={styles.badge}>
      <Text style={styles.text}>{itemCount > 99 ? '99+' : itemCount}</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  badge: {
    backgroundColor: '#FF3B30',
    borderRadius: 10,
    minWidth: 20,
    height: 20,
    justifyContent: 'center',
    alignItems: 'center',
    paddingHorizontal: 4,
  },
  text: { color: '#fff', fontSize: 11, fontWeight: '700' },
});
```

---

## Persist Middleware

Persist store state to AsyncStorage, MMKV, or SecureStore.

```typescript
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';
import AsyncStorage from '@react-native-async-storage/async-storage';

interface SettingsState {
  theme: 'light' | 'dark' | 'system';
  language: string;
  notificationsEnabled: boolean;
  setTheme: (theme: SettingsState['theme']) => void;
  setLanguage: (language: string) => void;
  toggleNotifications: () => void;
}

export const useSettingsStore = create<SettingsState>()(
  persist(
    (set) => ({
      theme: 'system',
      language: 'en',
      notificationsEnabled: true,
      setTheme: (theme) => set({ theme }),
      setLanguage: (language) => set({ language }),
      toggleNotifications: () =>
        set((state) => ({ notificationsEnabled: !state.notificationsEnabled })),
    }),
    {
      name: 'settings-storage',
      storage: createJSONStorage(() => AsyncStorage),
      partialize: (state) => ({
        theme: state.theme,
        language: state.language,
        notificationsEnabled: state.notificationsEnabled,
      }),
    }
  )
);
```

### MMKV Storage Adapter (Faster)

```typescript
import { MMKV } from 'react-native-mmkv';

const storage = new MMKV({ id: 'zustand-storage' });

const mmkvStorage = {
  getItem: (name: string) => storage.getString(name) ?? null,
  setItem: (name: string, value: string) => storage.set(name, value),
  removeItem: (name: string) => storage.delete(name),
};

// Use in persist config:
// storage: createJSONStorage(() => mmkvStorage),
```

### Hydration Handling

```typescript
import { useEffect, useState } from 'react';
import { useSettingsStore } from '../stores/settingsStore';

export function useHydration() {
  const [hydrated, setHydrated] = useState(useSettingsStore.persist.hasHydrated());

  useEffect(() => {
    const unsub = useSettingsStore.persist.onFinishHydration(() => {
      setHydrated(true);
    });
    return unsub;
  }, []);

  return hydrated;
}

// In App.tsx — show splash until hydrated
export function AppRoot() {
  const hydrated = useHydration();
  if (!hydrated) return <SplashScreen />;
  return <RootNavigator />;
}
```

---

## DevTools Integration

```typescript
import { create } from 'zustand';
import { devtools, persist } from 'zustand/middleware';

interface CounterState {
  count: number;
  increment: () => void;
  decrement: () => void;
}

export const useCounterStore = create<CounterState>()(
  devtools(
    persist(
      (set) => ({
        count: 0,
        increment: () => set((s) => ({ count: s.count + 1 }), false, 'increment'),
        decrement: () => set((s) => ({ count: s.count - 1 }), false, 'decrement'),
      }),
      { name: 'counter-storage' }
    ),
    { name: 'CounterStore' }
  )
);
```

The third argument to `set` in devtools mode is the **action name** shown in Redux DevTools.

For React Native, use **Flipper** with Redux DevTools plugin or remote debugging. In development, `devtools` middleware connects to the same DevTools extension when using remote JS debugging.

---

## Zustand vs Redux

| Aspect | Zustand | Redux Toolkit |
|--------|---------|---------------|
| Boilerplate | Minimal | Moderate |
| Learning curve | Low | Medium-High |
| Provider | Not required | Required |
| DevTools | Middleware | Built-in |
| Middleware ecosystem | Growing | Mature |
| Server state | Use TanStack Query | RTK Query |
| Team conventions | Flexible | Strict/structured |
| Bundle size | ~1 KB | ~15+ KB |
| Selective re-renders | Native selectors | Needs createSelector |
| Testing | Test store directly | Reducer + dispatch tests |

**Choose Zustand when:** Small-medium app, want minimal boilerplate, client state only (with TanStack Query for server), team values simplicity.

**Choose Redux when:** Large team, need strict flux patterns, RTK Query already adopted, extensive middleware, existing Redux codebase.

---

## Production Patterns

### Slice Pattern with Zustand

```typescript
// stores/createAuthSlice.ts
import { StateCreator } from 'zustand';

export interface AuthSlice {
  user: User | null;
  signIn: (credentials: Credentials) => Promise<void>;
  signOut: () => void;
}

export const createAuthSlice: StateCreator<AuthSlice & CartSlice, [], [], AuthSlice> = (set) => ({
  user: null,
  signIn: async (credentials) => { /* ... */ },
  signOut: () => set({ user: null }),
});

// Combined store (optional pattern for related domains)
import { create } from 'zustand';
import { createAuthSlice, AuthSlice } from './createAuthSlice';
import { createCartSlice, CartSlice } from './createCartSlice';

type StoreState = AuthSlice & CartSlice;

export const useBoundStore = create<StoreState>()((...args) => ({
  ...createAuthSlice(...args),
  ...createCartSlice(...args),
}));
```

### Testing Zustand Stores

```typescript
import { useCartStore } from '../cartStore';

describe('cartStore', () => {
  beforeEach(() => {
    useCartStore.setState({ items: [] });
  });

  it('adds item to cart', () => {
    useCartStore.getState().addItem({
      productId: '1',
      name: 'Widget',
      price: 9.99,
    });
    expect(useCartStore.getState().items).toHaveLength(1);
  });

  it('increments quantity for duplicate', () => {
    const item = { productId: '1', name: 'Widget', price: 9.99 };
    useCartStore.getState().addItem(item);
    useCartStore.getState().addItem(item);
    expect(useCartStore.getState().items[0].quantity).toBe(2);
  });
});
```

---

## Interview Questions & Answers

### Q1: What is Zustand, and why is it popular in React Native?

**Answer:**

Zustand is a lightweight state management library using hooks and a simplified flux-like pattern. Popularity reasons:

1. **Tiny API** — `create()` + hook, no providers
2. **Small bundle** — critical for mobile
3. **Selective subscriptions** — components re-render only for selected state
4. **TypeScript-first** — excellent inference
5. **No ceremony** — no action types, reducers, or dispatch for simple cases
6. **Composable middleware** — persist, devtools, immer

It pairs well with TanStack Query: Zustand for client state, TanStack Query for server state — a modern RN stack replacing Redux-heavy architectures.

---

### Q2: How do you create and use a Zustand store?

**Answer:**

```typescript
const useStore = create<State>((set, get) => ({
  count: 0,
  increment: () => set((s) => ({ count: s.count + 1 })),
  double: () => get().count * 2,
}));
```

In components:
```typescript
const count = useStore((s) => s.count);
const increment = useStore((s) => s.increment);
```

Outside React:
```typescript
useStore.getState().increment();
```

`set` merges partial state (or accepts updater function). `get` reads current state inside actions — useful for derived logic without storing duplicates.

No Provider wrapper needed — store is a module singleton (or create multiple stores per feature).

---

### Q3: How do selectors work in Zustand, and how do you optimize re-renders?

**Answer:**

The hook `useStore(selector)` subscribes to store changes. Component re-renders only when `selector(nextState) !== selector(prevState)` (Object.is equality).

**Optimizations:**

1. **Select primitives** — `(s) => s.count` not `(s) => s`
2. **Split subscriptions** — separate hooks for count vs actions
3. **Use `shallow`** for object/array selections from multiple fields
4. **Avoid creating new objects in selector** without shallow compare
5. **Compute derived data outside** or memoize expensive selectors

Actions (functions) are stable references — selecting `s => s.increment` won't cause extra re-renders.

This is Zustand's main advantage over Context — granular subscriptions without manual context splitting.

---

### Q4: How does Zustand persist middleware work in React Native?

**Answer:**

`persist` middleware serializes store state to storage on changes and rehydrates on app launch.

```typescript
persist(storeCreator, {
  name: 'storage-key',
  storage: createJSONStorage(() => AsyncStorage),
  partialize: (state) => ({ theme: state.theme }), // persist subset
});
```

Key concepts:
- **`partialize`** — choose which fields to persist (don't persist tokens in plain AsyncStorage)
- **`onRehydrateStorage`** — callback before/after hydration
- **`hasHydrated` / `onFinishHydration`** — gate UI until restored
- **MMKV adapter** — faster than AsyncStorage for large state

For sensitive data (auth tokens), use SecureStore/MMKV with encryption, not default AsyncStorage.

Handle hydration flash with splash screen or PersistGate-like pattern.

---

### Q5: How do you integrate Redux DevTools with Zustand?

**Answer:**

Wrap store creator with `devtools` middleware:

```typescript
const useStore = create<State>()(
  devtools(
    (set) => ({ /* state + actions */ }),
    { name: 'MyStore' }
  )
);
```

Pass action name as third arg to `set`:
```typescript
set({ count: 1 }, false, 'increment');
```

In React Native development, connect via Flipper Redux DevTools plugin or remote JS debugging with browser extension.

Limitation: DevTools support is good but less mature than native Redux integration — acceptable for most apps.

Combine with `persist`: `devtools(persist(...))` — order matters; typically `devtools(persist(...))` for DevTools to see rehydration.

---

### Q6: How do you handle async actions in Zustand?

**Answer:**

Async logic lives directly in store actions:

```typescript
signIn: async (email, password) => {
  set({ isLoading: true, error: null });
  try {
    const data = await api.login(email, password);
    set({ user: data.user, token: data.token, isLoading: false });
  } catch (err) {
    set({ error: 'Failed', isLoading: false });
  }
},
```

No thunks needed. Use `get()` to read current state mid-action.

For complex async orchestration (debounced search, cancellation), combine with abort controllers or move logic to TanStack Query for server operations.

Testing: mock fetch, call `store.getState().signIn(...)`, assert state.

---

### Q7: Compare Zustand and Redux Toolkit. When would you choose each?

**Answer:**

| Factor | Zustand | Redux Toolkit |
|--------|---------|---------------|
| Setup time | Minutes | Hours (structure) |
| Boilerplate | Very low | Moderate |
| Scalable conventions | Team-defined | Ecosystem-defined |
| DevTools | Good | Excellent |
| Server cache | External (TanStack Query) | RTK Query integrated |
| Enterprise teams | Growing adoption | Established standard |

**Choose Zustand:** Greenfield RN app, small-medium team, client state focus, minimize bundle and boilerplate, already using TanStack Query.

**Choose Redux:** Existing Redux codebase, team knows Redux, need RTK Query unified stack, strict unidirectional patterns, complex middleware (sagas historically).

Many teams start Zustand and only migrate to Redux if complexity demands — migration is feasible slice-by-slice.

---

### Q8: How do you test Zustand stores and components that use them?

**Answer:**

**Store unit tests** — reset state between tests:

```typescript
beforeEach(() => useStore.setState(initialState));
```

Test actions via `getState().action()` and assert resulting state. No Provider needed.

**Component tests** — render normally; Zustand hook works out of the box:

```typescript
render(<CartBadge />);
expect(screen.getByText('3')).toBeTruthy();
```

**Mock store** (optional for isolation):

```typescript
jest.spyOn(cartStore, 'useCartStore').mockImplementation((selector) =>
  selector({ items: mockItems, addItem: jest.fn(), /* ... */ })
);
```

**Integration tests** — manipulate store state as preconditions:

```typescript
useAuthStore.setState({ user: mockUser, token: 'abc' });
render(<ProfileScreen />);
```

Zustand's test ergonomics are a major advantage over Redux — no Provider boilerplate for most tests.

---

## Key Takeaways

1. **Zustand** offers minimal API with powerful selective subscriptions — ideal for RN client state
2. **No Provider required** — stores work inside and outside React components
3. **Use selectors** and `shallow` to prevent unnecessary re-renders
4. **Persist middleware** with AsyncStorage/MMKV for offline preferences
5. **DevTools middleware** aids debugging in development
6. **Pair with TanStack Query** for server state — Zustand isn't a cache layer
7. **Testing is straightforward** — reset store state, call actions, assert

---

**Navigation:** [← Previous: Redux Toolkit](state-management-redux.md) | [Next: MobX →](state-management-mobx.md)
