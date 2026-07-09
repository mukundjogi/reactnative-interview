# Architecture Patterns in React Native

## Table of Contents

- [Why Architecture Matters in Mobile Apps](#why-architecture-matters-in-mobile-apps)
- [Clean Architecture Layers](#clean-architecture-layers)
- [MVVM in React Native](#mvvm-in-react-native)
- [Repository Pattern](#repository-pattern)
- [Feature-Based Folder Structure](#feature-based-folder-structure)
- [SOLID Principles in React Native](#solid-principles-in-react-native)
- [Error Boundaries](#error-boundaries)
- [Dependency Direction and Testing](#dependency-direction-and-testing)
- [Interview Questions & Answers](#interview-questions--answers)
- [Navigation](#navigation)

---

## Why Architecture Matters in Mobile Apps

React Native projects often start simple but grow into multi-team codebases with shared business logic, offline support, and platform-specific behavior. Without architectural boundaries:

- UI components accumulate API calls and storage logic
- Business rules scatter across screens
- Testing becomes impossible without mounting full navigation trees
- Refactoring one feature breaks unrelated screens

Good architecture **separates concerns**, **defines dependency direction**, and **enables testability** while staying pragmatic for mobile delivery timelines.

---

## Clean Architecture Layers

Clean Architecture (Uncle Bob) organizes code into concentric layers with dependencies pointing inward.

```
┌─────────────────────────────────────────┐
│  Presentation (Screens, Components)     │
├─────────────────────────────────────────┤
│  Application (Use Cases / Interactors)  │
├─────────────────────────────────────────┤
│  Domain (Entities, Business Rules)      │
├─────────────────────────────────────────┤
│  Data (Repositories, API, Storage)      │
└─────────────────────────────────────────┘
         ▲ dependencies flow inward ▲
```

### Domain Layer — Pure Business Logic

```typescript
// src/domain/entities/Product.ts
export interface Product {
  id: string;
  name: string;
  price: number;
  inStock: boolean;
}

// src/domain/repositories/ProductRepository.ts
export interface ProductRepository {
  getProducts(): Promise<Product[]>;
  getProductById(id: string): Promise<Product | null>;
}

// src/domain/usecases/GetProductsUseCase.ts
export class GetProductsUseCase {
  constructor(private readonly repository: ProductRepository) {}

  async execute(): Promise<Product[]> {
    const products = await this.repository.getProducts();
    return products.filter((p) => p.inStock);
  }
}
```

### Data Layer — Repository Implementation

```typescript
// src/data/datasources/ProductRemoteDataSource.ts
import { Product } from '../../domain/entities/Product';

export interface ProductRemoteDataSource {
  fetchProducts(): Promise<Product[]>;
}

export class ProductApiDataSource implements ProductRemoteDataSource {
  constructor(private readonly baseUrl: string) {}

  async fetchProducts(): Promise<Product[]> {
    const response = await fetch(`${this.baseUrl}/products`);
    if (!response.ok) throw new Error('Failed to fetch products');
    return response.json() as Promise<Product[]>;
  }
}

// src/data/repositories/ProductRepositoryImpl.ts
import { Product } from '../../domain/entities/Product';
import { ProductRepository } from '../../domain/repositories/ProductRepository';
import { ProductRemoteDataSource } from '../datasources/ProductRemoteDataSource';

export class ProductRepositoryImpl implements ProductRepository {
  constructor(private readonly remote: ProductRemoteDataSource) {}

  async getProducts(): Promise<Product[]> {
    return this.remote.fetchProducts();
  }

  async getProductById(id: string): Promise<Product | null> {
    const products = await this.getProducts();
    return products.find((p) => p.id === id) ?? null;
  }
}
```

### Presentation Layer — Hook / ViewModel

```typescript
// src/presentation/hooks/useProducts.ts
import { useCallback, useEffect, useState } from 'react';
import { Product } from '../../domain/entities/Product';
import { GetProductsUseCase } from '../../domain/usecases/GetProductsUseCase';

interface UseProductsResult {
  products: Product[];
  loading: boolean;
  error: string | null;
  refresh: () => Promise<void>;
}

export function useProducts(useCase: GetProductsUseCase): UseProductsResult {
  const [products, setProducts] = useState<Product[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  const load = useCallback(async () => {
    setLoading(true);
    setError(null);
    try {
      const result = await useCase.execute();
      setProducts(result);
    } catch (e) {
      setError(e instanceof Error ? e.message : 'Unknown error');
    } finally {
      setLoading(false);
    }
  }, [useCase]);

  useEffect(() => {
    load();
  }, [load]);

  return { products, loading, error, refresh: load };
}
```

---

## MVVM in React Native

**Model-View-ViewModel** maps cleanly to React Native:

| MVVM | React Native |
|------|--------------|
| **Model** | Domain entities + repositories |
| **View** | Screen components (JSX only) |
| **ViewModel** | Custom hooks exposing state + actions |

### MVVM Product Screen

```typescript
// src/features/products/viewmodels/useProductListViewModel.ts
import { useCallback, useMemo } from 'react';
import { useProducts } from '../../../presentation/hooks/useProducts';
import { GetProductsUseCase } from '../../../domain/usecases/GetProductsUseCase';
import { ProductRepositoryImpl } from '../../../data/repositories/ProductRepositoryImpl';
import { ProductApiDataSource } from '../../../data/datasources/ProductRemoteDataSource';

export function useProductListViewModel() {
  const useCase = useMemo(
    () =>
      new GetProductsUseCase(
        new ProductRepositoryImpl(
          new ProductApiDataSource('https://api.example.com'),
        ),
      ),
    [],
  );

  const { products, loading, error, refresh } = useProducts(useCase);

  const totalValue = useMemo(
    () => products.reduce((sum, p) => sum + p.price, 0),
    [products],
  );

  const onProductSelected = useCallback((id: string) => {
    // navigation handled via injected callback in real apps
    console.log('Navigate to product:', id);
  }, []);

  return {
    products,
    loading,
    error,
    totalValue,
    refresh,
    onProductSelected,
  };
}

// src/features/products/screens/ProductListScreen.tsx
import React from 'react';
import {
  ActivityIndicator,
  FlatList,
  Pressable,
  Text,
  View,
} from 'react-native';
import { useProductListViewModel } from '../viewmodels/useProductListViewModel';

export function ProductListScreen() {
  const vm = useProductListViewModel();

  if (vm.loading) return <ActivityIndicator />;
  if (vm.error) return <Text>Error: {vm.error}</Text>;

  return (
    <View style={{ flex: 1 }}>
      <Text>Total catalog value: ${vm.totalValue.toFixed(2)}</Text>
      <FlatList
        data={vm.products}
        keyExtractor={(item) => item.id}
        renderItem={({ item }) => (
          <Pressable onPress={() => vm.onProductSelected(item.id)}>
            <Text>{item.name} — ${item.price}</Text>
          </Pressable>
        )}
      />
    </View>
  );
}
```

The **View** contains no fetch logic. The **ViewModel hook** exposes everything the View needs. The **Model** layer handles data and business rules.

---

## Repository Pattern

The Repository pattern abstracts data sources behind a unified interface. Screens and use cases never know whether data comes from API, cache, or SQLite.

```typescript
// src/data/repositories/CachedProductRepository.ts
import { Product } from '../../domain/entities/Product';
import { ProductRepository } from '../../domain/repositories/ProductRepository';
import { ProductRemoteDataSource } from '../datasources/ProductRemoteDataSource';
import { ProductLocalDataSource } from '../datasources/ProductLocalDataSource';

export class CachedProductRepository implements ProductRepository {
  constructor(
    private readonly remote: ProductRemoteDataSource,
    private readonly local: ProductLocalDataSource,
  ) {}

  async getProducts(): Promise<Product[]> {
    try {
      const fresh = await this.remote.fetchProducts();
      await this.local.saveProducts(fresh);
      return fresh;
    } catch {
      return this.local.getProducts();
    }
  }

  async getProductById(id: string): Promise<Product | null> {
    const cached = await this.local.getProductById(id);
    if (cached) return cached;

    const products = await this.getProducts();
    return products.find((p) => p.id === id) ?? null;
  }
}
```

Benefits:
- **Single source of truth** for data access patterns
- **Easy mocking** in unit tests
- **Swap implementations** (mock API, offline-first) without changing UI

---

## Feature-Based Folder Structure

Organize by **feature**, not by technical type. Each feature owns its screens, hooks, components, and local types.

```
src/
├── app/                    # App entry, providers, navigation
│   ├── App.tsx
│   ├── navigation/
│   └── providers/
├── features/
│   ├── auth/
│   │   ├── screens/
│   │   ├── components/
│   │   ├── hooks/
│   │   └── types.ts
│   ├── products/
│   │   ├── screens/
│   │   ├── viewmodels/
│   │   └── components/
│   └── cart/
│       ├── screens/
│       └── store/
├── domain/                 # Shared business logic
│   ├── entities/
│   ├── repositories/
│   └── usecases/
├── data/                   # Shared data implementations
│   ├── datasources/
│   └── repositories/
└── shared/                 # Cross-feature utilities
    ├── components/
    ├── hooks/
    └── utils/
```

### Feature Module Rules

1. Features **import from** `domain`, `data`, and `shared` — not from sibling features directly
2. Cross-feature communication goes through **navigation**, **events**, or **shared state**
3. Keep feature folders **self-contained** for team ownership
4. Shared UI goes in `shared/components`; feature-specific UI stays in the feature

---

## SOLID Principles in React Native

### Single Responsibility (SRP)

Each module does one thing. A screen component renders UI; a hook manages state; a repository fetches data.

```typescript
// BAD — screen does everything
function ProductScreen() {
  const [data, setData] = useState([]);
  useEffect(() => { fetch('...').then(r => r.json()).then(setData); }, []);
  // 200 lines of UI + logic
}

// GOOD — separated concerns
function ProductScreen() {
  const { products, loading } = useProducts(useCase);
  return <ProductList products={products} loading={loading} />;
}
```

### Open/Closed (OCP)

Extend behavior without modifying existing code. Use interfaces and composition.

```typescript
interface PaymentProcessor {
  process(amount: number): Promise<PaymentResult>;
}

class StripeProcessor implements PaymentProcessor { /* ... */ }
class ApplePayProcessor implements PaymentProcessor { /* ... */ }

class CheckoutService {
  constructor(private processor: PaymentProcessor) {}
  checkout(amount: number) { return this.processor.process(amount); }
}
```

### Liskov Substitution (LSP)

Implementations must honor interface contracts. Any `ProductRepository` implementation should behave predictably.

### Interface Segregation (ISP)

Split large interfaces into focused ones.

```typescript
interface ReadableProductStore {
  getProducts(): Promise<Product[]>;
}

interface WritableProductStore {
  saveProducts(products: Product[]): Promise<void>;
}
```

### Dependency Inversion (DIP)

High-level modules depend on abstractions, not concretions. Inject repositories via context or DI container.

```typescript
// src/app/providers/RepositoryProvider.tsx
import React, { createContext, useContext } from 'react';
import { ProductRepository } from '../../domain/repositories/ProductRepository';

const ProductRepositoryContext = createContext<ProductRepository | null>(null);

export function RepositoryProvider({
  productRepository,
  children,
}: {
  productRepository: ProductRepository;
  children: React.ReactNode;
}) {
  return (
    <ProductRepositoryContext.Provider value={productRepository}>
      {children}
    </ProductRepositoryContext.Provider>
  );
}

export function useProductRepository(): ProductRepository {
  const repo = useContext(ProductRepositoryContext);
  if (!repo) throw new Error('ProductRepository not provided');
  return repo;
}
```

---

## Error Boundaries

React error boundaries catch JavaScript errors in child component trees and display fallback UI instead of crashing the entire app.

```typescript
import React, { Component, ErrorInfo, ReactNode } from 'react';
import { Pressable, StyleSheet, Text, View } from 'react-native';

interface Props {
  children: ReactNode;
  fallback?: ReactNode;
  onError?: (error: Error, info: ErrorInfo) => void;
}

interface State {
  hasError: boolean;
  error: Error | null;
}

export class ScreenErrorBoundary extends Component<Props, State> {
  state: State = { hasError: false, error: null };

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, info: ErrorInfo): void {
    this.props.onError?.(error, info);
    // Send to crash reporting: Sentry.captureException(error)
  }

  handleRetry = () => {
    this.setState({ hasError: false, error: null });
  };

  render() {
    if (this.state.hasError) {
      return (
        this.props.fallback ?? (
          <View style={styles.container}>
            <Text style={styles.title}>Something went wrong</Text>
            <Text style={styles.message}>{this.state.error?.message}</Text>
            <Pressable style={styles.button} onPress={this.handleRetry}>
              <Text style={styles.buttonText}>Try Again</Text>
            </Pressable>
          </View>
        )
      );
    }
    return this.props.children;
  }
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', alignItems: 'center', padding: 24 },
  title: { fontSize: 20, fontWeight: '600', marginBottom: 8 },
  message: { color: '#666', textAlign: 'center', marginBottom: 16 },
  button: { backgroundColor: '#2563eb', padding: 12, borderRadius: 8 },
  buttonText: { color: '#fff' },
});
```

### Error Boundary Placement Strategy

```typescript
// Wrap individual screens, not just root
<Stack.Screen name="Checkout">
  {() => (
    <ScreenErrorBoundary onError={logToSentry}>
      <CheckoutScreen />
    </ScreenErrorBoundary>
  )}
</Stack.Screen>
```

Error boundaries do **not** catch:
- Errors in event handlers (use try/catch)
- Async errors (handle in promises)
- Native module crashes (use crash reporting)

---

## Dependency Direction and Testing

Clean architecture enables isolated testing:

```typescript
// __tests__/GetProductsUseCase.test.ts
import { GetProductsUseCase } from '../domain/usecases/GetProductsUseCase';
import { ProductRepository } from '../domain/repositories/ProductRepository';
import { Product } from '../domain/entities/Product';

const mockProducts: Product[] = [
  { id: '1', name: 'Widget', price: 9.99, inStock: true },
  { id: '2', name: 'Gadget', price: 19.99, inStock: false },
];

const mockRepository: ProductRepository = {
  getProducts: jest.fn().mockResolvedValue(mockProducts),
  getProductById: jest.fn(),
};

describe('GetProductsUseCase', () => {
  it('returns only in-stock products', async () => {
    const useCase = new GetProductsUseCase(mockRepository);
    const result = await useCase.execute();
    expect(result).toHaveLength(1);
    expect(result[0].name).toBe('Widget');
  });
});
```

---

## Interview Questions & Answers

### Q1: Explain Clean Architecture layers and how they apply to React Native.

**Answer:**

Clean Architecture divides an app into four layers with inward dependency flow:

1. **Domain** — Entities and business rules with zero framework imports. Pure TypeScript interfaces and use cases.
2. **Data** — Repository implementations, API clients, local storage. Implements domain interfaces.
3. **Application** — Use cases orchestrating domain logic (can live inside domain folder in RN projects).
4. **Presentation** — React Native screens, components, and ViewModel hooks.

React Native screens should never call `fetch()` directly. They invoke use cases through hooks. This keeps business logic testable without rendering components and allows swapping data sources (REST → GraphQL) without touching UI.

The key rule: **inner layers never import from outer layers.**

---

### Q2: How do you implement MVVM in React Native?

**Answer:**

MVVM maps naturally to React Native conventions:

- **Model** — Domain entities, repositories, and use cases
- **View** — Functional screen components that only render UI based on props/hook return values
- **ViewModel** — Custom hooks (e.g., `useProductListViewModel`) exposing:
  - Observable state (`products`, `loading`, `error`)
  - Commands/actions (`refresh`, `onProductSelected`)
  - Derived values (`totalValue`)

The View calls `const vm = useProductListViewModel()` and binds to `vm.products`, `vm.loading`, etc. Navigation and side effects are injected into the ViewModel hook, keeping the View declarative.

This is more idiomatic in RN than Android-style ViewModel classes because hooks already provide lifecycle-aware state management.

---

### Q3: What is the Repository pattern and why use it?

**Answer:**

A Repository mediates between the domain and data layers, providing a **collection-like interface** for accessing domain objects. The domain defines `ProductRepository` interface; the data layer implements it with API + cache + database.

Benefits:
- **Abstraction** — Use cases don't know about fetch, Axios, or MMKV
- **Caching strategy** — Implement offline-first in one place
- **Testability** — Mock repository in use case tests
- **Flexibility** — Swap REST for GraphQL without changing 20 screens

Anti-pattern: having each screen call API endpoints directly, leading to duplicated error handling, inconsistent caching, and untestable UI.

---

### Q4: Describe a feature-based folder structure for a large React Native app.

**Answer:**

Organize by **business feature**, not technical layer at the top level:

```
features/auth/, features/products/, features/checkout/
```

Each feature contains its own `screens/`, `components/`, `hooks/`, and optionally feature-local state. Shared domain logic lives in `domain/`, shared infrastructure in `data/`, and reusable UI in `shared/`.

Rules:
- No direct imports between features (use navigation or shared events)
- Teams own features end-to-end
- New features add folders, not scattered files across `components/`, `screens/`, `services/`

Compare with **layer-first** structure (`/screens`, `/services`, `/components`) which becomes unnavigable at 100+ files because related code is spread across the codebase.

---

### Q5: How do you apply SOLID principles in React Native development?

**Answer:**

- **SRP** — Screens render; hooks manage state; repositories fetch. Don't combine all three.
- **OCP** — Define `PaymentProcessor` interface; add Apple Pay without modifying checkout flow.
- **LSP** — Any `ProductRepository` implementation must satisfy the contract (return types, error behavior).
- **ISP** — Split `UserRepository` into `AuthRepository` + `ProfileRepository` if consumers only need subsets.
- **DIP** — Inject repositories via React Context or Inversify; ViewModels depend on interfaces, not `AxiosProductApi`.

SOLID in RN is about **maintainability at scale** — small apps can be pragmatic, but teams hiring senior engineers expect these patterns for codebases with 50+ screens.

---

### Q6: What are error boundaries and where should you place them?

**Answer:**

Error boundaries are React class components (or libraries like `react-error-boundary`) that catch rendering errors in their child tree and show fallback UI.

Place them at:
- **Individual screen level** — One broken widget doesn't crash the app
- **Critical feature boundaries** — Checkout, payment flows
- **Root level** — Last-resort catch-all with "restart app" option

They do **not** catch event handler errors, async promise rejections, or native crashes. Complement with:
- try/catch in async handlers
- Global promise rejection handlers
- Sentry/Crashlytics for native and JS crashes

In React Native, a white screen of death is unacceptable — error boundaries are essential for production resilience.

---

### Q7: How do use cases differ from services in React Native architecture?

**Answer:**

**Use cases** represent single business operations with explicit intent: `GetProductsUseCase`, `AddToCartUseCase`, `LoginUseCase`. Each has one `execute()` method and encapsulates one workflow.

**Services** are often grab-bag modules (`UserService`, `ApiService`) that grow unbounded with dozens of unrelated methods.

Use cases advantages:
- **Testable** — One test file per business operation
- **Discoverable** — New developers find `domain/usecases/` and understand app capabilities
- **Composable** — Complex flows compose multiple use cases

In React Native, invoke use cases from ViewModel hooks, not from components directly.

---

### Q8: How do you prevent architecture from becoming over-engineered in React Native?

**Answer:**

Apply **pragmatic Clean Architecture**:

1. **Start simple** — Hooks + direct API calls for MVPs; introduce repositories when you have 3+ data sources or need offline support.
2. **Add layers when pain appears** — Duplicate fetch logic across screens? Extract repository. Untestable business rules? Extract use cases.
3. **Don't abstract prematurely** — One API endpoint doesn't need a repository interface with three implementations.
4. **Co-locate when small** — Feature folder can contain its own repository until shared across features.
5. **Conventions over configuration** — Document when to create use cases vs simple hooks.

Architecture serves **team velocity and quality**, not academic purity. Senior engineers balance patterns with delivery deadlines.

---

## Navigation

**Previous:** [Animations](animations.md)

**Next:** [Publishing](publishing.md)
