# State Management Overview

**Navigation:** [← Previous: React Fundamentals](react-fundamentals.md) | [Next: Hooks & Context →](state-management-hooks-context.md)

---

## Table of Contents

1. [Introduction](#introduction)
2. [What Is State?](#what-is-state)
3. [Categories of State](#categories-of-state)
4. [Local vs Global vs Server State](#local-vs-global-vs-server-state)
5. [When to Use What](#when-to-use-what)
6. [Single Source of Truth](#single-source-of-truth)
7. [The Prop Drilling Problem](#the-prop-drilling-problem)
8. [State Management Decision Framework](#state-management-decision-framework)
9. [Interview Questions & Answers](#interview-questions--answers)
10. [Key Takeaways](#key-takeaways)

---

## Introduction

State management is one of the most frequently discussed topics in React Native interviews. Interviewers want to know whether you understand **what state is**, **where it should live**, and **which tool fits which problem**. This guide establishes the foundational vocabulary before diving into specific libraries like Redux, Zustand, MobX, and TanStack Query.

In React Native, state drives everything: UI rendering, navigation params, form inputs, authentication tokens, cached API responses, and offline sync queues. Choosing the wrong state location leads to bugs, performance issues, and unmaintainable codebases.

---

## What Is State?

**State** is any data that changes over time and affects what the user sees or how the app behaves. When state changes, React re-renders components that depend on it.

State is distinct from **props** (data passed from parent to child) and **derived data** (values computed from existing state).

```typescript
import React, { useState } from 'react';
import { View, Text, TextInput, StyleSheet } from 'react-native';

interface SearchScreenProps {
  placeholder?: string;
}

export function SearchScreen({ placeholder = 'Search products...' }: SearchScreenProps) {
  // query is LOCAL state — it changes as the user types
  const [query, setQuery] = useState('');

  // filteredCount is DERIVED — computed from state, not stored separately
  const trimmedQuery = query.trim();
  const hasQuery = trimmedQuery.length > 0;

  return (
    <View style={styles.container}>
      <TextInput
        style={styles.input}
        value={query}
        onChangeText={setQuery}
        placeholder={placeholder}
        autoCapitalize="none"
        returnKeyType="search"
      />
      <Text style={styles.hint}>
        {hasQuery ? `Searching for "${trimmedQuery}"` : 'Type to search'}
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 16 },
  input: {
    borderWidth: 1,
    borderColor: '#ccc',
    borderRadius: 8,
    padding: 12,
    fontSize: 16,
  },
  hint: { marginTop: 8, color: '#666' },
});
```

### Types of State by Lifetime

| Type | Lifetime | Example |
|------|----------|---------|
| **Ephemeral UI state** | Component mount → unmount | Modal open, input focus, animation progress |
| **Session state** | App foreground session | Current tab, scroll position, draft form |
| **Persistent client state** | Survives app restarts | Theme preference, onboarding completed |
| **Server state** | Owned by backend | User profile, product catalog, orders |

---

## Categories of State

Modern React Native apps typically juggle four categories of state simultaneously:

### 1. UI State

Controls presentation and interaction. Usually local to a component or screen.

```typescript
const [isExpanded, setIsExpanded] = useState(false);
const [selectedTab, setSelectedTab] = useState<'home' | 'profile'>('home');
```

### 2. Client / Application State

Shared across multiple screens. Examples: authenticated user, shopping cart, feature flags.

```typescript
// Conceptual — actual implementation varies by library
interface AppState {
  user: User | null;
  cart: CartItem[];
  theme: 'light' | 'dark';
}
```

### 3. Server State

Data fetched from APIs. It is **asynchronous**, **shared**, and can become **stale**.

```typescript
interface Product {
  id: string;
  name: string;
  price: number;
}

// Server state is often cached, refetched, and invalidated
// TanStack Query handles this category specifically
```

### 4. URL / Navigation State

In React Native, navigation params and deep link state serve a similar role to URL state on the web.

```typescript
import { NativeStackScreenProps } from '@react-navigation/native-stack';

type RootStackParamList = {
  ProductDetail: { productId: string };
};

type Props = NativeStackScreenProps<RootStackParamList, 'ProductDetail'>;

export function ProductDetailScreen({ route }: Props) {
  const { productId } = route.params; // navigation state
  // ...
}
```

---

## Local vs Global vs Server State

### Local State

Lives inside a single component (or a small subtree). Use `useState`, `useReducer`, or component-specific hooks.

**Best for:** form inputs, toggles, accordion expansion, transient loading flags scoped to one screen.

```typescript
function QuantityPicker() {
  const [quantity, setQuantity] = useState(1);

  return (
    <View style={{ flexDirection: 'row', alignItems: 'center' }}>
      <Button title="-" onPress={() => setQuantity((q) => Math.max(1, q - 1))} />
      <Text style={{ marginHorizontal: 16 }}>{quantity}</Text>
      <Button title="+" onPress={() => setQuantity((q) => q + 1)} />
    </View>
  );
}
```

### Global State

Accessible from many unrelated parts of the app. Managed via Context, Redux, Zustand, MobX, or similar.

**Best for:** authentication, theme, locale, cart, permissions, cross-screen workflows.

```typescript
// Simplified global auth shape
interface AuthState {
  token: string | null;
  user: User | null;
  isAuthenticated: boolean;
}
```

### Server State

Fetched from remote APIs. It has unique characteristics:

- **Asynchronous** — loading, success, error states
- **Shared** — multiple components may need the same data
- **Stale** — can be outdated relative to the server
- **Cacheable** — refetching on every mount is wasteful

Server state is often best handled by **TanStack Query** or **RTK Query**, not by storing API responses in Redux/Zustand alone.

```typescript
// Server state lifecycle
type FetchStatus = 'idle' | 'loading' | 'success' | 'error';

interface ServerDataState<T> {
  data: T | undefined;
  status: FetchStatus;
  error: Error | null;
  lastFetchedAt: number | null;
}
```

---

## When to Use What

Use this decision tree in interviews and real projects:

```
Is the data fetched from an API?
├── YES → Server state (TanStack Query / RTK Query)
└── NO → Is it needed by unrelated components?
    ├── NO → Local state (useState / useReducer)
    └── YES → Is it simple (theme, auth, locale)?
        ├── YES → Context or Zustand
        └── NO → Complex workflows, time-travel, middleware?
            ├── YES → Redux Toolkit
            └── NO → Zustand or MobX
```

### Practical Guidelines

| Scenario | Recommended Approach |
|----------|---------------------|
| Text input on a form | Local `useState` |
| Multi-step wizard on one screen | Local `useReducer` |
| Dark mode toggle app-wide | Context or Zustand |
| Shopping cart across tabs | Zustand, Redux, or Context |
| Product list from REST API | TanStack Query |
| Real-time form validation | Local state + derived values |
| Offline sync queue | Redux Toolkit + middleware or dedicated lib |

### Anti-Patterns to Avoid

1. **Putting everything in global state** — increases re-renders and complexity
2. **Duplicating server data in global store without sync strategy** — stale data bugs
3. **Lifting state too early** — premature globalization
4. **Storing derived data as state** — causes sync bugs

```typescript
// ❌ BAD: storing derived data
const [items, setItems] = useState<Item[]>([]);
const [total, setTotal] = useState(0); // can drift out of sync

// ✅ GOOD: derive at render time
const total = useMemo(
  () => items.reduce((sum, item) => sum + item.price * item.quantity, 0),
  [items]
);
```

---

## Single Source of Truth

The **single source of truth (SSOT)** principle means each piece of data should have exactly one authoritative location. Other parts of the app should **read** from or **derive** from that source, not maintain independent copies.

### Why It Matters

- Prevents inconsistent UI (cart badge shows 3 items, checkout shows 2)
- Simplifies debugging — one place to inspect
- Makes optimistic updates and rollbacks predictable

### Example: Cart as Single Source

```typescript
interface CartItem {
  productId: string;
  name: string;
  quantity: number;
  unitPrice: number;
}

interface CartStore {
  items: CartItem[];
  addItem: (item: Omit<CartItem, 'quantity'>) => void;
  removeItem: (productId: string) => void;
  clear: () => void;
}

// Selectors derive read-only views — never duplicate items[] elsewhere
function selectCartTotal(items: CartItem[]): number {
  return items.reduce((sum, item) => sum + item.unitPrice * item.quantity, 0);
}

function selectItemCount(items: CartItem[]): number {
  return items.reduce((sum, item) => sum + item.quantity, 0);
}
```

### SSOT Across State Categories

| Data | Single Source Of Truth |
|------|------------------------|
| User profile from API | Server cache (TanStack Query) |
| Auth token | Secure storage + in-memory session |
| UI theme preference | Persistent store (MMKV/AsyncStorage) + runtime store |
| Form draft (unsaved) | Local component state until submit |

---

## The Prop Drilling Problem

**Prop drilling** occurs when you pass props through many intermediate components that do not use the data themselves, solely to reach a deeply nested child.

### The Problem Illustrated

```typescript
// ❌ Prop drilling: SettingsThemeOption doesn't use theme,
// but must accept and forward it

interface AppShellProps {
  theme: 'light' | 'dark';
  onToggleTheme: () => void;
}

function AppShell({ theme, onToggleTheme }: AppShellProps) {
  return <MainTabs theme={theme} onToggleTheme={onToggleTheme} />;
}

function MainTabs({ theme, onToggleTheme }: AppShellProps) {
  return <ProfileStack theme={theme} onToggleTheme={onToggleTheme} />;
}

function ProfileStack({ theme, onToggleTheme }: AppShellProps) {
  return <SettingsScreen theme={theme} onToggleTheme={onToggleTheme} />;
}
```

Problems with prop drilling:

1. **Boilerplate** — every intermediate component adds props to its interface
2. **Refactoring cost** — moving a component requires updating the entire chain
3. **Tight coupling** — parent layers know about distant child needs
4. **Testing friction** — must mock props through every layer

### Solutions

| Solution | When to Use |
|----------|-------------|
| **Component composition** | Pass `children` or render props instead of data |
| **Context API** | Moderate sharing (theme, auth, locale) |
| **Global store** | Complex shared state with many consumers |
| **Custom hooks** | Encapsulate state logic; expose via hook not props |

```typescript
// ✅ Composition: avoid drilling by nesting directly
function AppShell() {
  const { theme, toggleTheme } = useTheme();

  return (
    <MainTabs>
      <SettingsScreen theme={theme} onToggleTheme={toggleTheme} />
    </MainTabs>
  );
}

// ✅ Context: consumers read directly
const ThemeContext = React.createContext<ThemeContextValue | null>(null);

export function useTheme(): ThemeContextValue {
  const ctx = React.useContext(ThemeContext);
  if (!ctx) throw new Error('useTheme must be used within ThemeProvider');
  return ctx;
}
```

### When Prop Drilling Is Acceptable

- Shallow trees (1–2 levels)
- Explicit data flow aids readability
- Data is truly needed by intermediate components for layout decisions
- Team prefers explicit props over implicit context

---

## State Management Decision Framework

Before interviews, memorize this framework:

### Step 1: Classify the State

Ask: *Is it UI, client, server, or navigation state?*

### Step 2: Determine Scope

Ask: *Which components need read/write access?*

### Step 3: Evaluate Update Frequency

High-frequency updates (scroll, typing) should stay local or use fine-grained subscriptions (MobX, Zustand selectors).

### Step 4: Consider Persistence

Does it survive app restart? Use MMKV, AsyncStorage, or persist middleware — not plain `useState`.

### Step 5: Pick the Tool

Start with the **simplest** tool that satisfies requirements. Escalate only when pain appears.

```typescript
// Example: classifying state in an e-commerce app
const stateClassification = {
  searchInput: 'local UI',
  cartItems: 'global client',
  productCatalog: 'server',
  selectedCategoryId: 'navigation param or local',
  authToken: 'global client + secure persistence',
};
```

---

## Interview Questions & Answers

### Q1: What is state in React Native, and how does it differ from props?

**Answer:**

**State** is mutable data owned by a component (or external store) that triggers re-renders when updated. **Props** are immutable inputs passed from a parent component.

Key differences:

| Aspect | State | Props |
|--------|-------|-------|
| Ownership | Component or store | Parent component |
| Mutability | Can be updated | Read-only in child |
| Purpose | Internal behavior & UI | Configuration & data flow |
| Update trigger | `setState`, dispatch, store action | Parent re-render |

In React Native, both state and prop changes cause reconciliation — React compares the virtual tree and updates native views accordingly. State should represent **truth the component controls**; props represent **truth the component receives**.

Example: A `ProductCard` receives `product` as a prop (from parent/API), but manages `isFavorite` locally until synced to server.

---

### Q2: What are the main categories of state in a React Native application?

**Answer:**

The four primary categories are:

1. **UI State** — Presentation and interaction: modals, tabs, animations, form field focus. Typically local and short-lived.

2. **Client / Application State** — Business logic on device: auth session, cart, filters, onboarding progress. Shared across screens; may persist locally.

3. **Server State** — Remote data: user profiles, feeds, inventory. Async, cacheable, potentially stale. Best managed with TanStack Query or RTK Query.

4. **Navigation State** — Screen params, stack history, deep link payloads. Managed by React Navigation.

Interview tip: Mention that **server state** has different constraints than client state — caching, invalidation, background refetch — which is why storing all API data in Redux alone is often an anti-pattern.

---

### Q3: When should you use local state vs global state?

**Answer:**

**Use local state when:**

- Only one component (or small subtree) reads/writes the data
- Data is ephemeral (modal open, input value)
- High-frequency updates would cause unnecessary global re-renders
- The state doesn't need to survive navigation

**Use global state when:**

- Unrelated components need the same data (auth, cart, theme)
- Deep component trees would require excessive prop drilling
- Multiple features update the same data (add to cart from product list and detail screen)
- You need centralized middleware (logging, analytics, persistence)

**Rule of thumb:** Start local. Lift state to the nearest common ancestor first. Promote to global only when prop drilling or duplication becomes painful.

Colocation principle: *Keep state as close as possible to where it's used.*

---

### Q4: What is server state, and why is it treated differently from client state?

**Answer:**

**Server state** is data whose authoritative source is a remote server. It differs from client state in several ways:

| Characteristic | Server State | Client State |
|----------------|--------------|--------------|
| Source of truth | Backend | Device |
| Fetching | Async HTTP/GraphQL | Synchronous |
| Staleness | Can become outdated | Always current locally |
| Sharing | Same endpoint, many consumers | App-specific |
| Caching | Beneficial | Usually unnecessary |
| Error handling | Network failures, retries | Rare |

Because of async fetching, loading states, cache invalidation, and background sync, libraries like **TanStack Query** specialize in server state. Putting raw API responses in Redux without a sync layer forces you to reinvent caching, deduplication, and refetch logic.

Example: A product list should be cached with `staleTime`, refetched on focus, and invalidated after a mutation — not manually stored in `useState` on every screen.

---

### Q5: What is the Single Source of Truth principle, and why does it matter?

**Answer:**

**Single Source of Truth (SSOT)** means each piece of application data has one canonical location. All UI and logic derive from or read that location — never maintain duplicate copies that can diverge.

**Why it matters:**

1. **Consistency** — Cart badge and checkout page always show the same count
2. **Debuggability** — Inspect one store/cache instead of hunting duplicates
3. **Predictable updates** — One update path, one invalidation strategy
4. **Easier testing** — Mock one source, not many

Violations include: storing `cartItems` in Redux AND in AsyncStorage without sync, caching user profile in Context AND TanStack Query with different values, or keeping both `firstName`/`lastName` AND a derived `fullName` in state.

**Fix:** Store minimal authoritative data; derive everything else with selectors or `useMemo`.

---

### Q6: What is prop drilling, and what problems does it cause?

**Answer:**

**Prop drilling** is passing data through multiple component layers via props, where intermediate components act as pass-through pipes without using the data themselves.

**Problems:**

1. **Maintenance burden** — Adding a new prop requires updating every layer's types and destructuring
2. **Reduced reusability** — Intermediate components become coupled to unrelated data
3. **Refactoring risk** — Restructuring the tree breaks prop chains
4. **Verbose code** — Interfaces balloon with irrelevant props

**Solutions:** React Context for moderate sharing, global stores (Zustand/Redux) for complex state, component composition to skip layers, or custom hooks that encapsulate logic.

**When drilling is OK:** Shallow trees, explicit data flow preferences, or when intermediate components genuinely need the data for rendering decisions.

---

### Q7: How do you decide which state management approach to use in a React Native project?

**Answer:**

Use a structured decision process:

1. **Classify state** — UI, client, server, or navigation
2. **Assess scope** — Single component vs app-wide
3. **Evaluate complexity** — Simple toggle vs multi-step async workflow
4. **Consider team & ecosystem** — Existing Redux codebase vs greenfield
5. **Start simple** — `useState` → `useReducer` → Context → Zustand → Redux

**Quick reference:**

| Need | Tool |
|------|------|
| Form input, modal | `useState` |
| Complex local logic | `useReducer` |
| Theme, auth, locale | Context or Zustand |
| API data with caching | TanStack Query |
| Large app, middleware, DevTools | Redux Toolkit |
| Fine-grained reactivity | MobX |

Always separate **server state** from **client state**. In modern RN apps, the most common production stack is **Zustand (or Context) for client state + TanStack Query for server state**, with Redux reserved for teams needing strict patterns or RTK Query integration.

Mention trade-offs: boilerplate vs flexibility, learning curve vs team familiarity, and performance (re-render granularity).

---

## Key Takeaways

1. **State is any changing data that affects UI or behavior** — classify it before choosing a tool
2. **Local, global, and server state have different constraints** — don't treat API data like a boolean toggle
3. **Single Source of Truth prevents inconsistency** — derive, don't duplicate
4. **Prop drilling is a smell, not always a sin** — solve with Context, composition, or global stores when it hurts
5. **Start with the simplest solution** — escalate complexity only when requirements demand it
6. **Modern RN apps often combine tools** — e.g., Zustand + TanStack Query

---

**Navigation:** [← Previous: React Fundamentals](react-fundamentals.md) | [Next: Hooks & Context →](state-management-hooks-context.md)
