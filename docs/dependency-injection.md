# Dependency Injection

**Navigation:** [← Upgrading React Native](upgrading-react-native.md) | [Testing →](testing.md)

---

## Table of Contents

- [Overview](#overview)
- [Theory](#theory)
  - [What is Dependency Injection](#what-is-dependency-injection)
  - [Manual DI](#manual-di)
  - [Service Locator Pattern](#service-locator-pattern)
  - [Inversify Container](#inversify-container)
  - [React Context as DI](#react-context-as-di)
  - [Testing with DI](#testing-with-di)
- [Code Examples](#code-examples)
- [Interview Questions & Answers](#interview-questions--answers)
- [Best Practices Summary](#best-practices-summary)

---

## Overview

Dependency Injection (DI) is a design pattern where objects receive their dependencies from external sources rather than creating them internally. In React Native, DI improves testability, modularity, and maintainability by decoupling business logic from concrete implementations. This is especially valuable for swapping API clients, storage backends, and analytics providers across environments.

This guide covers DI patterns from manual constructor injection to Inversify containers and React Context, with a focus on testing strategies.

---

## Theory

### What is Dependency Injection

DI follows the **Inversion of Control (IoC)** principle — instead of a class fetching its own dependencies, dependencies are "injected" from outside:

```typescript
// Without DI — tightly coupled
class UserService {
  private api = new AxiosApiClient(); // hardcoded dependency
}

// With DI — loosely coupled
class UserService {
  constructor(private api: ApiClient) {} // injected dependency
}
```

**Three DI styles:**
1. **Constructor injection** — Dependencies passed via constructor (preferred)
2. **Property injection** — Dependencies set as properties after construction
3. **Method injection** — Dependencies passed to specific methods

### Manual DI

The simplest approach — pass dependencies explicitly through constructors and component props. No library needed. Works well for small-to-medium apps.

### Service Locator Pattern

A central registry that provides dependencies on demand. Simpler than full DI containers but considered an anti-pattern by some because it hides dependencies (not visible in constructor signatures).

### Inversify Container

A full IoC container for TypeScript using decorators and reflection metadata. Supports singleton, transient, and scoped lifetimes. Ideal for large apps with many services and complex dependency graphs.

### React Context as DI

React Context can serve as a lightweight DI mechanism — provide services via Context Provider and consume with hooks. Natural fit for React Native but limited to React component tree scope.

### Testing with DI

DI's primary benefit is **testability** — inject mock implementations in tests:

```typescript
// Production
const userService = new UserService(productionApiClient);

// Test
const userService = new UserService(mockApiClient);
```

---

## Code Examples

### Manual DI with Interfaces

```typescript
// interfaces/ApiClient.ts
export interface ApiClient {
  get<T>(url: string): Promise<T>;
  post<T>(url: string, data: unknown): Promise<T>;
}

export interface StorageService {
  get(key: string): Promise<string | null>;
  set(key: string, value: string): Promise<void>;
}

export interface AnalyticsService {
  trackEvent(name: string, properties?: Record<string, unknown>): void;
}

// services/UserService.ts
export class UserService {
  constructor(
    private api: ApiClient,
    private storage: StorageService,
    private analytics: AnalyticsService,
  ) {}

  async getProfile(userId: string): Promise<UserProfile> {
    this.analytics.trackEvent('profile_view', { userId });
    const cached = await this.storage.get(`profile_${userId}`);
    if (cached) return JSON.parse(cached) as UserProfile;

    const profile = await this.api.get<UserProfile>(`/users/${userId}`);
    await this.storage.set(`profile_${userId}`, JSON.stringify(profile));
    return profile;
  }
}

interface UserProfile {
  id: string;
  name: string;
  email: string;
}
```

### Service Locator Implementation

```typescript
// di/ServiceLocator.ts
type ServiceFactory<T> = () => T;

class ServiceLocator {
  private services = new Map<string, unknown>();
  private factories = new Map<string, ServiceFactory<unknown>>();

  register<T>(token: string, factory: ServiceFactory<T>): void {
    this.factories.set(token, factory);
  }

  registerInstance<T>(token: string, instance: T): void {
    this.services.set(token, instance);
  }

  resolve<T>(token: string): T {
    if (this.services.has(token)) {
      return this.services.get(token) as T;
    }

    const factory = this.factories.get(token);
    if (!factory) {
      throw new Error(`Service '${token}' not registered`);
    }

    const instance = factory();
    this.services.set(token, instance);
    return instance as T;
  }

  reset(): void {
    this.services.clear();
  }
}

export const locator = new ServiceLocator();

// Registration (app startup)
locator.register('ApiClient', () => new AxiosApiClient('https://api.example.com'));
locator.register('StorageService', () => new MMKVStorageService());
locator.register('AnalyticsService', () => new FirebaseAnalytics());

locator.register('UserService', () =>
  new UserService(
    locator.resolve('ApiClient'),
    locator.resolve('StorageService'),
    locator.resolve('AnalyticsService'),
  ),
);

// Usage
const userService = locator.resolve<UserService>('UserService');
```

### Inversify Container Setup

```typescript
// di/types.ts
export const TYPES = {
  ApiClient: Symbol.for('ApiClient'),
  StorageService: Symbol.for('StorageService'),
  AnalyticsService: Symbol.for('AnalyticsService'),
  UserService: Symbol.for('UserService'),
  AuthService: Symbol.for('AuthService'),
} as const;

// di/container.ts
import { Container } from 'inversify';
import 'reflect-metadata';
import { TYPES } from './types';

const container = new Container({ defaultScope: 'Singleton' });

container.bind<ApiClient>(TYPES.ApiClient).to(AxiosApiClient);
container.bind<StorageService>(TYPES.StorageService).to(MMKVStorageService);
container.bind<AnalyticsService>(TYPES.AnalyticsService).to(FirebaseAnalytics);
container.bind<UserService>(TYPES.UserService).to(UserService);
container.bind<AuthService>(TYPES.AuthService).to(AuthService);

export { container };

// services/UserService.ts (with Inversify)
import { injectable, inject } from 'inversify';

@injectable()
export class UserService {
  constructor(
    @inject(TYPES.ApiClient) private api: ApiClient,
    @inject(TYPES.StorageService) private storage: StorageService,
    @inject(TYPES.AnalyticsService) private analytics: AnalyticsService,
  ) {}

  async getProfile(userId: string): Promise<UserProfile> {
    return this.api.get(`/users/${userId}`);
  }
}
```

### React Context as DI Container

```typescript
// di/ServiceContext.tsx
import React, { createContext, useContext } from 'react';

interface Services {
  userService: UserService;
  authService: AuthService;
  analyticsService: AnalyticsService;
}

const ServiceContext = createContext<Services | null>(null);

interface ServiceProviderProps {
  services: Services;
  children: React.ReactNode;
}

export function ServiceProvider({ services, children }: ServiceProviderProps): React.JSX.Element {
  return (
    <ServiceContext.Provider value={services}>
      {children}
    </ServiceContext.Provider>
  );
}

export function useServices(): Services {
  const context = useContext(ServiceContext);
  if (!context) {
    throw new Error('useServices must be used within ServiceProvider');
  }
  return context;
}

export function useUserService(): UserService {
  return useServices().userService;
}

// App setup
function createProductionServices(): Services {
  const apiClient = new AxiosApiClient('https://api.example.com');
  const storage = new MMKVStorageService();
  const analytics = new FirebaseAnalytics();

  return {
    userService: new UserService(apiClient, storage, analytics),
    authService: new AuthService(apiClient, storage),
    analyticsService: analytics,
  };
}

export function App(): React.JSX.Element {
  const services = useMemo(() => createProductionServices(), []);

  return (
    <ServiceProvider services={services}>
      <NavigationContainer>
        <RootNavigator />
      </NavigationContainer>
    </ServiceProvider>
  );
}
```

### Testing with DI — Mock Injection

```typescript
// __tests__/UserService.test.ts
import { UserService } from '../services/UserService';
import type { ApiClient, StorageService, AnalyticsService } from '../interfaces';

function createMockApiClient(overrides?: Partial<ApiClient>): ApiClient {
  return {
    get: jest.fn().mockResolvedValue({ id: '1', name: 'Test User', email: 'test@example.com' }),
    post: jest.fn().mockResolvedValue({}),
    ...overrides,
  };
}

function createMockStorage(): StorageService {
  const store = new Map<string, string>();
  return {
    get: jest.fn((key) => Promise.resolve(store.get(key) ?? null)),
    set: jest.fn((key, value) => { store.set(key, value); return Promise.resolve(); }),
  };
}

function createMockAnalytics(): AnalyticsService {
  return {
    trackEvent: jest.fn(),
  };
}

describe('UserService', () => {
  let userService: UserService;
  let mockApi: ApiClient;
  let mockStorage: StorageService;
  let mockAnalytics: AnalyticsService;

  beforeEach(() => {
    mockApi = createMockApiClient();
    mockStorage = createMockStorage();
    mockAnalytics = createMockAnalytics();
    userService = new UserService(mockApi, mockStorage, mockAnalytics);
  });

  it('should fetch profile from API when not cached', async () => {
    const profile = await userService.getProfile('1');

    expect(mockApi.get).toHaveBeenCalledWith('/users/1');
    expect(profile.name).toBe('Test User');
    expect(mockAnalytics.trackEvent).toHaveBeenCalledWith('profile_view', { userId: '1' });
  });

  it('should return cached profile when available', async () => {
    const cached = { id: '1', name: 'Cached User', email: 'cached@example.com' };
    await mockStorage.set('profile_1', JSON.stringify(cached));

    const profile = await userService.getProfile('1');

    expect(mockApi.get).not.toHaveBeenCalled();
    expect(profile.name).toBe('Cached User');
  });
});
```

### Test Provider with Mock Services

```typescript
// __tests__/testUtils.tsx
import React from 'react';
import { render, RenderOptions } from '@testing-library/react-native';
import { ServiceProvider } from '../di/ServiceContext';

function createTestServices(overrides?: Partial<Services>): Services {
  const defaults: Services = {
    userService: new UserService(createMockApiClient(), createMockStorage(), createMockAnalytics()),
    authService: new AuthService(createMockApiClient(), createMockStorage()),
    analyticsService: createMockAnalytics(),
  };
  return { ...defaults, ...overrides };
}

function renderWithServices(
  ui: React.ReactElement,
  services?: Partial<Services>,
  options?: RenderOptions,
) {
  const testServices = createTestServices(services);
  return render(
    <ServiceProvider services={testServices}>{ui}</ServiceProvider>,
    options,
  );
}

export { renderWithServices, createTestServices };
```

---

## Interview Questions & Answers

### Q1: What is Dependency Injection, and why does it matter in React Native?

**Answer:**

Dependency Injection is a pattern where a class receives its dependencies from external sources rather than creating them internally. It implements the **Inversion of Control (IoC)** principle.

**Without DI:**
```typescript
class OrderService {
  private api = new AxiosApiClient();       // hardcoded
  private analytics = new FirebaseAnalytics(); // hardcoded
}
```

**With DI:**
```typescript
class OrderService {
  constructor(
    private api: ApiClient,
    private analytics: AnalyticsService,
  ) {}
}
```

**Why it matters in React Native:**

1. **Testability** — Swap real API clients with mocks in unit tests
2. **Environment switching** — Different implementations for dev/staging/prod
3. **Modularity** — Services are independent, reusable units
4. **Maintainability** — Change implementations without modifying consumers
5. **Platform differences** — Inject iOS/Android-specific implementations

React Native apps naturally accumulate services (API, storage, analytics, auth, notifications). Without DI, these become tightly coupled singletons that are difficult to test and refactor.

---

### Q2: Compare manual DI, service locator, and DI container approaches.

**Answer:**

| Aspect | Manual DI | Service Locator | DI Container (Inversify) |
|--------|-----------|----------------|-------------------------|
| Complexity | Low | Medium | High |
| Dependencies visible | Yes (constructor) | No (hidden lookup) | Yes (decorators) |
| Boilerplate | Moderate | Low | Low (after setup) |
| Testability | Excellent | Good | Excellent |
| Lifetime management | Manual | Manual | Built-in (singleton, transient) |
| Best for | Small-medium apps | Medium apps | Large/enterprise apps |
| Learning curve | Minimal | Low | Moderate (decorators, symbols) |

**Manual DI** — Pass dependencies through constructors. Best for most React Native apps under 50 screens.

**Service Locator** — Central registry: `locator.resolve('UserService')`. Convenient but hides dependencies — you can't tell what a class needs by reading its constructor.

**DI Container** — Full IoC with automatic dependency resolution, lifetime scopes, and decorator-based registration. Worth the setup cost for apps with 10+ services and complex dependency graphs.

**Recommendation for interviews:** Start with manual DI + React Context. Introduce Inversify only when the dependency graph becomes unwieldy. Avoid service locator in new code — it's considered an anti-pattern by the DI community.

---

### Q3: How do you use React Context as a DI mechanism?

**Answer:**

React Context naturally serves as a DI container within the React tree:

**1. Define a services interface:**
```typescript
interface Services {
  userService: UserService;
  authService: AuthService;
}
```

**2. Create Context and Provider:**
```typescript
const ServiceContext = createContext<Services | null>(null);

export function ServiceProvider({ services, children }) {
  return (
    <ServiceContext.Provider value={services}>
      {children}
    </ServiceContext.Provider>
  );
}
```

**3. Create typed hooks:**
```typescript
export function useUserService(): UserService {
  return useContext(ServiceContext)!.userService;
}
```

**4. Wire up in App root:**
```typescript
const services = createProductionServices();
<ServiceProvider services={services}>
  <App />
</ServiceProvider>
```

**5. Override in tests:**
```typescript
const mockServices = { userService: mockUserService, ... };
<ServiceProvider services={mockServices}>
  <ComponentUnderTest />
</ServiceProvider>
```

**Advantages:**
- Native React pattern — no external library
- Scoped to component tree
- Easy test overrides via Provider props
- Works with React DevTools

**Limitations:**
- Only accessible within React component tree (not in standalone modules)
- No automatic dependency resolution
- No lifetime management (singleton vs transient)
- Can cause re-renders if services object isn't memoized

---

### Q4: How does Inversify work in a React Native project?

**Answer:**

Inversify is a TypeScript IoC container using decorators and Symbol-based tokens:

**Setup requirements:**
```bash
npm install inversify reflect-metadata
```

**tsconfig.json:**
```json
{
  "compilerOptions": {
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}
```

**Registration:**
```typescript
container.bind<ApiClient>(TYPES.ApiClient).to(AxiosApiClient).inSingletonScope();
container.bind<UserService>(TYPES.UserService).to(UserService);
```

**Consumption:**
```typescript
@injectable()
class ProfileScreen {
  constructor(@inject(TYPES.UserService) private userService: UserService) {}
}
```

**Integration with React Native:**

Inversify works outside the React tree. Bridge it to React via Context:

```typescript
function createServices(): Services {
  return {
    userService: container.get(TYPES.UserService),
    authService: container.get(TYPES.AuthService),
  };
}

// Provide to React tree
<ServiceProvider services={createServices()}>
  <App />
</ServiceProvider>
```

**Lifetime scopes:**
- `inSingletonScope()` — One instance for app lifetime
- `inTransientScope()` — New instance every resolve
- `inRequestScope()` — One instance per resolution context

**Challenges in RN:** Decorator support requires Babel plugin configuration. Metro bundler needs `reflect-metadata` imported at app entry point.

---

### Q5: How do you test services and components with dependency injection?

**Answer:**

DI makes testing straightforward by enabling mock injection at any layer:

**Unit testing services:**

```typescript
describe('UserService', () => {
  it('caches profile after fetch', async () => {
    const mockApi = { get: jest.fn().mockResolvedValue(mockProfile) };
    const mockStorage = { get: jest.fn(), set: jest.fn() };
    const mockAnalytics = { trackEvent: jest.fn() };

    const service = new UserService(mockApi, mockStorage, mockAnalytics);
    await service.getProfile('1');

    expect(mockStorage.set).toHaveBeenCalledWith('profile_1', expect.any(String));
  });
});
```

**Testing React components with DI:**

```typescript
function renderWithMocks(overrides?: Partial<Services>) {
  const services = createTestServices(overrides);
  return render(
    <ServiceProvider services={services}>
      <ProfileScreen userId="1" />
    </ServiceProvider>,
  );
}

it('shows loading state', () => {
  const slowService = {
    getProfile: jest.fn().mockReturnValue(new Promise(() => {})),
  };
  const { getByTestId } = renderWithMocks({
    userService: slowService as UserService,
  });
  expect(getByTestId('loading-spinner')).toBeTruthy();
});
```

**Testing with Inversify:**

```typescript
const testContainer = new Container();
testContainer.bind(TYPES.ApiClient).toConstantValue(mockApiClient);
testContainer.bind(TYPES.UserService).to(UserService);

const userService = testContainer.get<UserService>(TYPES.UserService);
```

**Key testing principles:**
- Mock at the **interface boundary**, not internal methods
- One mock per test — reset in `beforeEach`
- Test behavior, not implementation details
- Use `renderWithServices` helper consistently across component tests

---

### Q6: What are common DI anti-patterns in React Native?

**Answer:**

**1. God Container — Registering everything as singleton:**
```typescript
// Bad — one massive container with 50+ services
container.bind(TYPES.Everything).to(EverythingService);
```
Split into feature-scoped modules.

**2. Service Locator in components:**
```typescript
// Bad — hidden dependency
function ProfileScreen() {
  const userService = locator.resolve('UserService');
}
```
Use Context hooks or constructor injection instead.

**3. Injecting React components/hooks into services:**
Services should be framework-agnostic. Don't pass `navigation` or `dispatch` to services.

**4. Over-engineering small apps:**
A 5-screen app doesn't need Inversify. Manual DI with Context is sufficient.

**5. Not memoizing services in Context:**
```typescript
// Bad — new services every render
<ServiceProvider services={createServices()}>

// Good — stable reference
const services = useMemo(() => createServices(), []);
<ServiceProvider services={services}>
```

**6. Circular dependencies:**
```typescript
// UserService depends on AuthService which depends on UserService
```
Fix with: interface extraction, lazy injection, or event-based decoupling.

**7. Testing production services:**
Always create fresh mock services per test. Never mutate shared singleton state between tests.

---

### Q7: How do you structure DI in a feature-based React Native architecture?

**Answer:**

Organize DI per feature module with a root composition layer:

```
src/
├── core/
│   ├── di/
│   │   ├── container.ts        # Root Inversify container
│   │   ├── types.ts            # Symbol tokens
│   │   └── ServiceContext.tsx   # React Context bridge
│   └── interfaces/
│       ├── ApiClient.ts
│       └── StorageService.ts
├── features/
│   ├── auth/
│   │   ├── services/
│   │   │   └── AuthService.ts
│   │   ├── hooks/
│   │   │   └── useAuth.ts
│   │   └── di/
│   │       └── authModule.ts   # Feature DI registration
│   ├── profile/
│   │   ├── services/
│   │   │   └── UserService.ts
│   │   └── di/
│   │       └── profileModule.ts
│   └── orders/
│       └── ...
└── app/
    └── App.tsx                  # Wire everything together
```

**Feature module registration:**

```typescript
// features/auth/di/authModule.ts
export function registerAuthModule(container: Container): void {
  container.bind(TYPES.AuthService).to(AuthService).inSingletonScope();
  container.bind(TYPES.TokenStorage).to(SecureTokenStorage).inSingletonScope();
}

// core/di/container.ts
registerAuthModule(container);
registerProfileModule(container);
registerOrdersModule(container);
```

**Feature hook pattern:**

```typescript
// features/auth/hooks/useAuth.ts
export function useAuth() {
  const { authService } = useServices();
  // ... state and actions using authService
}
```

**Benefits:**
- Features are self-contained with their own services
- Easy to add/remove features
- Test each feature module independently
- Clear dependency boundaries between features

---

## Best Practices Summary

| Practice | Reason |
|----------|--------|
| Depend on interfaces, not implementations | Enables swapping and mocking |
| Use constructor injection | Dependencies are explicit and required |
| Start with manual DI + Context | Sufficient for most RN apps |
| Create test helpers (renderWithServices) | Consistent test setup |
| Memoize services in Provider | Prevent unnecessary re-renders |
| Keep services framework-agnostic | No React/navigation imports in services |
| One container composition root | Single place to wire dependencies |
| Use feature modules for large apps | Contain dependency registration per feature |

---

**Navigation:** [← Upgrading React Native](upgrading-react-native.md) | [Testing →](testing.md)
