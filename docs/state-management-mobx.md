# State Management: MobX

**Navigation:** [← Previous: Zustand](state-management-zustand.md) | [Next: TanStack Query →](state-management-react-query.md)

---

## Table of Contents

1. [Introduction](#introduction)
2. [MobX Core Concepts](#mobx-core-concepts)
3. [Observable State](#observable-state)
4. [Actions](#actions)
5. [Computed Values](#computed-values)
6. [makeAutoObservable](#makeautoobservable)
7. [Observer HOC and Hooks](#observer-hoc-and-hooks)
8. [MobX with React Native](#mobx-with-react-native)
9. [MobX vs Other Libraries](#mobx-vs-other-libraries)
10. [Interview Questions & Answers](#interview-questions--answers)
11. [Key Takeaways](#key-takeaways)

---

## Introduction

**MobX** is a battle-tested reactive state management library that uses **transparent functional reactive programming (TFRP)**. Instead of explicit dispatch/reducers, you mutate observable state and MobX automatically tracks dependencies and updates observers.

MobX appeals to developers who prefer **OOP/class-based stores**, **automatic reactivity**, and **minimal boilerplate** — with fine-grained updates that can outperform naive Context implementations.

```bash
npm install mobx mobx-react-lite
```

---

## MobX Core Concepts

MobX revolves around four concepts:

| Concept | Role |
|---------|------|
| **Observable** | State that MobX tracks for changes |
| **Action** | Functions that modify observables (batched, transactional) |
| **Computed** | Derived values cached until dependencies change |
| **Reaction** | Side effects that run when observables change (autorun, reaction) |

### Mental Model

```
Observable state changes → MobX notifies observers → React components re-render (via observer)
```

Unlike Redux's explicit event log, MobX tracks **which observables each component read** during render and re-renders only when those specific values change.

---

## Observable State

### Class-Based Store (Classic Pattern)

```typescript
import { makeAutoObservable } from 'mobx';

export interface Todo {
  id: string;
  title: string;
  completed: boolean;
}

export class TodoStore {
  todos: Todo[] = [];
  filter: 'all' | 'active' | 'completed' = 'all';

  constructor() {
    makeAutoObservable(this);
  }

  addTodo(title: string) {
    this.todos.push({
      id: Date.now().toString(),
      title,
      completed: false,
    });
  }

  toggleTodo(id: string) {
    const todo = this.todos.find((t) => t.id === id);
    if (todo) todo.completed = !todo.completed;
  }

  removeTodo(id: string) {
    this.todos = this.todos.filter((t) => t.id !== id);
  }

  setFilter(filter: TodoStore['filter']) {
    this.filter = filter;
  }

  get filteredTodos(): Todo[] {
    switch (this.filter) {
      case 'active':
        return this.todos.filter((t) => !t.completed);
      case 'completed':
        return this.todos.filter((t) => t.completed);
      default:
        return this.todos;
    }
  }

  get activeCount(): number {
    return this.todos.filter((t) => !t.completed).length;
  }

  get completedCount(): number {
    return this.todos.filter((t) => t.completed).length;
  }
}

export const todoStore = new TodoStore();
```

### Providing Store via Context

```typescript
import React, { createContext, useContext } from 'react';
import { TodoStore, todoStore } from './TodoStore';

const TodoStoreContext = createContext<TodoStore | null>(null);

export function TodoStoreProvider({
  children,
  store = todoStore,
}: {
  children: React.ReactNode;
  store?: TodoStore;
}) {
  return (
    <TodoStoreContext.Provider value={store}>{children}</TodoStoreContext.Provider>
  );
}

export function useTodoStore(): TodoStore {
  const store = useContext(TodoStoreContext);
  if (!store) throw new Error('useTodoStore requires TodoStoreProvider');
  return store;
}
```

---

## Actions

**Actions** are the only place observables should be mutated (enforced with `enforceActions: 'always'` in production configs).

### Action Decorators (Legacy/TypeScript config)

```typescript
import { makeObservable, observable, action, computed } from 'mobx';

class CounterStore {
  count = 0;

  constructor() {
    makeObservable(this, {
      count: observable,
      increment: action,
      decrement: action,
      double: computed,
    });
  }

  increment() {
    this.count += 1;
  }

  decrement() {
    this.count = Math.max(0, this.count - 1);
  }

  get double() {
    return this.count * 2;
  }
}
```

### Async Actions

```typescript
import { makeAutoObservable, runInAction } from 'mobx';

interface User {
  id: string;
  email: string;
}

export class AuthStore {
  user: User | null = null;
  isLoading = false;
  error: string | null = null;

  constructor() {
    makeAutoObservable(this);
  }

  async signIn(email: string, password: string) {
    this.isLoading = true;
    this.error = null;

    try {
      const response = await fetch('https://api.example.com/login', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ email, password }),
      });

      if (!response.ok) throw new Error('Invalid credentials');

      const data = await response.json();

      // Async updates must be wrapped in runInAction
      runInAction(() => {
        this.user = data.user;
        this.isLoading = false;
      });
    } catch (err) {
      runInAction(() => {
        this.error = err instanceof Error ? err.message : 'Sign in failed';
        this.isLoading = false;
      });
    }
  }

  signOut() {
    this.user = null;
    this.error = null;
  }

  get isAuthenticated() {
    return this.user !== null;
  }
}
```

**Important:** After `await`, wrap mutations in `runInAction` because the async continuation runs outside the action context.

---

## Computed Values

**Computed** properties derive values from observables and cache results until dependencies change.

```typescript
import { makeAutoObservable } from 'mobx';

interface CartItem {
  productId: string;
  name: string;
  price: number;
  quantity: number;
}

export class CartStore {
  items: CartItem[] = [];

  constructor() {
    makeAutoObservable(this);
  }

  addItem(item: Omit<CartItem, 'quantity'>) {
    const existing = this.items.find((i) => i.productId === item.productId);
    if (existing) {
      existing.quantity += 1;
    } else {
      this.items.push({ ...item, quantity: 1 });
    }
  }

  removeItem(productId: string) {
    this.items = this.items.filter((i) => i.productId !== productId);
  }

  get total(): number {
    return this.items.reduce((sum, item) => sum + item.price * item.quantity, 0);
  }

  get itemCount(): number {
    return this.items.reduce((sum, item) => sum + item.quantity, 0);
  }

  get isEmpty(): boolean {
    return this.items.length === 0;
  }
}
```

Benefits:
- **No duplicate state** — total is never out of sync with items
- **Lazy evaluation** — computed only runs when accessed
- **Memoization** — recalculates only when `items` changes

---

## makeAutoObservable

`makeAutoObservable` (MobX 6+) automatically infers observables, actions, and computed from class properties and getters.

```typescript
import { makeAutoObservable } from 'mobx';

class ProductStore {
  products: Product[] = [];
  selectedId: string | null = null;
  isLoading = false;

  constructor() {
    makeAutoObservable(this, {}, { autoBind: true });
  }

  // Automatically → action
  selectProduct(id: string) {
    this.selectedId = id;
  }

  // Automatically → computed
  get selectedProduct(): Product | undefined {
    return this.products.find((p) => p.id === this.selectedId);
  }

  // Automatically → action (async needs runInAction after await)
  async fetchProducts() {
    this.isLoading = true;
    const data = await fetchProductsFromApi();
    runInAction(() => {
      this.products = data;
      this.isLoading = false;
    });
  }
}
```

Options:
- **`autoBind: true`** — methods bound to instance (safe to destructure)
- **Overrides map** — exclude fields: `makeAutoObservable(this, { privateField: false })`
- For plain objects: `observable()` + manual actions instead of classes

### Plain Object Store Alternative

```typescript
import { observable, action, computed, makeObservable } from 'mobx';

function createCounterStore() {
  const store = makeObservable(
    {
      count: 0,
      increment() {
        store.count += 1;
      },
      get doubled() {
        return store.count * 2;
      },
    },
    {
      count: observable,
      increment: action,
      doubled: computed,
    }
  );
  return store;
}
```

---

## Observer HOC and Hooks

React components must be wrapped with **`observer`** to react to observable changes.

### Function Component with observer

```typescript
import React from 'react';
import { observer } from 'mobx-react-lite';
import { View, Text, FlatList, Pressable, TextInput, StyleSheet } from 'react-native';
import { useTodoStore } from '../stores/TodoStoreContext';

export const TodoListScreen = observer(function TodoListScreen() {
  const store = useTodoStore();
  const [input, setInput] = React.useState('');

  return (
    <View style={styles.container}>
      <View style={styles.filters}>
        {(['all', 'active', 'completed'] as const).map((f) => (
          <Pressable key={f} onPress={() => store.setFilter(f)} style={styles.filterBtn}>
            <Text style={store.filter === f ? styles.activeFilter : undefined}>{f}</Text>
          </Pressable>
        ))}
      </View>

      <Text style={styles.stats}>
        Active: {store.activeCount} | Completed: {store.completedCount}
      </Text>

      <FlatList
        data={store.filteredTodos}
        keyExtractor={(item) => item.id}
        renderItem={({ item }) => (
          <Pressable onPress={() => store.toggleTodo(item.id)} style={styles.todoRow}>
            <Text style={item.completed ? styles.completed : undefined}>{item.title}</Text>
          </Pressable>
        )}
      />

      <View style={styles.inputRow}>
        <TextInput
          value={input}
          onChangeText={setInput}
          placeholder="New todo"
          style={styles.input}
        />
        <Pressable
          onPress={() => {
            if (input.trim()) {
              store.addTodo(input.trim());
              setInput('');
            }
          }}
          style={styles.addBtn}
        >
          <Text style={styles.addText}>Add</Text>
        </Pressable>
      </View>
    </View>
  );
});

const styles = StyleSheet.create({
  container: { flex: 1, padding: 16 },
  filters: { flexDirection: 'row', gap: 12, marginBottom: 12 },
  filterBtn: { padding: 8 },
  activeFilter: { fontWeight: '700', color: '#007AFF' },
  stats: { marginBottom: 8, color: '#666' },
  todoRow: { paddingVertical: 12, borderBottomWidth: StyleSheet.hairlineWidth, borderBottomColor: '#eee' },
  completed: { textDecorationLine: 'line-through', color: '#999' },
  inputRow: { flexDirection: 'row', marginTop: 16 },
  input: { flex: 1, borderWidth: 1, borderColor: '#ddd', borderRadius: 8, padding: 10 },
  addBtn: { marginLeft: 8, backgroundColor: '#007AFF', borderRadius: 8, paddingHorizontal: 16, justifyContent: 'center' },
  addText: { color: '#fff', fontWeight: '600' },
});
```

### Cart Badge — Fine-Grained Updates

```typescript
import { observer } from 'mobx-react-lite';
import { View, Text, StyleSheet } from 'react-native';
import { cartStore } from '../stores/CartStore';

// Only re-renders when cartStore.itemCount changes — not when unrelated store fields change
export const CartBadge = observer(function CartBadge() {
  const count = cartStore.itemCount;

  if (count === 0) return null;

  return (
    <View style={styles.badge}>
      <Text style={styles.text}>{count > 99 ? '99+' : count}</Text>
    </View>
  );
});

const styles = StyleSheet.create({
  badge: { backgroundColor: '#FF3B30', borderRadius: 10, minWidth: 20, height: 20, justifyContent: 'center', alignItems: 'center' },
  text: { color: '#fff', fontSize: 11, fontWeight: '700' },
});
```

### observer vs useObserver (Legacy)

Prefer `observer` HOC/wrapper from `mobx-react-lite`. The `useObserver` hook is largely superseded.

**Rule:** Any component reading observable data must be an `observer`.

---

## MobX with React Native

### Configure MobX

```typescript
import { configure } from 'mobx';

configure({
  enforceActions: 'always', // mutations only in actions
  computedRequiresReaction: true,
  reactionRequiresObservable: true,
  observableRequiresReaction: false,
});
```

Call in app entry (`index.js` / `App.tsx`).

### Root Store Pattern

```typescript
import { AuthStore } from './AuthStore';
import { CartStore } from './CartStore';

export class RootStore {
  auth: AuthStore;
  cart: CartStore;

  constructor() {
    this.auth = new AuthStore();
    this.cart = new CartStore();
  }
}

export const rootStore = new RootStore();
```

### FlatList Considerations

Pass observable arrays directly — `observer` tracks `filteredTodos`. For very large lists, ensure items are observable objects and consider `React.memo` on row components that receive item props.

---

## MobX vs Other Libraries

| Aspect | MobX | Redux | Zustand |
|--------|------|-------|---------|
| Paradigm | Reactive/OOP | Flux/FP | Minimal flux |
| Mutations | Direct (in actions) | Immutable reducers | set() merges |
| Boilerplate | Low | Medium-High | Very low |
| Re-render granularity | Automatic tracking | Manual selectors | Manual selectors |
| Learning curve | Medium | Medium-High | Low |
| DevTools | mobx-devtools | Excellent | Good |
| Class support | Native | N/A | N/A |

---

## Interview Questions & Answers

### Q1: What is MobX, and how does its reactivity model work?

**Answer:**

MobX is a reactive state library using **Transparent Functional Reactive Programming**. You mark state as **observable**; when observables change, anything that **depends** on them (computed values, observer components, reactions) updates automatically.

During render, MobX records which observables were accessed. When those observables change, only dependent observers re-render — fine-grained without manual selectors.

Contrast with Redux: explicit dispatch → reducer → new state → selector comparison.
MobX: mutate observable in action → MobX notifies tracked dependents.

This makes MobX intuitive for developers from OOP backgrounds but requires understanding action boundaries and `observer` wrapping.

---

### Q2: Explain observable, action, and computed in MobX.

**Answer:**

- **Observable** — tracked state. Can be primitives, objects, arrays, maps. Changes trigger dependents.

- **Action** — functions that modify observables. Batched and transactional. Enforce with `enforceActions: 'always'` to prevent stray mutations.

- **Computed** — derived values defined as getters. Cached (memoized) until upstream observables change. Must be pure — no side effects.

Example: `items` observable → `total` computed from items → `CartScreen` observer reads total → re-renders only when items affecting total change.

Anti-pattern: storing computed values as regular observables updated manually — duplicates source of truth.

---

### Q3: What is makeAutoObservable, and how does it differ from makeObservable?

**Answer:**

**`makeAutoObservable(target)`** (MobX 6+): Automatically infers:
- Instance fields → `observable`
- Getters → `computed`
- Methods → `action`
- Setter-like methods → `action`

**`makeObservable(target, annotations)`**: Explicit annotation required for each member — more control, verbose.

Use `makeAutoObservable` for rapid development and class stores. Use explicit `makeObservable` when you need fine control (exclude methods from being actions, mark private fields non-observable).

For async methods: code before first `await` runs in action context; after `await`, use `runInAction(() => { ... })`.

`autoBind: true` ensures methods work when destructured.

---

### Q4: What is the observer HOC, and why is it required?

**Answer:**

`observer` from `mobx-react-lite` wraps React function components to track observable access during render.

Without `observer`:
- Component reads `store.count` once
- Store updates but component **doesn't re-render**

With `observer`:
- MobX tracks `store.count` during render
- When `count` changes, component re-renders automatically

```typescript
export const Counter = observer(function Counter() {
  return <Text>{counterStore.count}</Text>;
});
```

Only wrap components that read observables. Pure presentational components receiving props don't need `observer`.

Class components used `observer` as decorator; function components use wrapper call syntax.

---

### Q5: How do you handle async operations in MobX?

**Answer:**

Pattern:

```typescript
async fetchData() {
  this.isLoading = true; // in action context
  try {
    const data = await api.getData();
    runInAction(() => {
      this.data = data;
      this.isLoading = false;
    });
  } catch (e) {
    runInAction(() => {
      this.error = 'Failed';
      this.isLoading = false;
    });
  }
}
```

After `await`, execution leaves the original action context — **`runInAction`** wraps mutations to keep them in actions and batch updates.

Alternative: `flow` generator functions (`makeObservable` with `flow`) handle async automatically — yields replace await, MobX wraps continuations.

For server state with caching/refetch, many teams use TanStack Query alongside MobX for client state.

---

### Q6: What are MobX reactions (autorun, reaction, when)?

**Answer:**

**Reactions** run side effects when observables change — not for rendering UI.

| API | Behavior |
|-----|----------|
| `autorun(fn)` | Runs immediately; re-runs when any accessed observable changes |
| `reaction(trackFn, effectFn)` | Effect runs when tracked data changes (more controlled) |
| `when(predicate, effect)` | One-time effect when predicate becomes true |

React Native use cases:
- Persist cart to storage when items change
- Analytics when auth state changes
- Navigation redirect when session expires

```typescript
import { reaction } from 'mobx';

reaction(
  () => cartStore.items.length,
  (count) => AsyncStorage.setItem('cart_count', String(count))
);
```

Clean up reactions on unmount with returned disposer. Don't duplicate UI update logic in reactions — use `observer` for rendering.

---

### Q7: Compare MobX with Redux and Zustand.

**Answer:**

**MobX strengths:**
- Automatic dependency tracking — no manual selectors
- Natural OOP/class modeling
- Direct mutable-style code (inside actions) with reactive propagation
- Excellent for complex domain models with many interdependent computed values

**MobX weaknesses:**
- Implicit reactivity can surprise developers (forgetting `observer`, missing `runInAction`)
- Less standardized than Redux in enterprise
- Debugging requires mobx-devtools trace
- Harder to serialize/time-travel than Redux

**vs Redux:** Redux favors explicit events and immutable updates; better for large teams wanting strict patterns. MobX favors productivity and fine-grained updates.

**vs Zustand:** Zustand simpler, hook-based, smaller learning curve. MobX better when domain has rich computed derivations and class-based architecture.

Modern stack: MobX (client) + TanStack Query (server).

---

### Q8: How do you test MobX stores?

**Answer:**

Stores are plain classes — test without React:

```typescript
describe('CartStore', () => {
  let store: CartStore;

  beforeEach(() => {
    store = new CartStore();
  });

  it('adds items and computes total', () => {
    store.addItem({ productId: '1', name: 'Widget', price: 10 });
    store.addItem({ productId: '1', name: 'Widget', price: 10 });
    expect(store.itemCount).toBe(2);
    expect(store.total).toBe(20);
  });

  it('filters completed todos', () => {
    const todoStore = new TodoStore();
    todoStore.addTodo('Task 1');
    todoStore.toggleTodo(todoStore.todos[0].id);
    todoStore.setFilter('active');
    expect(todoStore.filteredTodos).toHaveLength(0);
  });
});
```

**Component tests:** Render with Provider, wrap component in `observer`, mutate store, assert UI.

**Async tests:** Mock fetch, call action, `await` flush, assert store state.

Configure `enforceActions: 'never'` in test setup if testing direct mutations — or always use actions in tests for realism.

---

## Key Takeaways

1. **MobX** uses observables, actions, computed values, and reactions for automatic reactivity
2. **`makeAutoObservable`** simplifies class-based store setup in MobX 6+
3. **`observer`** is required on components that read observable data
4. **Async mutations** after `await` need **`runInAction`**
5. **Computed getters** replace duplicated derived state
6. **Fine-grained updates** happen automatically — no manual selector wiring
7. Pair MobX with **TanStack Query** for server/cache concerns

---

**Navigation:** [← Previous: Zustand](state-management-zustand.md) | [Next: TanStack Query →](state-management-react-query.md)
