# Networking

**Navigation:** [← Navigation](navigation.md) | [Push Notifications →](push-notifications.md)

---

## Table of Contents

- [Overview](#overview)
- [Theory](#theory)
  - [Networking in React Native](#networking-in-react-native)
  - [fetch API](#fetch-api)
  - [Axios](#axios)
  - [Interceptors and Middleware](#interceptors-and-middleware)
  - [Error Handling Strategies](#error-handling-strategies)
  - [Retry Logic](#retry-logic)
  - [Authentication Tokens](#authentication-tokens)
  - [TanStack Query Integration](#tanstack-query-integration)
- [Code Examples](#code-examples)
- [Interview Questions & Answers](#interview-questions--answers)
- [Best Practices Summary](#best-practices-summary)

---

## Overview

Networking is the backbone of most React Native applications. Whether you use the built-in `fetch` API or a library like Axios, understanding HTTP client configuration, interceptors, error handling, token management, and server-state libraries like TanStack Query is essential for building reliable, production-grade mobile apps.

This guide covers the networking patterns and interview topics you'll encounter from mid-level through senior React Native roles.

---

## Theory

### Networking in React Native

React Native provides the **same fetch and XMLHttpRequest APIs** as the browser, running on JavaScriptCore or Hermes. There is no `window` object, but global `fetch` is available.

Key considerations for mobile:

- **Network conditions vary** — Handle offline, slow, and intermittent connectivity.
- **Background/foreground transitions** — Requests may fail when app is backgrounded.
- **Certificate pinning** — Required for high-security apps (banking, healthcare).
- **Request cancellation** — Use `AbortController` to cancel in-flight requests on unmount.

### fetch API

Built-in, zero dependencies. Returns Promises. Requires manual JSON parsing and error checking (fetch doesn't reject on HTTP 4xx/5xx).

### Axios

Popular HTTP client with:

- Automatic JSON transform
- Request/response interceptors
- Timeout support
- Cancel tokens / AbortController
- Built-in XSRF protection

### Interceptors and Middleware

Interceptors run before requests or after responses. Common uses:

- Attach auth tokens to headers
- Refresh expired tokens on 401
- Log requests in development
- Transform response data globally
- Handle global error toasts

### Error Handling Strategies

Classify errors into:

1. **Network errors** — No connectivity, timeout, DNS failure
2. **HTTP errors** — 4xx client, 5xx server
3. **Parse errors** — Invalid JSON response
4. **Business logic errors** — 200 with `{ success: false }`

Use typed error classes and centralized error handlers.

### Retry Logic

Retry transient failures (5xx, network timeout) with **exponential backoff**:

```
delay = baseDelay * 2^attempt + jitter
```

Don't retry 4xx errors (except 429 rate limiting). Limit max retries (typically 3).

### Authentication Tokens

Common patterns:

- **Bearer token** in Authorization header
- **Refresh token rotation** — Silent refresh on 401, queue pending requests
- **Secure storage** — Keychain (iOS) / Keystore (Android), never AsyncStorage for tokens

### TanStack Query Integration

TanStack Query (React Query) manages **server state** — caching, background refetch, stale-while-revalidate, mutations, and optimistic updates. It replaces most manual fetch + useState + useEffect patterns for API data.

---

## Code Examples

### Typed fetch Wrapper

```typescript
interface ApiError {
  status: number;
  message: string;
  code?: string;
}

class HttpError extends Error {
  constructor(
    public status: number,
    message: string,
    public code?: string,
  ) {
    super(message);
    this.name = 'HttpError';
  }
}

interface RequestOptions extends RequestInit {
  timeout?: number;
}

async function request<T>(
  url: string,
  options: RequestOptions = {},
): Promise<T> {
  const { timeout = 10000, ...fetchOptions } = options;
  const controller = new AbortController();
  const timeoutId = setTimeout(() => controller.abort(), timeout);

  try {
    const response = await fetch(url, {
      ...fetchOptions,
      signal: controller.signal,
      headers: {
        'Content-Type': 'application/json',
        Accept: 'application/json',
        ...fetchOptions.headers,
      },
    });

    if (!response.ok) {
      const errorBody = await response.json().catch(() => ({}));
      throw new HttpError(
        response.status,
        errorBody.message ?? response.statusText,
        errorBody.code,
      );
    }

    return (await response.json()) as T;
  } catch (error) {
    if (error instanceof DOMException && error.name === 'AbortError') {
      throw new HttpError(408, 'Request timeout');
    }
    throw error;
  } finally {
    clearTimeout(timeoutId);
  }
}

// Usage
interface User {
  id: string;
  name: string;
  email: string;
}

export async function getUser(id: string): Promise<User> {
  return request<User>(`https://api.example.com/users/${id}`);
}
```

### Axios Client with Interceptors

```typescript
import axios, { AxiosError, InternalAxiosRequestConfig } from 'axios';
import { getAccessToken, refreshTokens, clearTokens } from './authStorage';

export const apiClient = axios.create({
  baseURL: 'https://api.example.com/v1',
  timeout: 15000,
  headers: { 'Content-Type': 'application/json' },
});

apiClient.interceptors.request.use(
  async (config: InternalAxiosRequestConfig) => {
    const token = await getAccessToken();
    if (token && config.headers) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error) => Promise.reject(error),
);

let isRefreshing = false;
let failedQueue: Array<{
  resolve: (token: string) => void;
  reject: (error: unknown) => void;
}> = [];

function processQueue(error: unknown, token: string | null = null): void {
  failedQueue.forEach(({ resolve, reject }) => {
    if (error) reject(error);
    else if (token) resolve(token);
  });
  failedQueue = [];
}

apiClient.interceptors.response.use(
  (response) => response,
  async (error: AxiosError) => {
    const originalRequest = error.config as InternalAxiosRequestConfig & {
      _retry?: boolean;
    };

    if (error.response?.status === 401 && !originalRequest._retry) {
      if (isRefreshing) {
        return new Promise((resolve, reject) => {
          failedQueue.push({
            resolve: (token: string) => {
              originalRequest.headers.Authorization = `Bearer ${token}`;
              resolve(apiClient(originalRequest));
            },
            reject,
          });
        });
      }

      originalRequest._retry = true;
      isRefreshing = true;

      try {
        const newToken = await refreshTokens();
        processQueue(null, newToken);
        originalRequest.headers.Authorization = `Bearer ${newToken}`;
        return apiClient(originalRequest);
      } catch (refreshError) {
        processQueue(refreshError, null);
        await clearTokens();
        return Promise.reject(refreshError);
      } finally {
        isRefreshing = false;
      }
    }

    return Promise.reject(error);
  },
);
```

### Retry Logic with Exponential Backoff

```typescript
interface RetryOptions {
  maxRetries?: number;
  baseDelayMs?: number;
  retryableStatuses?: number[];
}

async function fetchWithRetry<T>(
  fn: () => Promise<T>,
  options: RetryOptions = {},
): Promise<T> {
  const {
    maxRetries = 3,
    baseDelayMs = 1000,
    retryableStatuses = [408, 429, 500, 502, 503, 504],
  } = options;

  let lastError: unknown;

  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      return await fn();
    } catch (error) {
      lastError = error;
      const status = error instanceof HttpError ? error.status : 0;
      const isRetryable =
        status === 0 || retryableStatuses.includes(status);

      if (!isRetryable || attempt === maxRetries) break;

      const jitter = Math.random() * 500;
      const delay = baseDelayMs * Math.pow(2, attempt) + jitter;
      await new Promise((resolve) => setTimeout(resolve, delay));
    }
  }

  throw lastError;
}
```

### TanStack Query Integration

```typescript
import {
  QueryClient,
  QueryClientProvider,
  useQuery,
  useMutation,
  useQueryClient,
} from '@tanstack/react-query';
import { apiClient } from './apiClient';

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000,
      gcTime: 30 * 60 * 1000,
      retry: 2,
      refetchOnWindowFocus: true,
    },
  },
});

interface Post {
  id: string;
  title: string;
  body: string;
}

export function usePosts() {
  return useQuery({
    queryKey: ['posts'],
    queryFn: async () => {
      const { data } = await apiClient.get<Post[]>('/posts');
      return data;
    },
  });
}

export function useCreatePost() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async (newPost: Omit<Post, 'id'>) => {
      const { data } = await apiClient.post<Post>('/posts', newPost);
      return data;
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['posts'] });
    },
    onError: (error: AxiosError) => {
      console.error('Failed to create post:', error.message);
    },
  });
}

// App setup
export function AppProviders({ children }: { children: React.ReactNode }) {
  return (
    <QueryClientProvider client={queryClient}>
      {children}
    </QueryClientProvider>
  );
}
```

### Network Status Awareness

```typescript
import NetInfo from '@react-native-community/netinfo';
import { onlineManager } from '@tanstack/react-query';

onlineManager.setEventListener((setOnline) => {
  return NetInfo.addEventListener((state) => {
    setOnline(!!state.isConnected);
  });
});
```

---

## Interview Questions & Answers

### Q1: What are the differences between fetch and Axios in React Native?

**Answer:**

| Feature | fetch | Axios |
|---------|-------|-------|
| Bundle size | Zero (built-in) | ~13KB gzipped |
| JSON parsing | Manual (`response.json()`) | Automatic |
| Error on 4xx/5xx | No (must check `response.ok`) | Rejects promise |
| Interceptors | Not built-in | Built-in request/response |
| Timeout | Via AbortController | Built-in `timeout` option |
| Upload progress | Not supported | Supported |
| Cancel requests | AbortController | AbortController / CancelToken |
| Transform request/response | Manual | Built-in transforms |

**When to use fetch:** Minimal dependencies, simple API calls, small apps, or when bundle size is critical.

**When to use Axios:** Complex apps needing interceptors (auth refresh), consistent error handling, upload progress, or team familiarity.

Both work identically in React Native as in the browser — no polyfill needed for modern RN versions.

---

### Q2: Why doesn't fetch reject on HTTP error status codes, and how do you handle this?

**Answer:**

The fetch specification only rejects on **network-level failures** (no connection, CORS in browser, abort). HTTP 404 or 500 are considered "successful" deliveries — the server responded.

```typescript
const response = await fetch(url);

// Must explicitly check
if (!response.ok) {
  // response.status is 404, 500, etc.
  const error = await response.json().catch(() => ({}));
  throw new ApiError(response.status, error.message);
}

const data = await response.json();
```

This design allows reading error response bodies (validation errors, error codes). Always wrap fetch in a utility that:

1. Checks `response.ok`
2. Parses error body
3. Throws typed errors
4. Handles non-JSON responses (HTML error pages from proxies)

In Axios, this is handled automatically — 4xx/5xx reject the promise with `error.response` containing status and data.

---

### Q3: How do you implement token refresh with Axios interceptors?

**Answer:**

The **queue-based refresh pattern** prevents multiple simultaneous refresh calls when several requests fail with 401:

**Flow:**
1. Request fails with 401
2. If not already refreshing, call refresh endpoint
3. If already refreshing, queue the failed request
4. On refresh success, retry all queued requests with new token
5. On refresh failure, clear tokens and redirect to login

Key implementation details:

```typescript
let isRefreshing = false;
let failedQueue: Array<{ resolve: Function; reject: Function }> = [];

// Mark request to prevent infinite retry loop
originalRequest._retry = true;
```

**Pitfalls to mention in interviews:**
- **Infinite loop** — Mark retried requests with `_retry` flag; don't intercept the refresh endpoint itself.
- **Race conditions** — Queue concurrent 401s during refresh.
- **Token storage** — Store refresh token in Keychain, not AsyncStorage.
- **Logout on refresh failure** — Clear all tokens and reset navigation.

---

### Q4: How do you handle errors in a React Native API layer?

**Answer:**

Implement a **layered error handling strategy**:

**Layer 1 — HTTP client (fetch/Axios wrapper):**
```typescript
class ApiError extends Error {
  constructor(
    public status: number,
    public code: string,
    message: string,
    public isNetworkError = false,
  ) { super(message); }
}
```

**Layer 2 — Service/repository:**
```typescript
async function getProducts(): Promise<Product[]> {
  try {
    return await apiClient.get('/products');
  } catch (error) {
    if (error instanceof ApiError && error.status === 404) {
      return []; // Empty state, not an error
    }
    throw error;
  }
}
```

**Layer 3 — UI (React Query or component):**
```typescript
const { data, error, isError } = useQuery({
  queryKey: ['products'],
  queryFn: getProducts,
});

if (isError) {
  if (error.isNetworkError) return <OfflineBanner />;
  if (error.status === 403) return <UnauthorizedView />;
  return <ErrorView message={error.message} onRetry={refetch} />;
}
```

**Layer 4 — Global handler:**
- Toast/snackbar for transient errors
- Crash reporting (Sentry) for unexpected 5xx
- Offline banner via NetInfo listener

Never show raw error messages to users — map to user-friendly strings.

---

### Q5: How do you implement retry logic for failed API requests?

**Answer:**

Retry only **transient failures**:

| Retry? | Status/Error |
|--------|-------------|
| Yes | Network timeout, DNS failure, 408, 429, 5xx |
| No | 400, 401, 403, 404, 422 (client errors) |
| Maybe | 429 (respect Retry-After header) |

**Exponential backoff with jitter:**

```typescript
const delay = baseDelay * Math.pow(2, attempt) + Math.random() * 1000;
```

Jitter prevents **thundering herd** when many clients retry simultaneously.

**With TanStack Query:**

```typescript
useQuery({
  queryKey: ['data'],
  queryFn: fetchData,
  retry: (failureCount, error) => {
    if (error.status === 404) return false;
    return failureCount < 3;
  },
  retryDelay: (attempt) => Math.min(1000 * 2 ** attempt, 30000),
});
```

**With Axios:**

```typescript
import axiosRetry from 'axios-retry';
axiosRetry(apiClient, {
  retries: 3,
  retryDelay: axiosRetry.exponentialDelay,
  retryCondition: (error) =>
    axiosRetry.isNetworkOrIdempotentRequestError(error) ||
    (error.response?.status ?? 0) >= 500,
});
```

Only retry **idempotent** requests (GET, PUT, DELETE) automatically. POST retries need idempotency keys.

---

### Q6: How do you cancel in-flight requests when a component unmounts?

**Answer:**

Use **`AbortController`** (works with both fetch and Axios):

```typescript
useEffect(() => {
  const controller = new AbortController();

  async function loadData() {
    try {
      const data = await fetch(url, { signal: controller.signal });
      setData(await data.json());
    } catch (error) {
      if (error.name !== 'AbortError') {
        setError(error);
      }
    }
  }

  loadData();
  return () => controller.abort();
}, [url]);
```

**With TanStack Query** — Automatic cancellation:

```typescript
useQuery({
  queryKey: ['user', id],
  queryFn: ({ signal }) => fetchUser(id, signal),
});
```

React Query aborts queries when they become inactive (component unmounts or query key changes).

**Why it matters:** Without cancellation, unmounted components may call `setState` on stale responses, causing memory leaks and "Can't perform a React state update on an unmounted component" warnings.

---

### Q7: How does TanStack Query change how you architect networking in React Native?

**Answer:**

TanStack Query separates **server state** from **client state**:

| Concern | Without React Query | With React Query |
|---------|--------------------|--------------------|
| Loading state | Manual `useState` | `isLoading`, `isFetching` |
| Caching | Manual or none | Automatic with staleTime |
| Refetch | Manual useEffect | Background refetch, focus refetch |
| Deduplication | Manual | Automatic by queryKey |
| Pagination | Complex state | `useInfiniteQuery` |
| Mutations | Manual + invalidate | `useMutation` + `invalidateQueries` |
| Offline | Manual | Built-in with NetInfo integration |

**Architecture pattern:**

```
UI Component
  └── useQuery / useMutation (hooks)
        └── apiService (Axios/fetch functions)
              └── apiClient (interceptors, auth)
```

**Key concepts for interviews:**
- **queryKey** — Unique cache identifier (array)
- **staleTime** — How long data is fresh (no refetch)
- **gcTime** (formerly cacheTime) — How long inactive data stays in cache
- **Optimistic updates** — Update UI before server confirms
- **Prefetching** — Load data before navigation

React Query eliminates ~70% of boilerplate fetch/useEffect/useState code.

---

### Q8: How do you secure API communication in React Native?

**Answer:**

**Transport security:**
- Always use **HTTPS** — iOS ATS blocks HTTP by default
- **Certificate pinning** for high-security apps (react-native-ssl-pinning)
- Never disable SSL validation in production

**Token storage:**
```typescript
// Good — Keychain/Keystore
import * as Keychain from 'react-native-keychain';
await Keychain.setGenericPassword('token', accessToken);

// Bad — AsyncStorage (unencrypted, accessible on rooted devices)
await AsyncStorage.setItem('token', accessToken);
```

**Request security:**
- Attach tokens in `Authorization` header, not URL params
- Use short-lived access tokens (15-60 min) with refresh tokens
- Implement token rotation on refresh
- Clear tokens on logout and app uninstall

**Additional measures:**
- **ProGuard/R8** obfuscation on Android
- **Jailbreak/root detection** for sensitive apps
- **Request signing** (HMAC) for critical operations
- **Rate limiting** awareness (handle 429 gracefully)
- Never log tokens in production (strip from Flipper/Reactotron)

**API key handling:** Don't embed secret keys in the app binary — use a backend proxy. Client-side keys are extractable via reverse engineering.

---

## Best Practices Summary

| Practice | Reason |
|----------|--------|
| Wrap fetch/Axios in a typed API layer | Consistent error handling and typing |
| Use interceptors for auth tokens | DRY, centralized token management |
| Implement token refresh with request queue | Prevent race conditions on 401 |
| Use TanStack Query for server state | Caching, retry, loading states built-in |
| Cancel requests on unmount | Prevent memory leaks |
| Retry with exponential backoff + jitter | Handle transient failures gracefully |
| Store tokens in Keychain/Keystore | Secure credential storage |
| Integrate NetInfo with React Query | Pause/resume queries based on connectivity |
| Never trust client-side data | Validate on server; client validation is UX only |

---

**Navigation:** [← Navigation](navigation.md) | [Push Notifications →](push-notifications.md)
