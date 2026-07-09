# State Management: TanStack Query (React Query)

**Navigation:** [← Previous: MobX](state-management-mobx.md) | [Next: State Management Comparison →](state-management-comparison.md)

---

## Table of Contents

1. [Introduction](#introduction)
2. [Server State vs Client State](#server-state-vs-client-state)
3. [Setup and QueryClient](#setup-and-queryclient)
4. [useQuery Deep Dive](#usequery-deep-dive)
5. [useMutation Deep Dive](#usemutation-deep-dive)
6. [Cache Invalidation](#cache-invalidation)
7. [staleTime and gcTime](#staletime-and-gctime)
8. [Optimistic Updates](#optimistic-updates)
9. [React Native Specifics](#react-native-specifics)
10. [Advanced Patterns](#advanced-patterns)
11. [Interview Questions & Answers](#interview-questions--answers)
12. [Key Takeaways](#key-takeaways)

---

## Introduction

**TanStack Query** (formerly React Query) is the industry standard for managing **server state** in React and React Native applications. It handles fetching, caching, synchronization, background updates, and stale data — problems that Redux and Zustand were never designed to solve.

Modern React Native architecture often looks like:

```
TanStack Query (server state) + Zustand/Context (client state)
```

```bash
npm install @tanstack/react-query
# Optional: persistence, devtools
npm install @tanstack/react-query-persist-client @tanstack/query-async-storage-persister
```

---

## Server State vs Client State

| Server State | Client State |
|--------------|--------------|
| Owned by backend | Owned by device |
| Async fetch required | Synchronous |
| Can become stale | Always current locally |
| Shared across users | User-specific UI state |
| Needs cache & invalidation | Needs persistence optionally |

**Don't** store API responses in Redux/Zustand without a sync strategy. TanStack Query treats server data as a **cache** with a lifecycle, not as permanent global state.

---

## Setup and QueryClient

```typescript
import React from 'react';
import { QueryClient, QueryClientProvider, focusManager } from '@tanstack/react-query';
import { AppState, Platform } from 'react-native';
import type { AppStateStatus } from 'react-native';
import { NavigationContainer } from '@react-navigation/native';
import { RootNavigator } from './navigation/RootNavigator';

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 1000 * 60, // 1 minute
      gcTime: 1000 * 60 * 5, // 5 minutes (formerly cacheTime)
      retry: 2,
      refetchOnWindowFocus: true,
    },
  },
});

// React Native: refetch on app foreground (replaces window focus)
function onAppStateChange(status: AppStateStatus) {
  if (Platform.OS !== 'web') {
    focusManager.setFocused(status === 'active');
  }
}

AppState.addEventListener('change', onAppStateChange);

export default function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <NavigationContainer>
        <RootNavigator />
      </NavigationContainer>
    </QueryClientProvider>
  );
}
```

### Query Keys

Query keys uniquely identify cached data. Use arrays with hierarchical structure:

```typescript
export const queryKeys = {
  products: {
    all: ['products'] as const,
    lists: () => [...queryKeys.products.all, 'list'] as const,
    list: (filters: ProductFilters) => [...queryKeys.products.lists(), filters] as const,
    details: () => [...queryKeys.products.all, 'detail'] as const,
    detail: (id: string) => [...queryKeys.products.details(), id] as const,
  },
  user: {
    profile: ['user', 'profile'] as const,
  },
};
```

---

## useQuery Deep Dive

### Basic Query

```typescript
import { useQuery } from '@tanstack/react-query';
import { View, Text, FlatList, ActivityIndicator, Pressable, StyleSheet } from 'react-native';

interface Product {
  id: string;
  name: string;
  price: number;
  imageUrl: string;
}

async function fetchProducts(): Promise<Product[]> {
  const response = await fetch('https://api.example.com/products');
  if (!response.ok) throw new Error('Failed to fetch products');
  return response.json();
}

export function ProductListScreen() {
  const {
    data: products,
    isLoading,
    isError,
    error,
    refetch,
    isFetching,
    isRefetching,
  } = useQuery({
    queryKey: queryKeys.products.lists(),
    queryFn: fetchProducts,
  });

  if (isLoading) {
    return (
      <View style={styles.center}>
        <ActivityIndicator size="large" color="#007AFF" />
      </View>
    );
  }

  if (isError) {
    return (
      <View style={styles.center}>
        <Text style={styles.error}>{error.message}</Text>
        <Pressable onPress={() => refetch()} style={styles.retryBtn}>
          <Text style={styles.retryText}>Retry</Text>
        </Pressable>
      </View>
    );
  }

  return (
    <FlatList
      data={products}
      keyExtractor={(item) => item.id}
      refreshing={isRefetching}
      onRefresh={refetch}
      renderItem={({ item }) => (
        <View style={styles.card}>
          <Text style={styles.title}>{item.name}</Text>
          <Text style={styles.price}>${item.price.toFixed(2)}</Text>
        </View>
      )}
      ListFooterComponent={
        isFetching && !isRefetching ? <ActivityIndicator style={{ margin: 16 }} /> : null
      }
    />
  );
}

const styles = StyleSheet.create({
  center: { flex: 1, justifyContent: 'center', alignItems: 'center', padding: 16 },
  error: { color: '#FF3B30', textAlign: 'center', marginBottom: 12 },
  retryBtn: { backgroundColor: '#007AFF', paddingHorizontal: 20, paddingVertical: 10, borderRadius: 8 },
  retryText: { color: '#fff', fontWeight: '600' },
  card: { padding: 16, borderBottomWidth: StyleSheet.hairlineWidth, borderBottomColor: '#eee' },
  title: { fontSize: 16, fontWeight: '600' },
  price: { color: '#666', marginTop: 4 },
});
```

### Query with Parameters

```typescript
async function fetchProduct(id: string): Promise<Product> {
  const response = await fetch(`https://api.example.com/products/${id}`);
  if (!response.ok) throw new Error('Product not found');
  return response.json();
}

export function ProductDetailScreen({ productId }: { productId: string }) {
  const { data: product, isLoading, isError } = useQuery({
    queryKey: queryKeys.products.detail(productId),
    queryFn: () => fetchProduct(productId),
    enabled: !!productId, // don't fetch until id exists
  });

  if (isLoading) return <ActivityIndicator />;
  if (isError || !product) return <Text>Product not found</Text>;

  return (
    <View style={{ padding: 16 }}>
      <Text style={{ fontSize: 24, fontWeight: '700' }}>{product.name}</Text>
      <Text style={{ fontSize: 18, marginTop: 8 }}>${product.price.toFixed(2)}</Text>
    </View>
  );
}
```

### Query Status Flags

| Flag | Meaning |
|------|---------|
| `isLoading` | No cached data yet, first fetch in progress |
| `isFetching` | Any fetch in progress (including background) |
| `isRefetching` | Refetch while showing cached data |
| `isSuccess` | Query succeeded |
| `isError` | Query failed |
| `isStale` | Data exceeds staleTime |
| `isPending` | v5 unified loading state (no placeholder data) |

---

## useMutation Deep Dive

Mutations handle create/update/delete operations.

```typescript
import { useMutation, useQueryClient } from '@tanstack/react-query';

interface CreateProductInput {
  name: string;
  price: number;
}

async function createProduct(input: CreateProductInput): Promise<Product> {
  const response = await fetch('https://api.example.com/products', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(input),
  });
  if (!response.ok) throw new Error('Failed to create product');
  return response.json();
}

export function AddProductForm() {
  const queryClient = useQueryClient();
  const [name, setName] = React.useState('');
  const [price, setPrice] = React.useState('');

  const mutation = useMutation({
    mutationFn: createProduct,
    onSuccess: (newProduct) => {
      // Invalidate product list to refetch
      queryClient.invalidateQueries({ queryKey: queryKeys.products.lists() });
      setName('');
      setPrice('');
    },
    onError: (error) => {
      Alert.alert('Error', error.message);
    },
  });

  const handleSubmit = () => {
    mutation.mutate({
      name,
      price: parseFloat(price) || 0,
    });
  };

  return (
    <View style={{ padding: 16 }}>
      <TextInput value={name} onChangeText={setName} placeholder="Product name" style={styles.input} />
      <TextInput value={price} onChangeText={setPrice} placeholder="Price" keyboardType="decimal-pad" style={styles.input} />
      <Pressable
        onPress={handleSubmit}
        disabled={mutation.isPending}
        style={[styles.button, mutation.isPending && { opacity: 0.5 }]}
      >
        {mutation.isPending ? (
          <ActivityIndicator color="#fff" />
        ) : (
          <Text style={styles.buttonText}>Create Product</Text>
        )}
      </Pressable>
    </View>
  );
}
```

### Mutation States

```typescript
mutation.isIdle      // not yet invoked
mutation.isPending   // in flight (was isLoading in v4)
mutation.isSuccess
mutation.isError
mutation.data        // response on success
mutation.error       // error on failure
mutation.reset()     // reset to idle
```

---

## Cache Invalidation

Invalidation marks queries stale and triggers refetch for active observers.

### invalidateQueries

```typescript
// Invalidate all product queries
queryClient.invalidateQueries({ queryKey: queryKeys.products.all });

// Invalidate specific list
queryClient.invalidateQueries({ queryKey: queryKeys.products.lists() });

// Invalidate single product detail
queryClient.invalidateQueries({ queryKey: queryKeys.products.detail(productId) });
```

### setQueryData (Direct Cache Update)

```typescript
onSuccess: (updatedProduct) => {
  queryClient.setQueryData(
    queryKeys.products.detail(updatedProduct.id),
    updatedProduct
  );
},
```

### removeQueries

```typescript
// On logout — clear user-specific cache
queryClient.removeQueries({ queryKey: ['user'] });
```

### Prefetching

```typescript
// Prefetch on hover/press before navigation
await queryClient.prefetchQuery({
  queryKey: queryKeys.products.detail(productId),
  queryFn: () => fetchProduct(productId),
});
```

---

## staleTime and gcTime

### staleTime

How long data is considered **fresh**. While fresh, no background refetch on mount/focus.

```typescript
useQuery({
  queryKey: ['products'],
  queryFn: fetchProducts,
  staleTime: 1000 * 60 * 5, // 5 minutes — won't refetch on remount within 5 min
});
```

| staleTime | Behavior |
|-----------|----------|
| `0` (default) | Immediately stale — refetch on mount/focus |
| `Infinity` | Never stale until manual invalidation |
| `60000` | Fresh for 1 minute |

### gcTime (Garbage Collection Time)

Formerly `cacheTime`. How long **inactive** query data stays in cache before garbage collection.

```typescript
useQuery({
  queryKey: ['products'],
  queryFn: fetchProducts,
  gcTime: 1000 * 60 * 30, // keep unused cache 30 minutes
});
```

When component unmounts, query becomes inactive. After `gcTime` without observers, cache entry is removed.

### Practical Configuration

```typescript
// Static reference data — long staleTime
useQuery({
  queryKey: ['categories'],
  queryFn: fetchCategories,
  staleTime: 1000 * 60 * 60, // 1 hour
});

// Real-time feed — short staleTime
useQuery({
  queryKey: ['feed'],
  queryFn: fetchFeed,
  staleTime: 1000 * 30, // 30 seconds
  refetchInterval: 1000 * 60, // poll every minute
});
```

---

## Optimistic Updates

Update UI immediately before server confirms; rollback on error.

```typescript
import { useMutation, useQueryClient } from '@tanstack/react-query';

interface Todo {
  id: string;
  title: string;
  completed: boolean;
}

export function useToggleTodoMutation() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async (todo: Todo) => {
      const response = await fetch(`https://api.example.com/todos/${todo.id}`, {
        method: 'PATCH',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ completed: !todo.completed }),
      });
      if (!response.ok) throw new Error('Update failed');
      return response.json();
    },

    onMutate: async (todo) => {
      // Cancel outgoing refetches
      await queryClient.cancelQueries({ queryKey: ['todos'] });

      // Snapshot previous value
      const previousTodos = queryClient.getQueryData<Todo[]>(['todos']);

      // Optimistically update cache
      queryClient.setQueryData<Todo[]>(['todos'], (old) =>
        old?.map((t) =>
          t.id === todo.id ? { ...t, completed: !t.completed } : t
        ) ?? []
      );

      // Return context with snapshot for rollback
      return { previousTodos };
    },

    onError: (_err, _todo, context) => {
      // Rollback on error
      if (context?.previousTodos) {
        queryClient.setQueryData(['todos'], context.previousTodos);
      }
    },

    onSettled: () => {
      // Always refetch to sync with server
      queryClient.invalidateQueries({ queryKey: ['todos'] });
    },
  });
}
```

### Optimistic UI in Component

```typescript
export function TodoItem({ todo }: { todo: Todo }) {
  const toggleMutation = useToggleTodoMutation();

  return (
    <Pressable
      onPress={() => toggleMutation.mutate(todo)}
      style={{ opacity: toggleMutation.isPending ? 0.6 : 1 }}
    >
      <Text style={todo.completed ? { textDecorationLine: 'line-through' } : undefined}>
        {todo.title}
      </Text>
    </Pressable>
  );
}
```

---

## React Native Specifics

### App State Focus Refetch

```typescript
import { focusManager } from '@tanstack/react-query';
import { AppState } from 'react-native';

AppState.addEventListener('change', (status) => {
  focusManager.setFocused(status === 'active');
});
```

### Network Status

```typescript
import NetInfo from '@react-native-community/netinfo';
import { onlineManager } from '@tanstack/react-query';

onlineManager.setEventListener((setOnline) => {
  return NetInfo.addEventListener((state) => {
    setOnline(!!state.isConnected);
  });
});
```

### Offline Persistence

```typescript
import AsyncStorage from '@react-native-async-storage/async-storage';
import { createAsyncStoragePersister } from '@tanstack/query-async-storage-persister';
import { PersistQueryClientProvider } from '@tanstack/react-query-persist-client';

const asyncStoragePersister = createAsyncStoragePersister({
  storage: AsyncStorage,
});

<PersistQueryClientProvider
  client={queryClient}
  persistOptions={{ persister: asyncStoragePersister }}
>
  <App />
</PersistQueryClientProvider>
```

### Pull-to-Refresh Pattern

```typescript
<FlatList
  data={products}
  refreshing={isRefetching}
  onRefresh={refetch}
  // ...
/>
```

---

## Advanced Patterns

### Infinite Queries (Pagination)

```typescript
import { useInfiniteQuery } from '@tanstack/react-query';

export function InfiniteProductList() {
  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
  } = useInfiniteQuery({
    queryKey: ['products', 'infinite'],
    queryFn: ({ pageParam = 1 }) => fetchProductsPage(pageParam),
    initialPageParam: 1,
    getNextPageParam: (lastPage) => lastPage.nextPage ?? undefined,
  });

  const products = data?.pages.flatMap((page) => page.items) ?? [];

  return (
    <FlatList
      data={products}
      onEndReached={() => hasNextPage && fetchNextPage()}
      ListFooterComponent={
        isFetchingNextPage ? <ActivityIndicator /> : null
      }
    />
  );
}
```

### Custom Hook Abstraction

```typescript
export function useProducts(filters?: ProductFilters) {
  return useQuery({
    queryKey: queryKeys.products.list(filters ?? {}),
    queryFn: () => fetchProducts(filters),
  });
}

export function useProduct(id: string) {
  return useQuery({
    queryKey: queryKeys.products.detail(id),
    queryFn: () => fetchProduct(id),
    enabled: !!id,
  });
}
```

### Global Error Handling

```typescript
const queryClient = new QueryClient({
  queryCache: new QueryCache({
    onError: (error, query) => {
      if (query.meta?.showErrorToast) {
        Toast.show({ type: 'error', text1: error.message });
      }
    },
  }),
  mutationCache: new MutationCache({
    onError: (error) => {
      console.error('Mutation failed:', error);
    },
  }),
});
```

---

## Interview Questions & Answers

### Q1: What is TanStack Query, and what problem does it solve?

**Answer:**

TanStack Query (React Query) manages **server state** — asynchronous data fetched from APIs. It solves:

1. **Caching** — avoid redundant network requests
2. **Deduplication** — multiple components requesting same data = one fetch
3. **Background sync** — refetch stale data on focus/reconnect
4. **Loading/error states** — standardized status flags
5. **Cache invalidation** — coordinated updates after mutations
6. **Optimistic updates** — instant UI with rollback

It is NOT a replacement for client state (theme, cart UI state). Modern RN apps use TanStack Query for server data + Zustand/Context for client data.

---

### Q2: Explain useQuery and its key options.

**Answer:**

`useQuery({ queryKey, queryFn, ...options })` fetches and caches data.

**Essential options:**

- **`queryKey`** — unique cache identifier (array)
- **`queryFn`** — async function returning data
- **`enabled`** — conditional fetching (boolean or derived)
- **`staleTime`** — freshness duration before data considered stale
- **`gcTime`** — inactive cache retention time
- **`retry`** — retry count on failure
- **`refetchOnWindowFocus`** — refetch when app foregrounds (RN: focusManager)
- **`select`** — transform/select subset of data (reduces re-renders)
- **`placeholderData` / `initialData`** — show data while loading

**Returns:** `data`, `isLoading`, `isFetching`, `isError`, `error`, `refetch`, `isSuccess`, etc.

Query key changes trigger new cache entries — include all variables affecting fetch in the key.

---

### Q3: How does useMutation differ from useQuery?

**Answer:**

| useQuery | useMutation |
|----------|-------------|
| GET/read operations | POST/PUT/PATCH/DELETE |
| Automatic on mount (if enabled) | Manual trigger via `mutate()` |
| Cached by queryKey | Not cached by default |
| Background refetch | One-shot operation |

**Mutation lifecycle callbacks:**
- `onMutate` — before request (optimistic update setup)
- `onSuccess` — after successful response
- `onError` — on failure (rollback)
- `onSettled` — always runs (cleanup, invalidate)

Use mutations for actions that change server data; invalidate or update related queries on success.

---

### Q4: How does cache invalidation work in TanStack Query?

**Answer:**

**Invalidation** marks matching queries as stale and refetches active ones.

```typescript
queryClient.invalidateQueries({ queryKey: ['products'] });
```

Options:
- **`exact: true`** — match exact key only
- **`refetchType: 'active' | 'inactive' | 'all' | 'none'`**

Alternatives to invalidation:
1. **`setQueryData`** — directly update cache (faster, no network)
2. **`removeQueries`** — delete cache entries (logout)
3. **`resetQueries`** — reset to initial state

**Strategy:**
- After create/delete → invalidate list queries
- After update → setQueryData for detail + invalidate list OR invalidate both
- Optimistic updates → setQueryData in onMutate, invalidate in onSettled

Hierarchical query keys enable broad or granular invalidation.

---

### Q5: Explain staleTime vs gcTime (cacheTime).

**Answer:**

**staleTime:** Duration data is considered **fresh**. Fresh data won't auto-refetch on component mount or app focus. Default: `0` (immediately stale).

**gcTime** (formerly cacheTime): Duration **inactive** query data remains in memory after last observer unmounts. Default: 5 minutes.

Timeline example:
1. Fetch products → cached, fresh for `staleTime`
2. User navigates away → query inactive
3. After `gcTime` without remount → cache garbage collected
4. User returns after GC → full loading state, new fetch

**Guidelines:**
- Static data: long `staleTime` (hours)
- Real-time data: short `staleTime` (seconds) + polling
- Memory-sensitive RN apps: moderate `gcTime`

`staleTime` controls refetch behavior; `gcTime` controls memory retention.

---

### Q6: How do you implement optimistic updates?

**Answer:**

Pattern in mutation callbacks:

1. **`onMutate`** — cancel in-flight queries, snapshot cache, apply optimistic `setQueryData`
2. **`onError`** — restore snapshot (rollback)
3. **`onSettled`** — `invalidateQueries` to sync with server truth

```typescript
onMutate: async (newTodo) => {
  await queryClient.cancelQueries({ queryKey: ['todos'] });
  const previous = queryClient.getQueryData(['todos']);
  queryClient.setQueryData(['todos'], (old) => [...old, newTodo]);
  return { previous };
},
onError: (err, vars, context) => {
  queryClient.setQueryData(['todos'], context.previous);
},
onSettled: () => {
  queryClient.invalidateQueries({ queryKey: ['todos'] });
},
```

Benefits: instant UI feedback. Risks: temporary inconsistency if server rejects — always handle rollback and show error toast.

For RN list performance, optimistic updates avoid full list refetch flicker.

---

### Q7: How do you configure TanStack Query for React Native?

**Answer:**

Key RN adaptations:

1. **Focus manager** — use `AppState` instead of window focus:
   ```typescript
   focusManager.setFocused(status === 'active');
   ```

2. **Online manager** — integrate `@react-native-community/netinfo` for offline detection

3. **Pull-to-refresh** — wire `refetch` to FlatList `onRefresh` / `refreshing`

4. **Persistence** — `@tanstack/react-query-persist-client` with AsyncStorage for offline reads

5. **Background fetch** — careful with iOS/Android background task limits; use `refetchInterval` only when app is active

6. **QueryClient defaults** — tune `staleTime`, `retry`, `networkMode: 'offlineFirst'` for mobile networks

7. **DevTools** — `@tanstack/react-query-devtools` works in web/debug; Flipper plugins available

Logout: `queryClient.clear()` to remove all cached user data.

---

### Q8: When should you use TanStack Query vs Redux/RTK Query vs Zustand?

**Answer:**

| Tool | Best For |
|------|----------|
| **TanStack Query** | Server state — any REST/GraphQL fetching, caching, sync |
| **RTK Query** | Server state when already on Redux ecosystem |
| **Zustand/Redux** | Client state — auth session flags, UI preferences, cart |
| **Context** | Simple shared client state, low update frequency |

**TanStack Query advantages over storing API data in Redux/Zustand:**
- Built-in stale/fresh lifecycle
- Automatic garbage collection
- Request deduplication
- Less boilerplate than manual loading flags

**Don't use TanStack Query for:**
- Pure UI state (modal open)
- Synchronous local preferences (use Zustand + persist)
- WebSocket streams without adapter (use dedicated hook + optional query integration)

**Recommended RN stack:** TanStack Query + Zustand. Use RTK Query only if team standardized on Redux.

---

## Key Takeaways

1. **TanStack Query manages server state** — not a replacement for client state libraries
2. **useQuery** caches reads; **useMutation** handles writes with invalidation
3. **Query keys** must be unique and include all fetch dependencies
4. **staleTime** controls refetch aggressiveness; **gcTime** controls cache retention
5. **Optimistic updates** improve perceived performance — always implement rollback
6. **React Native** needs AppState focus manager and NetInfo online manager
7. **Pair with Zustand/Context** for complete state architecture

---

**Navigation:** [← Previous: MobX](state-management-mobx.md) | [Next: State Management Comparison →](state-management-comparison.md)
