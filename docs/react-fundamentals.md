# React Fundamentals for React Native

## Table of Contents
- [Functional vs Class Components](#functional-vs-class-components)
- [useState Hook](#usestate-hook)
- [useEffect Hook](#useeffect-hook)
- [useCallback Hook](#usecallback-hook)
- [useMemo Hook](#usememo-hook)
- [useRef Hook](#useref-hook)
- [Custom Hooks](#custom-hooks)
- [Reconciliation](#reconciliation)
- [Keys in Lists](#keys-in-lists)
- [Controlled vs Uncontrolled Components](#controlled-vs-uncontrolled-components)
- [React.memo](#reactmemo)
- [Interview Questions & Answers](#interview-questions--answers)

## Functional vs Class Components

**Simple Explanation:**

React components can be written as **functions** (modern approach) or **classes** (legacy approach). Function components with hooks are the standard in React Native 0.73+ — class components are legacy and should not be used in new code.

**Real-World Analogy:**

- **Class component** = A traditional employee with a formal job description, HR file, and set procedures (this.state, lifecycle methods, this binding).
- **Function component** = A freelancer with a simple contract — they show up, do the work (return JSX), and use tools (hooks) as needed. Simpler and more flexible.

```typescript
// ❌ Class component (legacy — avoid in new code)
import React, { Component } from 'react';
import { View, Text, Pressable } from 'react-native';

interface CounterProps {
  initialCount?: number;
}

interface CounterState {
  count: number;
}

class CounterClass extends Component<CounterProps, CounterState> {
  constructor(props: CounterProps) {
    super(props);
    this.state = { count: props.initialCount ?? 0 };
    this.increment = this.increment.bind(this); // Must bind methods!
  }

  increment(): void {
    this.setState((prev) => ({ count: prev.count + 1 }));
  }

  render() {
    return (
      <View>
        <Text>{this.state.count}</Text>
        <Pressable onPress={this.increment}>
          <Text>+</Text>
        </Pressable>
      </View>
    );
  }
}

// ✅ Function component (modern — use this)
import React, { useState, useCallback } from 'react';
import { View, Text, Pressable, StyleSheet } from 'react-native';

interface CounterProps {
  initialCount?: number;
}

function CounterFunction({ initialCount = 0 }: CounterProps): React.JSX.Element {
  const [count, setCount] = useState(initialCount);

  const increment = useCallback(() => {
    setCount((prev) => prev + 1);
  }, []);

  return (
    <View style={styles.container}>
      <Text style={styles.count}>{count}</Text>
      <Pressable style={styles.button} onPress={increment}>
        <Text style={styles.buttonText}>+</Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { alignItems: 'center', padding: 16 },
  count: { fontSize: 32, marginBottom: 12 },
  button: { backgroundColor: '#007AFF', padding: 12, borderRadius: 8 },
  buttonText: { color: '#FFF', fontSize: 18 },
});
```

**Comparison:**

| Feature | Class Component | Function Component |
|---------|----------------|-------------------|
| State | `this.state` / `this.setState` | `useState` hook |
| Side effects | lifecycle methods | `useEffect` hook |
| Memoization | N/A (use PureComponent) | `useMemo`, `useCallback`, `React.memo` |
| Context | `static contextType` | `useContext` hook |
| Refs | `createRef` / callback refs | `useRef` hook |
| Code size | Verbose (boilerplate) | Concise |
| Testing | More setup needed | Easier to test |
| Fast Refresh | Full reload on edit | Hot state preserved |

## useState Hook

**Simple Explanation:**

`useState` gives a function component the ability to hold and update state — data that can change over time and triggers a re-render when updated.

**Real-World Analogy:**

`useState` is like a whiteboard in a meeting room. You write a number on it (initial state), and whenever someone erases and writes a new number (setState), everyone in the room (the UI) sees the update immediately.

```typescript
import React, { useState } from 'react';
import { View, Text, TextInput, Pressable, StyleSheet } from 'react-native';

interface FormState {
  email: string;
  password: string;
}

export function LoginForm(): React.JSX.Element {
  // Simple state — a single primitive value
  const [isLoading, setIsLoading] = useState(false);

  // Object state — group related values
  const [form, setForm] = useState<FormState>({ email: '', password: '' });

  // Boolean toggle
  const [showPassword, setShowPassword] = useState(false);

  const handleSubmit = async (): Promise<void> => {
    setIsLoading(true);
    try {
      await loginApi(form.email, form.password);
    } finally {
      setIsLoading(false);
    }
  };

  return (
    <View style={styles.container}>
      <TextInput
        style={styles.input}
        placeholder="Email"
        value={form.email}
        onChangeText={(email) => setForm((prev) => ({ ...prev, email }))}
        keyboardType="email-address"
        autoCapitalize="none"
      />
      <TextInput
        style={styles.input}
        placeholder="Password"
        value={form.password}
        onChangeText={(password) => setForm((prev) => ({ ...prev, password }))}
        secureTextEntry={!showPassword}
      />
      <Pressable onPress={() => setShowPassword((prev) => !prev)}>
        <Text>{showPassword ? 'Hide' : 'Show'} Password</Text>
      </Pressable>
      <Pressable
        style={[styles.button, isLoading && styles.buttonDisabled]}
        onPress={handleSubmit}
        disabled={isLoading}
      >
        <Text style={styles.buttonText}>
          {isLoading ? 'Loading...' : 'Login'}
        </Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { padding: 24 },
  input: { borderWidth: 1, borderColor: '#CCC', padding: 12, marginBottom: 12, borderRadius: 8 },
  button: { backgroundColor: '#007AFF', padding: 16, borderRadius: 8, alignItems: 'center' },
  buttonDisabled: { opacity: 0.5 },
  buttonText: { color: '#FFF', fontSize: 16, fontWeight: '600' },
});
```

**useState Rules:**
1. Never mutate state directly — always use the setter function
2. State updates are batched — multiple setStates in one event handler batch into one re-render
3. Use functional updates (`setCount(prev => prev + 1)`) when new state depends on old state
4. Initial state can be a function for expensive computations: `useState(() => computeExpensive())`

## useEffect Hook

**Simple Explanation:**

`useEffect` lets you perform side effects in function components — data fetching, subscriptions, timers, and manual DOM/native manipulations. It runs after render and can clean up when the component unmounts or before re-running.

**Real-World Analogy:**

`useEffect` is like a room service request at a hotel. After you check in (component mounts), you request services (fetch data, start timer). When you check out (unmount), housekeeping cleans up (cleanup function). If you extend your stay with changes (dependency update), services adjust accordingly.

```typescript
import React, { useState, useEffect, useRef } from 'react';
import { View, Text, ActivityIndicator, AppState, AppStateStatus } from 'react-native';

interface WeatherData {
  temperature: number;
  condition: string;
  city: string;
}

export function WeatherScreen({ city }: { city: string }): React.JSX.Element {
  const [weather, setWeather] = useState<WeatherData | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);
  const abortControllerRef = useRef<AbortController | null>(null);

  // Effect with dependency — re-runs when city changes
  useEffect(() => {
    // Cancel any in-flight request from previous render
    abortControllerRef.current?.abort();
    abortControllerRef.current = new AbortController();

    async function fetchWeather(): Promise<void> {
      setLoading(true);
      setError(null);

      try {
        const response = await fetch(
          `https://api.example.com/weather?city=${encodeURIComponent(city)}`,
          { signal: abortControllerRef.current!.signal },
        );

        if (!response.ok) throw new Error(`HTTP ${response.status}`);

        const data: WeatherData = await response.json();
        setWeather(data);
      } catch (err) {
        if ((err as Error).name !== 'AbortError') {
          setError((err as Error).message);
        }
      } finally {
        setLoading(false);
      }
    }

    fetchWeather();

    // Cleanup: abort fetch if city changes or component unmounts
    return () => {
      abortControllerRef.current?.abort();
    };
  }, [city]); // Re-fetch when city prop changes

  // Effect with empty deps — runs once on mount (like componentDidMount)
  useEffect(() => {
    const subscription = AppState.addEventListener('change', (state: AppStateStatus) => {
      if (state === 'active') {
        // Refresh weather when app returns to foreground
        // (trigger re-fetch by updating a refresh key, etc.)
      }
    });

    return () => subscription.remove(); // Cleanup on unmount
  }, []);

  if (loading) return <ActivityIndicator size="large" />;
  if (error) return <Text>Error: {error}</Text>;
  if (!weather) return <Text>No data</Text>;

  return (
    <View>
      <Text>{weather.city}: {weather.temperature}°C</Text>
      <Text>{weather.condition}</Text>
    </View>
  );
}
```

**useEffect Patterns:**

| Pattern | Dependency Array | Behavior |
|---------|-----------------|----------|
| Run once on mount | `[]` | Setup + cleanup on unmount |
| Run on every render | (none) | Rarely needed, usually a bug |
| Run when deps change | `[dep1, dep2]` | Re-run when dependencies change |
| Cleanup only | return function | Cancel timers, subscriptions, requests |

## useCallback Hook

**Simple Explanation:**

`useCallback` memoizes a function reference so it stays the same between re-renders unless its dependencies change. This prevents unnecessary re-renders of child components that receive the function as a prop.

**Real-World Analogy:**

`useCallback` is like saving a phone number in your contacts. Instead of writing the number on a new sticky note every day (new function reference each render), you save it once and reuse the same contact entry until the number actually changes.

```typescript
import React, { useState, useCallback } from 'react';
import { FlatList, Pressable, Text, View, StyleSheet, ListRenderItem } from 'react-native';

interface Item {
  id: string;
  title: string;
}

// Child component wrapped in React.memo — only re-renders when props change
const ListItem = React.memo(function ListItem({
  item,
  onPress,
  isSelected,
}: {
  item: Item;
  onPress: (id: string) => void;
  isSelected: boolean;
}) {
  console.log(`Rendering item: ${item.id}`);

  return (
    <Pressable
      style={[styles.item, isSelected && styles.selectedItem]}
      onPress={() => onPress(item.id)}
    >
      <Text>{item.title}</Text>
    </Pressable>
  );
});

export function ItemList({ items }: { items: Item[] }): React.JSX.Element {
  const [selectedId, setSelectedId] = useState<string | null>(null);

  // ❌ Without useCallback — new function every render → all ListItems re-render
  // const handlePress = (id: string) => setSelectedId(id);

  // ✅ With useCallback — same function reference → ListItems skip re-render
  const handlePress = useCallback((id: string) => {
    setSelectedId(id);
  }, []); // setSelectedId is stable, so empty deps is fine

  const renderItem: ListRenderItem<Item> = useCallback(
    ({ item }) => (
      <ListItem
        item={item}
        onPress={handlePress}
        isSelected={item.id === selectedId}
      />
    ),
    [handlePress, selectedId],
  );

  const keyExtractor = useCallback((item: Item) => item.id, []);

  return (
    <FlatList
      data={items}
      renderItem={renderItem}
      keyExtractor={keyExtractor}
      extraData={selectedId}
    />
  );
}

const styles = StyleSheet.create({
  item: { padding: 16, borderBottomWidth: 1, borderBottomColor: '#EEE' },
  selectedItem: { backgroundColor: '#E3F2FD' },
});
```

**When to Use useCallback:**
- Passing callbacks to memoized child components (`React.memo`)
- Passing callbacks to `FlatList` (`renderItem`, `keyExtractor`)
- Dependencies of other hooks (`useEffect`, `useMemo`)

**When NOT to Use useCallback:**
- Functions not passed as props to memoized children
- Simple event handlers in leaf components with no performance issues
- Premature optimization — measure first with React DevTools Profiler

## useMemo Hook

**Simple Explanation:**

`useMemo` memoizes a computed value so it's only recalculated when its dependencies change. It caches the result of an expensive computation between renders.

**Real-World Analogy:**

`useMemo` is like a calculator that remembers the last calculation. If you ask "what's 245 × 387?" again with the same numbers, it gives you the cached answer instantly instead of recalculating.

```typescript
import React, { useState, useMemo } from 'react';
import { View, Text, TextInput, FlatList, StyleSheet } from 'react-native';

interface Product {
  id: string;
  name: string;
  price: number;
  category: string;
}

export function ProductCatalog({ products }: { products: Product[] }): React.JSX.Element {
  const [searchQuery, setSearchQuery] = useState('');
  const [sortBy, setSortBy] = useState<'name' | 'price'>('name');
  const [categoryFilter, setCategoryFilter] = useState<string | null>(null);

  // useMemo — only recalculates when products, searchQuery, sortBy, or categoryFilter change
  const filteredProducts = useMemo(() => {
    console.log('Filtering products...'); // You'll see this only when deps change

    let result = products;

    if (searchQuery) {
      const query = searchQuery.toLowerCase();
      result = result.filter((p) => p.name.toLowerCase().includes(query));
    }

    if (categoryFilter) {
      result = result.filter((p) => p.category === categoryFilter);
    }

    return result.sort((a, b) =>
      sortBy === 'name'
        ? a.name.localeCompare(b.name)
        : a.price - b.price,
    );
  }, [products, searchQuery, sortBy, categoryFilter]);

  // Derived value — categories extracted from products
  const categories = useMemo(
    () => [...new Set(products.map((p) => p.category))],
    [products],
  );

  // Statistics — expensive aggregation cached
  const stats = useMemo(
    () => ({
      total: filteredProducts.length,
      avgPrice: filteredProducts.reduce((sum, p) => sum + p.price, 0) /
        (filteredProducts.length || 1),
      categories: categories.length,
    }),
    [filteredProducts, categories],
  );

  return (
    <View style={styles.container}>
      <TextInput
        style={styles.search}
        placeholder="Search products..."
        value={searchQuery}
        onChangeText={setSearchQuery}
      />
      <Text>{stats.total} products | Avg: ${stats.avgPrice.toFixed(2)}</Text>
      <FlatList
        data={filteredProducts}
        keyExtractor={(item) => item.id}
        renderItem={({ item }) => (
          <View style={styles.row}>
            <Text>{item.name}</Text>
            <Text>${item.price.toFixed(2)}</Text>
          </View>
        )}
      />
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 16 },
  search: { borderWidth: 1, borderColor: '#CCC', padding: 12, borderRadius: 8, marginBottom: 12 },
  row: { flexDirection: 'row', justifyContent: 'space-between', padding: 12 },
});
```

**useCallback vs useMemo:**

| Hook | Caches | Returns |
|------|--------|---------|
| `useCallback` | A function | The function itself |
| `useMemo` | A computed value | The computed result |

```typescript
// These are equivalent:
const fn = useCallback(() => doSomething(a, b), [a, b]);
const fn = useMemo(() => () => doSomething(a, b), [a, b]);
```

## useRef Hook

**Simple Explanation:**

`useRef` creates a mutable container that persists across renders without causing re-renders when its value changes. It's used for accessing DOM/native elements, storing mutable values, and keeping references to timers/subscriptions.

**Real-World Analogy:**

`useRef` is like a locker at a gym. You put things in it (`.current`), they stay there between visits (renders), and opening the locker doesn't trigger an alarm (re-render). State is like a display board — changing it notifies everyone.

```typescript
import React, { useRef, useEffect, useState } from 'react';
import {
  View,
  TextInput,
  Text,
  Pressable,
  ScrollView,
  StyleSheet,
  TextInput as TextInputType,
} from 'react-native';

export function RefDemoScreen(): React.JSX.Element {
  // Ref for accessing a native TextInput element
  const inputRef = useRef<TextInputType>(null);

  // Ref for storing mutable value without re-render
  const renderCount = useRef(0);
  const previousValue = useRef('');

  // Ref for timer ID
  const timerRef = useRef<ReturnType<typeof setInterval> | null>(null);

  const [text, setText] = useState('');

  // Increment render count without causing re-render
  renderCount.current += 1;

  useEffect(() => {
    previousValue.current = text;
  }); // No deps — runs every render, stores previous value

  const focusInput = (): void => {
    // Directly call native method on the TextInput
    inputRef.current?.focus();
  };

  const startTimer = (): void => {
    timerRef.current = setInterval(() => {
      console.log('Timer tick — render count:', renderCount.current);
    }, 1000);
  };

  const stopTimer = (): void => {
    if (timerRef.current) {
      clearInterval(timerRef.current);
      timerRef.current = null;
    }
  };

  useEffect(() => {
    return () => {
      if (timerRef.current) clearInterval(timerRef.current);
    };
  }, []);

  return (
    <View style={styles.container}>
      <Text>Renders: {renderCount.current}</Text>
      <Text>Previous value: {previousValue.current}</Text>

      <TextInput
        ref={inputRef}
        style={styles.input}
        value={text}
        onChangeText={setText}
        placeholder="Type something..."
      />

      <Pressable style={styles.button} onPress={focusInput}>
        <Text>Focus Input</Text>
      </Pressable>
      <Pressable style={styles.button} onPress={startTimer}>
        <Text>Start Timer</Text>
      </Pressable>
      <Pressable style={styles.button} onPress={stopTimer}>
        <Text>Stop Timer</Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 24 },
  input: { borderWidth: 1, borderColor: '#CCC', padding: 12, borderRadius: 8, marginVertical: 12 },
  button: { backgroundColor: '#007AFF', padding: 12, borderRadius: 8, marginVertical: 4, alignItems: 'center' },
});
```

**Common useRef Use Cases in React Native:**
- Focus management: `inputRef.current?.focus()`
- Scroll to position: `scrollRef.current?.scrollTo({ y: 0 })`
- Measuring layouts: store dimensions without re-render
- Storing timer/interval IDs for cleanup
- Tracking previous prop/state values
- Preventing stale closures in callbacks

## Custom Hooks

**Simple Explanation:**

Custom hooks are reusable functions that encapsulate stateful logic using built-in hooks. They let you extract component logic into testable, shareable units following the "use" naming convention.

**Real-World Analogy:**

Custom hooks are like recipe cards. Instead of explaining the full cooking process every time you make pasta (writing the same useState + useEffect in every component), you write the recipe once (`usePasta()`) and follow it whenever needed.

```typescript
import { useState, useEffect, useCallback, useRef } from 'react';
import { AppState, AppStateStatus } from 'react-native';

// Custom hook: useDebounce — delays updating a value
function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}

// Custom hook: useAsync — manages async operation state
interface AsyncState<T> {
  data: T | null;
  loading: boolean;
  error: Error | null;
}

function useAsync<T>(
  asyncFunction: () => Promise<T>,
  deps: React.DependencyList = [],
): AsyncState<T> & { refetch: () => void } {
  const [state, setState] = useState<AsyncState<T>>({
    data: null,
    loading: true,
    error: null,
  });

  const execute = useCallback(async () => {
    setState({ data: null, loading: true, error: null });
    try {
      const data = await asyncFunction();
      setState({ data, loading: false, error: null });
    } catch (error) {
      setState({ data: null, loading: false, error: error as Error });
    }
  }, deps);

  useEffect(() => {
    execute();
  }, [execute]);

  return { ...state, refetch: execute };
}

// Custom hook: useAppState — track foreground/background
function useAppState(): AppStateStatus {
  const [appState, setAppState] = useState<AppStateStatus>(AppState.currentState);

  useEffect(() => {
    const subscription = AppState.addEventListener('change', setAppState);
    return () => subscription.remove();
  }, []);

  return appState;
}

// Custom hook: usePrevious — track previous value
function usePrevious<T>(value: T): T | undefined {
  const ref = useRef<T>();
  useEffect(() => {
    ref.current = value;
  });
  return ref.current;
}

// Custom hook: useToggle — boolean state with helpers
function useToggle(initial = false) {
  const [value, setValue] = useState(initial);
  const toggle = useCallback(() => setValue((v) => !v), []);
  const setTrue = useCallback(() => setValue(true), []);
  const setFalse = useCallback(() => setValue(false), []);
  return { value, toggle, setTrue, setFalse, setValue } as const;
}

// Usage in a screen component
function SearchScreen(): React.JSX.Element {
  const [query, setQuery] = useState('');
  const debouncedQuery = useDebounce(query, 300);
  const appState = useAppState();
  const { value: isFilterOpen, toggle: toggleFilter } = useToggle();

  const { data: results, loading, error, refetch } = useAsync(
    () => searchApi(debouncedQuery),
    [debouncedQuery],
  );

  useEffect(() => {
    if (appState === 'active') refetch();
  }, [appState, refetch]);

  return (/* ... */);
}
```

**Custom Hook Rules:**
1. Name must start with "use" (e.g., `useAuth`, `useFetch`)
2. Can call other hooks inside
3. Extract logic, not effects — each hook should have a clear purpose
4. Return values and functions the component needs
5. Must be called at the top level (not inside conditions or loops)

## Reconciliation

**Simple Explanation:**

**Reconciliation** is React's process of comparing the new element tree with the previous one (diffing) and determining the minimum set of changes needed to update the UI. React uses a heuristic O(n) diffing algorithm based on two assumptions: elements of different types produce different trees, and keys identify stable elements across renders.

**Real-World Analogy:**

Reconciliation is like a smart home system. Instead of rebuilding the entire house when you change one light bulb (full re-render), it identifies exactly which bulb changed and replaces only that one (targeted update).

```typescript
// React's diffing rules:

// Rule 1: Different element types → tear down old tree, build new one
// Before: <Header />
// After:  <Footer />
// Result: Header unmounted, Footer mounted (state lost!)

// Rule 2: Same element type → update props in place
// Before: <Text style={{ color: 'red' }}>Hello</Text>
// After:  <Text style={{ color: 'blue' }}>Hello</Text>
// Result: Only style.color updated, no unmount/remount

// Rule 3: Keys identify stable elements in lists
// Before: [<Item key="a" />, <Item key="b" />]
// After:  [<Item key="b" />, <Item key="a" />]
// Result: React moves existing components instead of recreating
```

**Optimizing Reconciliation:**

```typescript
import React, { useState, useCallback } from 'react';
import { View, Text, FlatList, Pressable, StyleSheet } from 'react-native';

interface Todo {
  id: string;
  text: string;
  done: boolean;
}

// ❌ Bad: Inline component definition causes unmount/remount every render
function BadTodoList({ todos }: { todos: Todo[] }): React.JSX.Element {
  return (
    <FlatList
      data={todos}
      renderItem={({ item }) => {
        // This function component is recreated every render!
        const TodoRow = () => (
          <View><Text>{item.text}</Text></View>
        );
        return <TodoRow />;
      }}
      keyExtractor={(item) => item.id}
    />
  );
}

// ✅ Good: Stable component reference outside render
const TodoRow = React.memo(function TodoRow({
  item,
  onToggle,
}: {
  item: Todo;
  onToggle: (id: string) => void;
}) {
  return (
    <Pressable style={styles.row} onPress={() => onToggle(item.id)}>
      <Text style={item.done ? styles.done : undefined}>{item.text}</Text>
    </Pressable>
  );
});

function GoodTodoList({ todos }: { todos: Todo[] }): React.JSX.Element {
  const [items, setItems] = useState(todos);

  const handleToggle = useCallback((id: string) => {
    setItems((prev) =>
      prev.map((t) => (t.id === id ? { ...t, done: !t.done } : t)),
    );
  }, []);

  const renderItem = useCallback(
    ({ item }: { item: Todo }) => (
      <TodoRow item={item} onToggle={handleToggle} />
    ),
    [handleToggle],
  );

  return (
    <FlatList
      data={items}
      renderItem={renderItem}
      keyExtractor={(item) => item.id}
    />
  );
}

const styles = StyleSheet.create({
  row: { padding: 16, borderBottomWidth: 1, borderBottomColor: '#EEE' },
  done: { textDecorationLine: 'line-through', color: '#999' },
});
```

## Keys in Lists

**Simple Explanation:**

**Keys** help React identify which items in a list have changed, been added, or been removed. Keys should be stable, unique among siblings, and ideally come from your data (like an `id` field).

**Real-World Analogy:**

Keys are like name tags at a conference. When attendees swap seats (reorder), name tags let the organizer know who moved where instead of treating everyone as new arrivals.

```typescript
import React from 'react';
import { FlatList, View, Text, StyleSheet, ListRenderItem } from 'react-native';

interface Message {
  id: string;
  text: string;
  sender: string;
  timestamp: number;
}

// ✅ Correct: Stable, unique ID from data
function MessageList({ messages }: { messages: Message[] }): React.JSX.Element {
  const renderItem: ListRenderItem<Message> = ({ item }) => (
    <View style={styles.message}>
      <Text style={styles.sender}>{item.sender}</Text>
      <Text>{item.text}</Text>
    </View>
  );

  return (
    <FlatList
      data={messages}
      renderItem={renderItem}
      keyExtractor={(item) => item.id} // ✅ Use stable ID
    />
  );
}

// ❌ Wrong: Using index as key
function BadList({ items }: { items: string[] }): React.JSX.Element {
  return (
    <FlatList
      data={items}
      renderItem={({ item }) => <Text>{item}</Text>}
      keyExtractor={(_, index) => index.toString()} // ❌ Index keys cause bugs on reorder/delete
    />
  );
}
```

**Why Index Keys Are Bad:**

```typescript
// Initial list: [{ id: 'a', text: 'A' }, { id: 'b', text: 'B' }, { id: 'c', text: 'C' }]
// Keys: [0, 1, 2]

// Delete item 'a':
// New list: [{ id: 'b', text: 'B' }, { id: 'c', text: 'C' }]
// With index keys: [0, 1]
// React thinks: key 0 changed from 'A' to 'B' (updates in place — wrong!)
// React thinks: key 1 changed from 'B' to 'C' (updates in place — wrong!)
// React thinks: key 2 was removed ('C' unmounted — wrong!)

// With id keys: ['b', 'c']
// React thinks: key 'a' removed, keys 'b' and 'c' unchanged (correct!)
```

**Key Best Practices:**
- Use stable, unique IDs from your data source
- Never use `Math.random()` for keys (new key every render = full remount)
- Index keys are acceptable ONLY for static lists that never reorder
- FlatList's `keyExtractor` prop is the React Native way to assign keys

## Controlled vs Uncontrolled Components

**Simple Explanation:**

**Controlled components** have their value managed by React state — React is the "single source of truth." **Uncontrolled components** manage their own internal state — you read values via refs when needed.

**Real-World Analogy:**

- **Controlled** = A remote-controlled car. You (React state) decide exactly where it goes via the remote (onChangeText/setState).
- **Uncontrolled** = A self-driving car. It manages its own route, and you check the GPS (ref) when you need to know where it is.

```typescript
import React, { useState, useRef } from 'react';
import { View, TextInput, Text, Pressable, StyleSheet, TextInput as TextInputType } from 'react-native';

// ✅ Controlled — React state is the source of truth
function ControlledForm(): React.JSX.Element {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [errors, setErrors] = useState<Record<string, string>>({});

  const validate = (): boolean => {
    const newErrors: Record<string, string> = {};
    if (!email.includes('@')) newErrors.email = 'Invalid email';
    if (password.length < 8) newErrors.password = 'Min 8 characters';
    setErrors(newErrors);
    return Object.keys(newErrors).length === 0;
  };

  const handleSubmit = (): void => {
    if (validate()) {
      loginApi({ email, password });
    }
  };

  return (
    <View style={styles.form}>
      <TextInput
        style={[styles.input, errors.email && styles.inputError]}
        value={email}                          // Value from state
        onChangeText={setEmail}                  // State updated on every keystroke
        placeholder="Email"
        keyboardType="email-address"
      />
      {errors.email && <Text style={styles.error}>{errors.email}</Text>}

      <TextInput
        style={[styles.input, errors.password && styles.inputError]}
        value={password}
        onChangeText={setPassword}
        placeholder="Password"
        secureTextEntry
      />
      {errors.password && <Text style={styles.error}>{errors.password}</Text>}

      <Pressable style={styles.button} onPress={handleSubmit}>
        <Text style={styles.buttonText}>Login</Text>
      </Pressable>
    </View>
  );
}

// Uncontrolled — ref reads value when needed
function UncontrolledForm(): React.JSX.Element {
  const emailRef = useRef<TextInputType>(null);
  const passwordRef = useRef<TextInputType>(null);

  const handleSubmit = (): void => {
    // Read values only on submit — no re-render on every keystroke
    const email = emailRef.current?.props.defaultValue ?? '';
    const password = passwordRef.current?.props.defaultValue ?? '';
    loginApi({ email, password });
  };

  return (
    <View style={styles.form}>
      <TextInput
        ref={emailRef}
        style={styles.input}
        defaultValue=""                          // Initial value only
        placeholder="Email"
      />
      <TextInput
        ref={passwordRef}
        style={styles.input}
        defaultValue=""
        placeholder="Password"
        secureTextEntry
      />
      <Pressable style={styles.button} onPress={handleSubmit}>
        <Text style={styles.buttonText}>Login</Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  form: { padding: 24 },
  input: { borderWidth: 1, borderColor: '#CCC', padding: 12, borderRadius: 8, marginBottom: 8 },
  inputError: { borderColor: '#FF3B30' },
  error: { color: '#FF3B30', fontSize: 12, marginBottom: 8 },
  button: { backgroundColor: '#007AFF', padding: 16, borderRadius: 8, alignItems: 'center', marginTop: 8 },
  buttonText: { color: '#FFF', fontSize: 16, fontWeight: '600' },
});
```

**When to Use Each:**

| Use Case | Controlled | Uncontrolled |
|----------|-----------|-------------|
| Form validation on every keystroke | ✅ | ❌ |
| Conditional rendering based on input | ✅ | ❌ |
| Simple forms submitted at once | Either | ✅ |
| Performance-critical inputs | ❌ | ✅ |
| React Native default recommendation | ✅ | Rare |

In React Native, **controlled components are the standard** because React state drives the UI. Uncontrolled patterns are rare except for performance-critical scenarios.

## React.memo

**Simple Explanation:**

`React.memo` is a higher-order component that memoizes a function component. It skips re-rendering if props haven't changed (shallow comparison). Think of it as a component-level cache.

**Real-World Analogy:**

`React.memo` is like a security guard at a building entrance who checks IDs. If the person (component) has the same ID (props) as last time, they're waved through without a full inspection (re-render). New ID? Full inspection required.

```typescript
import React, { useState, useCallback } from 'react';
import { View, Text, Pressable, FlatList, StyleSheet } from 'react-native';

interface ExpensiveRowProps {
  id: string;
  title: string;
  subtitle: string;
  isActive: boolean;
  onPress: (id: string) => void;
}

// Without React.memo — re-renders every time parent re-renders
function ExpensiveRowUnmemoized({ id, title, subtitle, isActive, onPress }: ExpensiveRowProps) {
  console.log(`Rendering row: ${id}`);
  return (
    <Pressable
      style={[styles.row, isActive && styles.activeRow]}
      onPress={() => onPress(id)}
    >
      <Text style={styles.title}>{title}</Text>
      <Text style={styles.subtitle}>{subtitle}</Text>
    </Pressable>
  );
}

// With React.memo — skips re-render if props are shallowly equal
const ExpensiveRow = React.memo(function ExpensiveRow({
  id,
  title,
  subtitle,
  isActive,
  onPress,
}: ExpensiveRowProps) {
  console.log(`Rendering row: ${id}`);
  return (
    <Pressable
      style={[styles.row, isActive && styles.activeRow]}
      onPress={() => onPress(id)}
    >
      <Text style={styles.title}>{title}</Text>
      <Text style={styles.subtitle}>{subtitle}</Text>
    </Pressable>
  );
});

// Custom comparison function for deep or selective comparison
const ExpensiveRowCustom = React.memo(
  ExpensiveRow,
  (prevProps, nextProps) => {
    // Return true if props are equal (skip re-render)
    return (
      prevProps.id === nextProps.id &&
      prevProps.title === nextProps.title &&
      prevProps.isActive === nextProps.isActive
      // Intentionally skip subtitle comparison if it rarely changes
    );
  },
);

function ParentList(): React.JSX.Element {
  const [items] = useState([
    { id: '1', title: 'Item 1', subtitle: 'Description 1' },
    { id: '2', title: 'Item 2', subtitle: 'Description 2' },
    { id: '3', title: 'Item 3', subtitle: 'Description 3' },
  ]);
  const [activeId, setActiveId] = useState<string | null>(null);
  const [unrelatedCounter, setUnrelatedCounter] = useState(0);

  // Must use useCallback so onPress reference stays stable
  const handlePress = useCallback((id: string) => {
    setActiveId(id);
  }, []);

  return (
    <View style={styles.container}>
      {/* This counter causes parent re-render */}
      <Pressable onPress={() => setUnrelatedCounter((c) => c + 1)}>
        <Text>Counter: {unrelatedCounter}</Text>
      </Pressable>

      <FlatList
        data={items}
        keyExtractor={(item) => item.id}
        renderItem={({ item }) => (
          <ExpensiveRow
            id={item.id}
            title={item.title}
            subtitle={item.subtitle}
            isActive={item.id === activeId}
            onPress={handlePress}
          />
        )}
        extraData={activeId}
      />
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1 },
  row: { padding: 16, borderBottomWidth: 1, borderBottomColor: '#EEE' },
  activeRow: { backgroundColor: '#E3F2FD' },
  title: { fontSize: 16, fontWeight: '600' },
  subtitle: { fontSize: 14, color: '#666', marginTop: 4 },
});
```

**React.memo Checklist:**
- Wrap components that render often with the same props
- Always pair with `useCallback` for function props
- Always pair with `useMemo` for object/array props
- Use React DevTools Profiler to verify it helps before adding
- Don't memo everything — it has overhead (comparison cost)

## Interview Questions & Answers

### Q1: Compare functional and class components. Which should you use?

**Answer:**

**Function components** with hooks are the standard in modern React Native (0.73+). Class components are legacy and should not be used in new code.

**Function Component Advantages:**
- Concise syntax — less boilerplate
- No `this` binding issues
- Better TypeScript inference
- Compatible with Fast Refresh (preserves state on edit)
- Easier to test and compose
- Hooks enable better logic reuse (custom hooks)
- Smaller bundle size

**Class Component Legacy Features:**
- Error boundaries (still require classes — `componentDidCatch`)
- Legacy codebase maintenance

**Migration Mapping:**

| Class | Hook Equivalent |
|-------|----------------|
| `this.state` | `useState` |
| `this.setState` | `useState` setter |
| `componentDidMount` | `useEffect(() => {}, [])` |
| `componentDidUpdate` | `useEffect(() => {}, [deps])` |
| `componentWillUnmount` | `useEffect` cleanup return |
| `shouldComponentUpdate` | `React.memo` |
| `this.myRef` | `useRef` |
| `static contextType` | `useContext` |

**Interview Answer:** "Always use function components with hooks. The only exception is error boundaries, which still require class components. If maintaining legacy code, know the mapping but write new code as functions."

### Q2: Explain useState. What are common pitfalls?

**Answer:**

`useState` returns a stateful value and a function to update it. Calling the setter triggers a re-render with the new value.

**Key Behaviors:**
1. **Initial state** is only used on first render (lazy initialization with function form for expensive setup)
2. **Updates are batched** — multiple setStates in one event handler produce one re-render
3. **Updates are asynchronous** — don't read state immediately after setting it
4. **State is immutable** — never mutate directly, always create new objects/arrays

**Common Pitfalls:**

```typescript
// ❌ Pitfall 1: Mutating state directly
const [items, setItems] = useState<Item[]>([]);
items.push(newItem); // Mutates! React won't detect change
setItems(items);     // Same reference — no re-render!

// ✅ Fix: Create new array
setItems([...items, newItem]);

// ❌ Pitfall 2: Stale state in closures
setCount(count + 1); // If called rapidly, may use stale count

// ✅ Fix: Functional update
setCount(prev => prev + 1);

// ❌ Pitfall 3: Setting state from current state without functional form
setItems(items.filter(i => i.id !== id)); // Stale if batched

// ✅ Fix: Functional update
setItems(prev => prev.filter(i => i.id !== id));
```

### Q3: Explain useEffect and its dependency array.

**Answer:**

`useEffect` runs side effects after render. The dependency array controls when it re-runs:

**Three Forms:**
```typescript
useEffect(() => { /* effect */ });           // Every render (avoid!)
useEffect(() => { /* effect */ }, []);       // Mount only
useEffect(() => { /* effect */ }, [dep]);    // When dep changes
```

**Cleanup Function:**
Return a function from useEffect to clean up before the next effect run or on unmount. Essential for:
- Cancelling fetch requests (AbortController)
- Clearing timers (clearInterval, clearTimeout)
- Removing event listeners
- Closing WebSocket connections

**Common Mistakes:**
1. Missing dependencies (eslint-plugin-react-hooks catches these)
2. Not cleaning up subscriptions (memory leaks)
3. Infinite loops (effect sets state → re-render → effect runs again)
4. Fetching without abort on unmount (state update on unmounted component)

**React Native Specific:**
- Use `AppState.addEventListener` in useEffect with cleanup
- Use `InteractionManager.runAfterInteractions` for deferred work
- Always abort fetch requests in cleanup

### Q4: When should you use useCallback and useMemo?

**Answer:**

Both hooks cache values between renders, but serve different purposes:

**useCallback** caches a **function reference**:
- When passing callbacks to `React.memo` wrapped children
- When the function is a dependency of `useEffect` or `useMemo`
- When passing to `FlatList` renderItem/keyExtractor

**useMemo** caches a **computed value**:
- Expensive calculations (filtering, sorting large arrays)
- Derived data that shouldn't recalculate every render
- Creating stable object references for memoized children

**When NOT to use them:**
- Default case — don't optimize prematurely
- Simple components that render quickly anyway
- Functions not passed as props
- When the cost of memoization exceeds the cost of recalculation

**Rule of Thumb:** Profile first with React DevTools. Add memoization only when you measure a performance problem. In React Native, the most impactful optimizations are usually `FlatList` configuration, `React.memo` on list items, and avoiding anonymous functions in `renderItem`.

### Q5: What is useRef and how is it different from useState?

**Answer:**

| Feature | useState | useRef |
|---------|----------|--------|
| Triggers re-render | Yes | No |
| Value access | Direct variable | `.current` property |
| Use case | UI state | DOM access, mutable values, timers |
| Persistence | Across renders | Across renders |
| Initial value | Used once | Used once |

**useRef Use Cases in React Native:**
1. **Native element access** — focus TextInput, scroll ScrollView
2. **Mutable values** — timer IDs, request counters, previous values
3. **Avoiding stale closures** — store latest callback in ref
4. **Imperative animations** — store Animated.Value references

```typescript
// Storing latest callback to avoid stale closures
function useLatestCallback<T extends (...args: never[]) => unknown>(callback: T): T {
  const ref = useRef(callback);
  ref.current = callback;
  return useCallback((...args: Parameters<T>) => ref.current(...args), []) as T;
}
```

### Q6: What are custom hooks and how do you create them?

**Answer:**

Custom hooks extract reusable stateful logic into functions prefixed with "use". They compose built-in hooks and can be shared across components.

**Benefits:**
- **Reusability** — write once, use in any component
- **Testability** — test logic independently from UI
- **Separation of concerns** — components focus on rendering, hooks on logic
- **Composability** — hooks can call other hooks

**Popular Custom Hooks in React Native:**
- `useFetch` / `useQuery` — data fetching with loading/error states
- `useDebounce` — delay rapid state updates (search inputs)
- `useKeyboard` — keyboard show/hide events and height
- `useAppState` — foreground/background detection
- `usePrevious` — track previous prop/state values
- `useToggle` — boolean state with toggle/set helpers
- `useAsyncStorage` — persistent key-value storage

**Rules of Hooks (apply to custom hooks too):**
1. Only call hooks at the top level
2. Only call hooks from React functions (components or other hooks)
3. Name must start with "use"

### Q7: Explain reconciliation and the diffing algorithm.

**Answer:**

**Reconciliation** is React's algorithm for diffing the new element tree against the previous one to compute the minimum DOM/native view changes.

**Diffing Rules:**
1. **Different types** → destroy old subtree, build new one (unmount + mount)
2. **Same type** → update props, recurse on children
3. **List items with keys** → match by key, move/update/delete as needed

**O(n) Complexity:** React's heuristic assumes cross-level moves are rare. It compares level by level, using keys for list reconciliation. Without keys, React uses index-based matching which is inefficient for reordering.

**Impact on Performance:**
- Changing component type (conditional rendering switching between `<Header />` and `<Footer />`) causes full remount — state is lost
- Inline function components inside render create new types every render — always remount
- Missing or unstable keys cause unnecessary unmount/remount cycles

**Optimization Strategies:**
- Keep component types stable across renders
- Use stable keys from data IDs
- Split frequently-changing state into separate components (isolates re-renders)
- Use `React.memo` to skip subtrees with unchanged props

### Q8: Why are keys important in lists?

**Answer:**

Keys help React identify which list items correspond to which previous items during reconciliation. Without proper keys, React uses index-based matching, which causes bugs when items are added, removed, or reordered.

**Problems with Index Keys:**
1. **Delete from start** — all subsequent items get wrong data
2. **Reorder** — items update in place instead of moving (state preserved on wrong item)
3. **Insert at start** — all items re-render with shifted data

**Key Requirements:**
- **Unique among siblings** — not globally unique
- **Stable** — don't change between renders for the same item
- **From data** — use database IDs, not array indices

```typescript
// ✅ Best: ID from server
keyExtractor={(item) => item.id}

// ⚠️ Acceptable: Composite key when no ID exists
keyExtractor={(item, index) => `${item.category}-${item.name}-${index}`}

// ❌ Bad: Random key — remounts every render
keyExtractor={() => Math.random().toString()}

// ❌ Bad: Index key for dynamic lists
keyExtractor={(_, index) => index.toString()}
```

**FlatList Specific:** Also use `extraData` prop to tell FlatList when to re-render items beyond data reference changes (e.g., selected item state).

### Q9: Compare controlled and uncontrolled components.

**Answer:**

**Controlled components** store input values in React state. Every keystroke calls `onChangeText` → `setState` → re-render → updated value displayed. React is the single source of truth.

**Uncontrolled components** store values internally in the native element. React reads values via refs only when needed (e.g., on form submit).

**Controlled (Recommended for React Native):**
- Enables real-time validation
- Enables conditional UI based on input (character count, password strength)
- Enables programmatic value setting (clear form, auto-fill)
- Predictable data flow (one-way binding)

**Uncontrolled (Rare in RN):**
- Slightly better performance for high-frequency inputs
- Simpler for submit-only forms
- File inputs (not applicable in RN)

**React Native Default:** All TextInput usage in production apps should be controlled (`value` + `onChangeText`). This aligns with React's declarative paradigm and enables proper form validation patterns.

### Q10: What is React.memo and when should you use it?

**Answer:**

`React.memo` is a higher-order component that wraps a function component and prevents re-rendering if props haven't changed (shallow equality check).

**When to Use:**
- List item components in FlatList (high impact)
- Components that receive the same props frequently but parent re-renders often
- Pure display components with no internal state
- Expensive render components (complex layouts, many children)

**When NOT to Use:**
- Components that always receive new props
- Simple, fast-rendering components (memo overhead > render cost)
- Components with internal state that changes frequently
- Root/parent components (they re-render for good reasons)

**Requirements for Effectiveness:**
1. Wrap child with `React.memo`
2. Pass stable function props via `useCallback`
3. Pass stable object/array props via `useMemo`
4. Verify with React DevTools Profiler

```typescript
// The complete memoization pattern for FlatList items:
const ListItem = React.memo(function ListItem({ item, onPress }: Props) {
  return (/* ... */);
});

function List({ data }: { data: Item[] }) {
  const handlePress = useCallback((id: string) => { /* ... */ }, []);
  const renderItem = useCallback(
    ({ item }: { item: Item }) => <ListItem item={item} onPress={handlePress} />,
    [handlePress],
  );
  return <FlatList data={data} renderItem={renderItem} keyExtractor={item => item.id} />;
}
```

**Custom Comparison:** Pass a second argument to `React.memo` for custom prop comparison when shallow equality isn't sufficient (e.g., ignoring certain props, deep comparing specific fields).

---

### Q11: What is a Higher-Order Component (HOC) and is it still relevant?

**Answer:**

A **Higher-Order Component** is a function that takes a component and returns a new component with additional props or behavior — `const Enhanced = withFeature(WrappedComponent)`.

```typescript
function withAuth<P extends object>(
  WrappedComponent: React.ComponentType<P & { userId: string }>,
) {
  return function WithAuthComponent(props: P) {
    const { userId, isLoading } = useAuth();
    if (isLoading) return <ActivityIndicator />;
    if (!userId) return <LoginPrompt />;
    return <WrappedComponent {...props} userId={userId} />;
  };
}

const ProtectedProfile = withAuth(ProfileScreen);
```

**Classic use cases:** authentication guards, analytics tracking, theme injection, error boundaries (before hooks).

**Modern React Native preference:** Custom hooks replace most HOCs:
- `withAuth(Profile)` → `useAuth()` inside `Profile`
- Cleaner TypeScript inference, easier testing, no wrapper component nesting

**When HOCs still appear in interviews:**
- Legacy codebases and Redux `connect()`
- `observer()` from MobX (technically an HOC)
- React Navigation screen wrappers

**Trade-offs:** Wrapper hell (multiple HOCs), obscure props, harder debugging in React DevTools. Prefer hooks unless wrapping third-party class components.

---

## Navigation

**Previous:** [Advanced TypeScript](typescript-advanced.md)

**Next:** [State Management Overview](state-management-overview.md)
