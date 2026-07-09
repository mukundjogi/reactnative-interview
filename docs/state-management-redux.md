# State Management: Redux Toolkit

**Navigation:** [← Previous: Hooks & Context](state-management-hooks-context.md) | [Next: Zustand →](state-management-zustand.md)

---

## Table of Contents

1. [Introduction](#introduction)
2. [Redux Core Concepts](#redux-core-concepts)
3. [Redux Toolkit Overview](#redux-toolkit-overview)
4. [createSlice](#createslice)
5. [configureStore](#configurestore)
6. [useSelector and useDispatch](#useselector-and-usedispatch)
7. [Selectors with createSelector](#selectors-with-createselector)
8. [Middleware](#middleware)
9. [RTK Query](#rtk-query)
10. [Redux in React Native](#redux-in-react-native)
11. [Testing Reducers](#testing-reducers)
12. [Interview Questions & Answers](#interview-questions--answers)
13. [Key Takeaways](#key-takeaways)

---

## Introduction

**Redux Toolkit (RTK)** is the official, opinionated way to write Redux logic. It eliminates boilerplate from classic Redux while providing powerful tools: **`createSlice`**, **`configureStore`**, **`createAsyncThunk`**, and **RTK Query**.

Redux remains popular in enterprise React Native apps where predictable state updates, middleware pipelines, DevTools, and team-wide conventions matter.

---

## Redux Core Concepts

Redux follows a unidirectional data flow:

```
UI → dispatch(action) → reducer → new state → UI re-renders
```

| Concept | Description |
|---------|-------------|
| **Store** | Single object holding entire app state |
| **Action** | Plain object `{ type, payload }` describing what happened |
| **Reducer** | Pure function `(state, action) => newState` |
| **Dispatch** | Function to send actions to the store |
| **Selector** | Function to read derived data from state |

### Three Principles

1. Single source of truth — one store tree
2. State is read-only — only changed via actions
3. Reducers are pure — no side effects inside reducers

---

## Redux Toolkit Overview

RTK wraps Redux with defaults:

- **`configureStore`** — sets up store with good defaults (DevTools, thunk middleware)
- **`createSlice`** — generates actions + reducer from name + reducers object
- **`createAsyncThunk`** — handles async logic with pending/fulfilled/rejected
- **`createEntityAdapter`** — normalized CRUD for lists
- **Immer built-in** — write "mutating" logic that's actually immutable

```typescript
// Install
// npm install @reduxjs/toolkit react-redux
```

---

## createSlice

`createSlice` defines a feature's state, reducers, and auto-generated action creators.

```typescript
import { createSlice, PayloadAction } from '@reduxjs/toolkit';

interface CartItem {
  productId: string;
  name: string;
  quantity: number;
  unitPrice: number;
}

interface CartState {
  items: CartItem[];
  isCheckoutLoading: boolean;
}

const initialState: CartState = {
  items: [],
  isCheckoutLoading: false,
};

const cartSlice = createSlice({
  name: 'cart',
  initialState,
  reducers: {
    addItem(state, action: PayloadAction<Omit<CartItem, 'quantity'>>) {
      const existing = state.items.find((i) => i.productId === action.payload.productId);
      if (existing) {
        existing.quantity += 1;
      } else {
        state.items.push({ ...action.payload, quantity: 1 });
      }
    },
    removeItem(state, action: PayloadAction<string>) {
      state.items = state.items.filter((i) => i.productId !== action.payload);
    },
    updateQuantity(state, action: PayloadAction<{ productId: string; quantity: number }>) {
      const item = state.items.find((i) => i.productId === action.payload.productId);
      if (item) {
        item.quantity = Math.max(1, action.payload.quantity);
      }
    },
    clearCart(state) {
      state.items = [];
    },
    setCheckoutLoading(state, action: PayloadAction<boolean>) {
      state.isCheckoutLoading = action.payload;
    },
  },
});

export const { addItem, removeItem, updateQuantity, clearCart, setCheckoutLoading } =
  cartSlice.actions;
export default cartSlice.reducer;
```

### createAsyncThunk

```typescript
import { createAsyncThunk, createSlice } from '@reduxjs/toolkit';

interface Order {
  id: string;
  total: number;
  status: string;
}

export const submitOrder = createAsyncThunk<
  Order,
  { items: CartItem[]; paymentToken: string },
  { rejectValue: string }
>('cart/submitOrder', async ({ items, paymentToken }, { rejectWithValue }) => {
  try {
    const response = await fetch('https://api.example.com/orders', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ items, paymentToken }),
    });
    if (!response.ok) return rejectWithValue('Checkout failed');
    return response.json();
  } catch {
    return rejectWithValue('Network error');
  }
});

const cartSliceWithAsync = createSlice({
  name: 'cart',
  initialState: {
    items: [] as CartItem[],
    order: null as Order | null,
    status: 'idle' as 'idle' | 'loading' | 'succeeded' | 'failed',
    error: null as string | null,
  },
  reducers: {},
  extraReducers: (builder) => {
    builder
      .addCase(submitOrder.pending, (state) => {
        state.status = 'loading';
        state.error = null;
      })
      .addCase(submitOrder.fulfilled, (state, action) => {
        state.status = 'succeeded';
        state.order = action.payload;
        state.items = [];
      })
      .addCase(submitOrder.rejected, (state, action) => {
        state.status = 'failed';
        state.error = action.payload ?? 'Unknown error';
      });
  },
});
```

---

## configureStore

```typescript
import { configureStore } from '@reduxjs/toolkit';
import cartReducer from './cartSlice';
import authReducer from './authSlice';
import { productsApi } from './productsApi';

export const store = configureStore({
  reducer: {
    cart: cartReducer,
    auth: authReducer,
    [productsApi.reducerPath]: productsApi.reducer,
  },
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware({
      serializableCheck: {
        // Ignore RTK Query cache paths if needed
        ignoredActions: ['persist/PERSIST'],
      },
    }).concat(productsApi.middleware),
});

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

### Typed Hooks

```typescript
import { TypedUseSelectorHook, useDispatch, useSelector } from 'react-redux';
import type { RootState, AppDispatch } from './store';

export const useAppDispatch = () => useDispatch<AppDispatch>();
export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector;
```

---

## useSelector and useDispatch

```typescript
import React from 'react';
import { View, Text, Pressable, FlatList, StyleSheet } from 'react-native';
import { useAppDispatch, useAppSelector } from '../store/hooks';
import { addItem, removeItem, updateQuantity } from '../store/cartSlice';

export function CartScreen() {
  const dispatch = useAppDispatch();
  const items = useAppSelector((state) => state.cart.items);
  const isCheckoutLoading = useAppSelector((state) => state.cart.isCheckoutLoading);

  const total = items.reduce((sum, item) => sum + item.unitPrice * item.quantity, 0);

  return (
    <View style={styles.container}>
      <FlatList
        data={items}
        keyExtractor={(item) => item.productId}
        renderItem={({ item }) => (
          <View style={styles.row}>
            <Text style={styles.name}>{item.name}</Text>
            <Text>${item.unitPrice * item.quantity}</Text>
            <Pressable onPress={() => dispatch(removeItem(item.productId))}>
              <Text style={styles.remove}>Remove</Text>
            </Pressable>
          </View>
        )}
      />
      <Text style={styles.total}>Total: ${total.toFixed(2)}</Text>
      <Pressable
        style={[styles.checkout, isCheckoutLoading && styles.disabled]}
        disabled={isCheckoutLoading || items.length === 0}
        onPress={() => {/* navigate to checkout */}}
      >
        <Text style={styles.checkoutText}>Checkout</Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 16 },
  row: { flexDirection: 'row', justifyContent: 'space-between', paddingVertical: 12 },
  name: { flex: 1, fontSize: 16 },
  remove: { color: 'red' },
  total: { fontSize: 20, fontWeight: '700', marginVertical: 16 },
  checkout: { backgroundColor: '#007AFF', padding: 16, borderRadius: 8, alignItems: 'center' },
  checkoutText: { color: '#fff', fontWeight: '600' },
  disabled: { opacity: 0.5 },
});
```

### Provider Setup

```typescript
import React from 'react';
import { Provider } from 'react-redux';
import { store } from './store';
import { NavigationContainer } from '@react-navigation/native';
import { RootNavigator } from './navigation/RootNavigator';

export default function App() {
  return (
    <Provider store={store}>
      <NavigationContainer>
        <RootNavigator />
      </NavigationContainer>
    </Provider>
  );
}
```

---

## Selectors with createSelector

Memoized selectors prevent unnecessary recalculations and help `useSelector` avoid re-renders.

```typescript
import { createSelector } from '@reduxjs/toolkit';
import type { RootState } from './store';

const selectCartItems = (state: RootState) => state.cart.items;

export const selectCartTotal = createSelector([selectCartItems], (items) =>
  items.reduce((sum, item) => sum + item.unitPrice * item.quantity, 0)
);

export const selectCartItemCount = createSelector([selectCartItems], (items) =>
  items.reduce((sum, item) => sum + item.quantity, 0)
);

export const selectCartItemById = (productId: string) =>
  createSelector([selectCartItems], (items) =>
    items.find((item) => item.productId === productId)
  );

// Usage in component
const total = useAppSelector(selectCartTotal);
```

### useSelector Equality

```typescript
import { shallowEqual } from 'react-redux';

// Re-render only when items array reference OR isCheckoutLoading changes shallowly
const { items, isCheckoutLoading } = useAppSelector(
  (state) => ({
    items: state.cart.items,
    isCheckoutLoading: state.cart.isCheckoutLoading,
  }),
  shallowEqual
);
```

---

## Middleware

Middleware extends dispatch — intercepts actions before they reach reducers. Common uses: logging, analytics, async side effects, crash reporting.

### Custom Logger Middleware

```typescript
import { Middleware } from '@reduxjs/toolkit';

export const loggerMiddleware: Middleware = (store) => (next) => (action) => {
  if (__DEV__) {
    console.log('dispatching', action);
    const result = next(action);
    console.log('next state', store.getState());
    return result;
  }
  return next(action);
};
```

### redux-persist for React Native

```typescript
import AsyncStorage from '@react-native-async-storage/async-storage';
import { persistStore, persistReducer } from 'redux-persist';
import { combineReducers } from '@reduxjs/toolkit';

const persistConfig = {
  key: 'root',
  storage: AsyncStorage,
  whitelist: ['auth', 'cart'], // only persist these slices
};

const rootReducer = combineReducers({
  cart: cartReducer,
  auth: authReducer,
});

const persistedReducer = persistReducer(persistConfig, rootReducer);

export const store = configureStore({
  reducer: persistedReducer,
  middleware: (getDefault) =>
    getDefault({ serializableCheck: { ignoredActions: ['persist/PERSIST', 'persist/REHYDRATE'] } }),
});

export const persistor = persistStore(store);
```

```typescript
import { PersistGate } from 'redux-persist/integration/react';
import { persistor, store } from './store';

<Provider store={store}>
  <PersistGate loading={<SplashScreen />} persistor={persistor}>
    <App />
  </PersistGate>
</Provider>
```

---

## RTK Query

RTK Query handles **server state** — fetching, caching, invalidation — integrated with Redux store.

```typescript
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react';

export interface Product {
  id: string;
  name: string;
  price: number;
  imageUrl: string;
}

export const productsApi = createApi({
  reducerPath: 'productsApi',
  baseQuery: fetchBaseQuery({
    baseUrl: 'https://api.example.com/',
    prepareHeaders: (headers, { getState }) => {
      const token = (getState() as RootState).auth.token;
      if (token) headers.set('Authorization', `Bearer ${token}`);
      return headers;
    },
  }),
  tagTypes: ['Product', 'Cart'],
  endpoints: (builder) => ({
    getProducts: builder.query<Product[], void>({
      query: () => 'products',
      providesTags: (result) =>
        result
          ? [...result.map(({ id }) => ({ type: 'Product' as const, id })), { type: 'Product', id: 'LIST' }]
          : [{ type: 'Product', id: 'LIST' }],
    }),
    getProductById: builder.query<Product, string>({
      query: (id) => `products/${id}`,
      providesTags: (_result, _error, id) => [{ type: 'Product', id }],
    }),
    addToCart: builder.mutation<void, { productId: string; quantity: number }>({
      query: (body) => ({
        url: 'cart/items',
        method: 'POST',
        body,
      }),
      invalidatesTags: [{ type: 'Cart', id: 'LIST' }],
    }),
  }),
});

export const { useGetProductsQuery, useGetProductByIdQuery, useAddToCartMutation } = productsApi;
```

### Using RTK Query in Components

```typescript
import React from 'react';
import { View, Text, FlatList, ActivityIndicator, StyleSheet } from 'react-native';
import { useGetProductsQuery } from '../store/productsApi';

export function ProductListScreen() {
  const { data: products, isLoading, isError, refetch, isFetching } = useGetProductsQuery();

  if (isLoading) {
    return (
      <View style={styles.center}>
        <ActivityIndicator size="large" />
      </View>
    );
  }

  if (isError || !products) {
    return (
      <View style={styles.center}>
        <Text>Failed to load products</Text>
        <Pressable onPress={refetch}>
          <Text style={styles.retry}>Retry</Text>
        </Pressable>
      </View>
    );
  }

  return (
    <FlatList
      data={products}
      keyExtractor={(item) => item.id}
      refreshing={isFetching}
      onRefresh={refetch}
      renderItem={({ item }) => (
        <View style={styles.card}>
          <Text style={styles.title}>{item.name}</Text>
          <Text>${item.price.toFixed(2)}</Text>
        </View>
      )}
    />
  );
}

const styles = StyleSheet.create({
  center: { flex: 1, justifyContent: 'center', alignItems: 'center' },
  retry: { color: '#007AFF', marginTop: 8 },
  card: { padding: 16, borderBottomWidth: StyleSheet.hairlineWidth, borderBottomColor: '#eee' },
  title: { fontSize: 16, fontWeight: '600' },
});
```

---

## Redux in React Native

### Best Practices

1. **Feature-based slices** — `features/cart/cartSlice.ts`
2. **Colocate RTK Query APIs** — `features/products/productsApi.ts`
3. **Typed hooks** — always use `useAppSelector` / `useAppDispatch`
4. **Memoized selectors** — especially for lists and totals
5. **Don't store server cache manually** — use RTK Query or TanStack Query
6. **Keep slices focused** — avoid god-slice anti-pattern

### Folder Structure

```
src/
  store/
    store.ts
    hooks.ts
  features/
    auth/
      authSlice.ts
      authSelectors.ts
    cart/
      cartSlice.ts
      cartSelectors.ts
    products/
      productsApi.ts
```

---

## Testing Reducers

Reducers are pure functions — easiest part of Redux to test.

```typescript
import cartReducer, { addItem, removeItem, updateQuantity } from '../cartSlice';

describe('cartSlice', () => {
  const initialState = { items: [], isCheckoutLoading: false };

  it('should add a new item', () => {
    const state = cartReducer(
      initialState,
      addItem({ productId: '1', name: 'Widget', unitPrice: 9.99 })
    );
    expect(state.items).toHaveLength(1);
    expect(state.items[0].quantity).toBe(1);
  });

  it('should increment quantity for existing item', () => {
    const existing = {
      items: [{ productId: '1', name: 'Widget', unitPrice: 9.99, quantity: 2 }],
      isCheckoutLoading: false,
    };
    const state = cartReducer(
      existing,
      addItem({ productId: '1', name: 'Widget', unitPrice: 9.99 })
    );
    expect(state.items[0].quantity).toBe(3);
  });

  it('should remove item by productId', () => {
    const existing = {
      items: [{ productId: '1', name: 'Widget', unitPrice: 9.99, quantity: 1 }],
      isCheckoutLoading: false,
    };
    const state = cartReducer(existing, removeItem('1'));
    expect(state.items).toHaveLength(0);
  });

  it('should update quantity', () => {
    const existing = {
      items: [{ productId: '1', name: 'Widget', unitPrice: 9.99, quantity: 1 }],
      isCheckoutLoading: false,
    };
    const state = cartReducer(existing, updateQuantity({ productId: '1', quantity: 5 }));
    expect(state.items[0].quantity).toBe(5);
  });
});
```

### Testing Async Thunks

```typescript
import configureMockStore from 'redux-mock-store';
import thunk from 'redux-thunk';
import { submitOrder } from '../cartSlice';

const middlewares = [thunk];
const mockStore = configureMockStore(middlewares);

describe('submitOrder thunk', () => {
  it('dispatches fulfilled on success', async () => {
    global.fetch = jest.fn().mockResolvedValue({
      ok: true,
      json: async () => ({ id: 'order-1', total: 99, status: 'confirmed' }),
    });

    const store = mockStore({});
    await store.dispatch(
      submitOrder({ items: [], paymentToken: 'tok_123' }) as any
    );

    const actions = store.getActions();
    expect(actions[0].type).toBe(submitOrder.pending.type);
    expect(actions[1].type).toBe(submitOrder.fulfilled.type);
  });
});
```

### Testing Selectors

```typescript
import { selectCartTotal, selectCartItemCount } from '../cartSelectors';

describe('cart selectors', () => {
  const state = {
    cart: {
      items: [
        { productId: '1', name: 'A', unitPrice: 10, quantity: 2 },
        { productId: '2', name: 'B', unitPrice: 5, quantity: 1 },
      ],
      isCheckoutLoading: false,
    },
  } as RootState;

  it('computes total', () => {
    expect(selectCartTotal(state)).toBe(25);
  });

  it('computes item count', () => {
    expect(selectCartItemCount(state)).toBe(3);
  });
});
```

---

## Interview Questions & Answers

### Q1: What is Redux Toolkit, and how does it improve classic Redux?

**Answer:**

Redux Toolkit (`@reduxjs/toolkit`) is the official recommended approach for Redux development. It reduces boilerplate and prevents common mistakes.

Improvements over classic Redux:

| Classic Redux | Redux Toolkit |
|---------------|---------------|
| Manual action types & creators | Auto-generated from `createSlice` |
| Switch-case reducers | `createSlice` reducers with Immer |
| Manual store setup | `configureStore` with sensible defaults |
| Separate async logic | `createAsyncThunk` built-in |
| Manual cache/fetch | RTK Query for server state |
| Manual Immer setup | Immer integrated |

RTK enforces best practices by default: DevTools, thunk middleware, immutability via Immer, and serializable state checks in development.

---

### Q2: Explain createSlice and how Immer works inside reducers.

**Answer:**

`createSlice({ name, initialState, reducers, extraReducers })` generates:

1. A slice reducer function
2. Action creators for each reducer in `reducers`
3. Action types automatically prefixed with slice name

Inside reducers, you can write **mutating-looking code** (e.g., `state.items.push(...)`) because RTK uses **Immer** under the hood. Immer creates a draft proxy; mutations on the draft produce an immutable next state.

Rules:
- Reducers must still be synchronous and side-effect free
- Async logic goes in `createAsyncThunk` or RTK Query
- `extraReducers` handles actions from other slices or thunks

`PayloadAction<T>` types the action payload in TypeScript.

---

### Q3: How do you configure a Redux store for a React Native app?

**Answer:**

Use `configureStore` from RTK:

```typescript
export const store = configureStore({
  reducer: {
    auth: authReducer,
    cart: cartReducer,
    [api.reducerPath]: api.reducer,
  },
  middleware: (getDefault) => getDefault().concat(api.middleware),
});
```

Wrap app with `<Provider store={store}>` from `react-redux`.

For persistence, add `redux-persist` with AsyncStorage or MMKV adapter.

Export typed `RootState` and `AppDispatch`; create typed hooks.

For React Native specifics:
- Disable serializable check warnings for persist actions
- Use `PersistGate` for rehydration loading UI
- Consider MMKV over AsyncStorage for faster rehydration on large states

---

### Q4: Explain useSelector and useDispatch. How do you prevent unnecessary re-renders?

**Answer:**

- **`useDispatch`** — returns stable dispatch function; doesn't cause re-renders
- **`useSelector(selector)`** — subscribes to store; re-renders when selected value changes (=== comparison by default)

**Prevent unnecessary re-renders:**

1. **Select minimal state** — `state.cart.items` not entire `state`
2. **Memoized selectors** — `createSelector` from RTK/reselect
3. **Custom equality** — `shallowEqual` for object selections
4. **Multiple narrow selectors** — instead of one object returning new reference each time

Anti-pattern: `useSelector(state => ({ a: state.a, b: state.b }))` without equality fn — new object every time forces re-render.

---

### Q5: What are selectors, and why use createSelector?

**Answer:**

**Selectors** are functions `(state) => derivedValue` that encapsulate state access logic.

Benefits:
- **Reusability** — share across components
- **Testability** — unit test without React
- **Memoization** — `createSelector` caches result until inputs change
- **Encapsulation** — components don't know state shape details

```typescript
export const selectVisibleTodos = createSelector(
  [selectTodos, selectFilter],
  (todos, filter) => todos.filter(/* ... */)
);
```

When input selectors return same references, output is cached — `useSelector(selectVisibleTodos)` skips re-render.

---

### Q6: What is middleware in Redux, and give React Native use cases.

**Answer:**

Middleware sits between `dispatch(action)` and the reducer. Signature: `(store) => (next) => (action) => result`.

It can:
- Log actions (dev debugging)
- Transform actions
- Dispatch additional actions (async flows — though thunks handle most cases)
- Send analytics events
- Report crashes to Sentry

React Native use cases:
- **Analytics middleware** — track user actions
- **Crash reporting** — capture state snapshot on error actions
- **Token refresh** — intercept 401 responses globally (often in RTK Query baseQuery instead)
- **redux-persist** — persistence middleware for offline

RTK's `configureStore` includes `redux-thunk` by default for async action creators.

---

### Q7: What is RTK Query, and how does it differ from storing API data in slices?

**Answer:**

RTK Query is a data fetching/caching layer built on Redux. It provides:

- Automatic caching and deduplication
- Loading/error/success states per endpoint
- Cache invalidation via tags
- Polling, prefetching, optimistic updates
- Generated hooks (`useGetProductsQuery`)

**vs manual slice storage:**

| Manual slice | RTK Query |
|--------------|-----------|
| You implement cache keys, staleness | Built-in cache lifecycle |
| Manual loading flags per request | Automatic `isLoading`, `isFetching` |
| Duplicate fetches across screens | Request deduplication |
| Manual invalidation after mutations | Tag-based invalidation |

Best practice: RTK Query for server state; slices for client state (auth token, UI preferences, cart).

---

### Q8: How does cache invalidation work in RTK Query?

**Answer:**

RTK Query uses **tags** to link cached data with invalidation rules.

1. **`tagTypes`** — declare entity types (`'Product'`, `'User'`)
2. **`providesTags`** — queries tag their cached data
3. **`invalidatesTags`** — mutations declare which tags to invalidate

When tags invalidate, subscribed queries automatically refetch.

```typescript
getProducts: builder.query({
  query: () => 'products',
  providesTags: [{ type: 'Product', id: 'LIST' }],
}),
updateProduct: builder.mutation({
  query: ({ id, ...patch }) => ({ url: `products/${id}`, method: 'PATCH', body: patch }),
  invalidatesTags: (_r, _e, { id }) => [{ type: 'Product', id }],
}),
```

Granular tags (per-id) avoid refetching entire catalog when one item changes.

---

### Q9: How would you structure Redux in a large React Native application?

**Answer:**

**Feature-based architecture:**

```
features/
  auth/
    authSlice.ts
    authSelectors.ts
    components/
  orders/
    ordersApi.ts      // RTK Query
    components/
store/
  store.ts
  hooks.ts
  rootReducer.ts
```

Principles:
- One slice per domain (cart, auth, settings)
- RTK Query APIs colocated with feature
- Selectors in separate files for testability
- No cross-slice imports in reducers — use `extraReducers` or dispatch actions
- Typed hooks everywhere
- Avoid global "app slice" god object

For navigation, keep route params in React Navigation; don't duplicate in Redux unless needed globally.

Combine with TanStack Query alternatively for server state if team prefers lighter Redux.

---

### Q10: How do you test Redux reducers and async logic?

**Answer:**

**Reducers:** Pure function tests — no React needed.

```typescript
expect(reducer(initialState, action)).toEqual(expectedState);
```

Test each action type, edge cases (empty cart, duplicate add), and immutability (original state unchanged).

**Async thunks:** Mock `fetch`, use `redux-mock-store` or test dispatch results with a real store.

**RTK Query:** Use MSW (Mock Service Worker) to mock HTTP; test hooks with `@testing-library/react-native`.

**Selectors:** Pass mock `RootState` objects; verify memoization by calling twice with same inputs.

**Integration:** Render components with `<Provider store={testStore}>` using preloaded state:

```typescript
const store = configureStore({ reducer: rootReducer, preloadedState: { cart: { items: [...] } } });
```

Keep reducer tests fast — they're the foundation of Redux test pyramids.

---

## Key Takeaways

1. **Redux Toolkit** is the standard way to write Redux — less boilerplate, safer defaults
2. **createSlice + Immer** simplify reducers; async goes in thunks or RTK Query
3. **configureStore** sets up DevTools, middleware, and typed store exports
4. **useSelector** needs narrow, memoized selections to avoid re-renders
5. **RTK Query** handles server state — don't manually cache API responses in slices
6. **Test reducers** as pure functions — fast, reliable, high-value tests

---

**Navigation:** [← Previous: Hooks & Context](state-management-hooks-context.md) | [Next: Zustand →](state-management-zustand.md)
