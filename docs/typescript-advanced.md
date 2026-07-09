# Advanced TypeScript for React Native

## Table of Contents

- [type vs interface](#type-vs-interface)
- [Union Types vs Enums](#union-types-vs-enums)
- [Discriminated Unions](#discriminated-unions)
- [Type Narrowing & Type Guards](#type-narrowing--type-guards)
- [as const and satisfies](#as-const-and-satisfies)
- [tsconfig for React Native](#tsconfig-for-react-native)
- [Typing React Navigation](#typing-react-navigation)
- [Typing Native Modules & Expo](#typing-native-modules--expo)
- [React.FC — Use or Avoid?](#reactfc--use-or-avoid)
- [Interview Questions & Answers](#interview-questions--answers)

Modern React Native teams default to **TypeScript**. Interviews increasingly test not just JavaScript basics but how you model domain types, configure strict mode, and type navigation, APIs, and native bridges safely.

---

## type vs interface

Both describe object shapes, but they behave differently in important ways.

```typescript
// interface — extendable, mergeable, ideal for public object contracts
interface User {
  id: string;
  name: string;
}

interface User {
  email: string; // Declaration merging — both fields combine
}

interface Admin extends User {
  role: 'admin';
}

// type — unions, intersections, primitives, tuples, mapped types
type UserId = string;
type Status = 'idle' | 'loading' | 'success' | 'error';

type ApiResult<T> =
  | { status: 'success'; data: T }
  | { status: 'error'; message: string };

type UserWithMeta = User & { lastLogin: Date };
```

| Feature | `interface` | `type` |
|---------|-------------|--------|
| Object shapes | ✅ Preferred | ✅ Works |
| Union types | ❌ | ✅ |
| Declaration merging | ✅ | ❌ |
| `extends` | ✅ | Use `&` intersection |
| Mapped / conditional types | ❌ | ✅ |
| React component props | ✅ Common convention | ✅ Also fine |

**React Native convention:** Use `interface` for component props and domain entities. Use `type` for unions, API results, navigation param lists, and utility aliases.

---

## Union Types vs Enums

```typescript
// ✅ Preferred in modern RN — string union (tree-shakeable, no runtime cost)
type Theme = 'light' | 'dark' | 'system';

type OrderStatus = 'pending' | 'shipped' | 'delivered' | 'cancelled';

function getStatusColor(status: OrderStatus): string {
  switch (status) {
    case 'pending': return '#FFA500';
    case 'shipped': return '#007AFF';
    case 'delivered': return '#34C759';
    case 'cancelled': return '#FF3B30';
  }
}

// ⚠️ const enum — inlined at compile time, no runtime object
const enum Direction {
  Up = 'UP',
  Down = 'DOWN',
}

// ❌ Regular enum — generates JS object, harder to tree-shake
enum LegacyRole {
  User = 'USER',
  Admin = 'ADMIN',
}
```

**Interview answer:** Prefer **string literal unions** over enums in React Native. They're zero runtime overhead, work naturally with JSON APIs, and pair well with exhaustive `switch`. Use `enum` only when integrating with native code that expects numeric constants.

---

## Discriminated Unions

A discriminated union uses a shared **discriminant field** (usually `type` or `status`) so TypeScript can narrow types in `switch`/`if`.

```typescript
// API layer — common RN pattern
type NetworkState =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: Product[] }
  | { status: 'error'; error: string };

function ProductListScreen(): React.JSX.Element {
  const [state, setState] = useState<NetworkState>({ status: 'idle' });

  switch (state.status) {
    case 'idle':
      return <EmptyState message="Pull to refresh" />;
    case 'loading':
      return <ActivityIndicator />;
    case 'success':
      // TypeScript knows state.data exists here
      return <FlatList data={state.data} renderItem={renderProduct} />;
    case 'error':
      return <ErrorView message={state.error} onRetry={fetchProducts} />;
    default:
      return assertNever(state);
  }
}

// Exhaustiveness check — catches missing cases at compile time
function assertNever(value: never): never {
  throw new Error(`Unhandled case: ${JSON.stringify(value)}`);
}
```

**Redux / Zustand:** Model async slices as discriminated unions instead of separate `loading`, `error`, `data` booleans that can be inconsistent.

---

## Type Narrowing & Type Guards

```typescript
// typeof — primitives
function pad(value: string | number): string {
  if (typeof value === 'number') return value.toFixed(2);
  return value.padStart(10);
}

// instanceof — class instances
function handleError(error: unknown): string {
  if (error instanceof Error) return error.message;
  if (typeof error === 'string') return error;
  return 'Unknown error';
}

// in operator — object shape
interface Cat { meow(): void }
interface Dog { bark(): void }

function speak(pet: Cat | Dog): void {
  if ('meow' in pet) pet.meow();
  else pet.bark();
}

// Custom type predicate
interface User { id: string; name: string }

function isUser(value: unknown): value is User {
  return (
    typeof value === 'object' &&
    value !== null &&
    'id' in value &&
    'name' in value &&
    typeof (value as User).id === 'string'
  );
}

// Zod runtime validation + TypeScript inference (production RN pattern)
import { z } from 'zod';

const UserSchema = z.object({
  id: z.string(),
  name: z.string(),
  email: z.string().email(),
});

type User = z.infer<typeof UserSchema>;

async function fetchUser(id: string): Promise<User> {
  const response = await fetch(`/api/users/${id}`);
  const json: unknown = await response.json();
  return UserSchema.parse(json); // throws if invalid, returns typed User
}
```

---

## as const and satisfies

```typescript
// as const — deep readonly + literal types
const ROUTES = {
  Home: 'Home',
  Profile: 'Profile',
  Settings: 'Settings',
} as const;

type RouteName = (typeof ROUTES)[keyof typeof ROUTES]; // 'Home' | 'Profile' | 'Settings'

const COLORS = {
  primary: '#007AFF',
  danger: '#FF3B30',
} as const;

type ColorKey = keyof typeof COLORS;

// satisfies — validate shape without widening literals (TS 4.9+)
type AppConfig = {
  apiUrl: string;
  retryCount: number;
  features: readonly string[];
};

const config = {
  apiUrl: 'https://api.example.com',
  retryCount: 3,
  features: ['push', 'analytics'],
} satisfies AppConfig;

// config.features is readonly string[] but literals preserved for inference

// Theme tokens in design systems
const spacing = {
  xs: 4,
  sm: 8,
  md: 16,
  lg: 24,
} as const;

type Spacing = typeof spacing[keyof typeof spacing];
```

---

## tsconfig for React Native

```json
{
  "extends": "@react-native/typescript-config/tsconfig.json",
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"],
      "@components/*": ["src/components/*"],
      "@features/*": ["src/features/*"]
    },
    "jsx": "react-native",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "skipLibCheck": true
  },
  "include": ["src/**/*", "App.tsx", "index.js"],
  "exclude": ["node_modules", "babel.config.js", "metro.config.js"]
}
```

| Option | Why it matters in RN |
|--------|----------------------|
| `strict` | Catches null/undefined bugs before runtime |
| `noUncheckedIndexedAccess` | `arr[i]` returns `T \| undefined` — safer FlatList access |
| `paths` | Clean imports (`@/features/auth`) |
| `skipLibCheck` | Faster builds; skip checking all `@types/*` |
| `jsx: react-native` | Correct JSX for RN (not DOM) |

**Expo projects** extend `expo/tsconfig.base`. **Bare RN 0.73+** uses `@react-native/typescript-config`.

---

## Typing React Navigation

```typescript
// types/navigation.ts
import type { NativeStackScreenProps } from '@react-navigation/native-stack';
import type { CompositeScreenProps } from '@react-navigation/native';
import type { BottomTabScreenProps } from '@react-navigation/bottom-tabs';

export type RootStackParamList = {
  Login: undefined;
  Main: undefined;
  ProductDetails: { productId: string; title?: string };
};

export type MainTabParamList = {
  Home: undefined;
  Cart: undefined;
  Profile: { userId: string };
};

// Screen-specific props
export type ProductDetailsProps = NativeStackScreenProps<
  RootStackParamList,
  'ProductDetails'
>;

// Usage in screen
export function ProductDetailsScreen({
  route,
  navigation,
}: ProductDetailsProps): React.JSX.Element {
  const { productId, title } = route.params; // fully typed
  // navigation.navigate('Main') — autocomplete for route names
  return (/* ... */);
}

// Typed navigation hook (global augmentation)
declare global {
  namespace ReactNavigation {
    interface RootParamList extends RootStackParamList {}
  }
}

// Now useNavigation() is typed everywhere without generics
import { useNavigation } from '@react-navigation/native';

function CartButton() {
  const navigation = useNavigation();
  navigation.navigate('ProductDetails', { productId: '123' });
}
```

Run `npx react-navigation/setup-types` in newer React Navigation versions for automated setup.

---

## Typing Native Modules & Expo

```typescript
// types/native-modules.d.ts — augment React Native modules
import 'react-native';

declare module 'react-native' {
  interface NativeModulesStatic {
    MyCustomModule: {
      getDeviceId(): Promise<string>;
      setBadgeCount(count: number): void;
    };
  }
}

// TurboModule spec (New Architecture) — TypeScript is source of truth
// specs/NativeLocalStorage.ts
import type { TurboModule } from 'react-native';
import { TurboModuleRegistry } from 'react-native';

export interface Spec extends TurboModule {
  setItem(key: string, value: string): Promise<void>;
  getItem(key: string): Promise<string | null>;
  removeItem(key: string): Promise<void>;
}

export default TurboModuleRegistry.getEnforcing<Spec>('LocalStorage');

// Expo typed constants
import Constants from 'expo-constants';

const apiUrl: string =
  Constants.expoConfig?.extra?.apiUrl ?? 'https://default.example.com';

// Environment variables with expo-env or react-native-config
declare module '@env' {
  export const API_URL: string;
  export const SENTRY_DSN: string;
}
```

---

## React.FC — Use or Avoid?

```typescript
// React.FC / React.FunctionComponent — historically popular
interface ButtonProps {
  title: string;
  onPress: () => void;
}

// ❌ Old pattern — implicit children, deprecated implicit return type
const OldButton: React.FC<ButtonProps> = ({ title, onPress, children }) => (
  <Pressable onPress={onPress}>
    <Text>{title}</Text>
    {children}
  </Pressable>
);

// ✅ Modern pattern — explicit return type, no implicit children
function Button({ title, onPress }: ButtonProps): React.JSX.Element {
  return (
    <Pressable onPress={onPress}>
      <Text>{title}</Text>
    </Pressable>
  );
}

// If children are needed, declare explicitly
interface CardProps {
  title: string;
  children: React.ReactNode;
}

function Card({ title, children }: CardProps): React.JSX.Element {
  return (
    <View>
      <Text>{title}</Text>
      {children}
    </View>
  );
}
```

**Why avoid `React.FC` today:**
- Implicit `children` caused bugs when components shouldn't accept children
- Generic components were harder to type
- Explicit function signatures are clearer in React 18+

**Interview answer:** Prefer plain functions with typed props and `React.JSX.Element` return type. Use `React.FC` only in legacy codebases or when your team standard requires it.

---

## Interview Questions & Answers

### Q1: What is the difference between `type` and `interface`? When do you use each in React Native?

**Answer:**

Both define shapes, but **`interface`** supports declaration merging and `extends`, making it ideal for component props, domain models, and augmenting third-party types (e.g., React Navigation global namespace). **`type`** supports unions, intersections, tuples, mapped types, and conditional types — essential for API results, discriminated unions, and utility aliases.

**Rule of thumb in RN:**
- `interface` → `User`, `ProductCardProps`, repository contracts
- `type` → `NetworkState`, `Theme`, navigation param lists, `z.infer<typeof Schema>`

Neither is universally "better" — choose based on whether you need union/mapped types (`type`) or merge/extend semantics (`interface`).

---

### Q2: Should you use `enum` or string union types in React Native? Why?

**Answer:**

Prefer **string literal union types** in modern React Native:

```typescript
type PaymentMethod = 'card' | 'upi' | 'wallet';
```

**Advantages over enum:**
- Zero runtime JavaScript generated
- JSON-serializable without conversion
- Tree-shakeable
- Works naturally with API responses

Use **`enum`** when:
- Interoping with native modules expecting numeric constants
- Legacy codebase already standardized on enums

Use **`const enum`** sparingly — inlined at compile time but can cause issues with Babel/Metro if not configured correctly.

---

### Q3: What are discriminated unions and how do you use them in React Native?

**Answer:**

A discriminated union is a union type sharing a common field (discriminant) that TypeScript uses to narrow types in control flow.

**RN use cases:**
- API fetch states (`idle | loading | success | error`)
- Form wizard steps
- Redux/Zustand action payloads
- Modal/alert variants

Combine with an **`assertNever`** helper for compile-time exhaustiveness checking in `switch` statements — interviewers love seeing this pattern for robust UI state machines.

---

### Q4: Explain type narrowing and custom type guards. How does Zod fit in?

**Answer:**

**Type narrowing** refines a broad type to a specific type using control flow analysis (`typeof`, `instanceof`, `in`, equality checks).

**Custom type guards** use the `value is Type` predicate:

```typescript
function isApiError(error: unknown): error is { message: string; code: number } {
  return typeof error === 'object' && error !== null && 'code' in error;
}
```

**Zod** adds **runtime validation** with automatic TypeScript inference via `z.infer`. In React Native, validate API responses at the network boundary — TypeScript types alone don't protect against malformed JSON at runtime.

---

### Q5: What are `as const` and `satisfies`? Give React Native examples.

**Answer:**

**`as const`** makes values deeply readonly and infers literal types instead of widening (`'Home'` stays `'Home'`, not `string`). Use for route names, theme tokens, feature flags, and config objects.

**`satisfies`** (TypeScript 4.9+) checks that a value matches a type **without widening** inferred literals:

```typescript
const endpoints = {
  users: '/users',
  products: '/products',
} satisfies Record<string, string>;
// endpoints.users is '/users' (literal), not string
```

Use in design systems, API endpoint maps, and navigation config where you want both validation and precise inference.

---

### Q6: What TypeScript compiler options matter most for React Native projects?

**Answer:**

| Option | Purpose |
|--------|---------|
| `strict: true` | Enables strict null checks, no implicit any |
| `noUncheckedIndexedAccess` | Safer array/object index access |
| `paths` | Alias imports (`@/features/*`) |
| `jsx: react-native` | Correct JSX transform for RN |
| `skipLibCheck: true` | Faster CI builds |

Extend `@react-native/typescript-config` (bare RN) or `expo/tsconfig.base` (Expo). Enable `strict` from day one — retrofitting strict mode on a large RN codebase is painful.

---

### Q7: How do you type React Navigation in a type-safe way?

**Answer:**

1. Define **`RootStackParamList`** with screen names and param types
2. Use **`NativeStackScreenProps<ParamList, 'ScreenName'>`** for screen components
3. **Augment global namespace** for typed `useNavigation()` everywhere:

```typescript
declare global {
  namespace ReactNavigation {
    interface RootParamList extends RootStackParamList {}
  }
}
```

4. Use **`CompositeScreenProps`** for nested navigators (stack inside tabs)

This gives autocomplete on `navigation.navigate()` and compile errors for wrong/missing params — a common mid-level interview question.

---

### Q8: How do you type custom native modules and Expo environment variables?

**Answer:**

**Legacy NativeModules:** Augment `react-native` module declaration:

```typescript
declare module 'react-native' {
  interface NativeModulesStatic {
    MyModule: { getValue(): Promise<string> };
  }
}
```

**New Architecture:** Write TurboModule **Spec** in TypeScript; Codegen generates native bindings.

**Expo / env vars:** Declare module for `@env` or use `expo-constants` `extra` config with typed wrapper:

```typescript
const Config = {
  apiUrl: process.env.EXPO_PUBLIC_API_URL ?? '',
} as const;
```

Always validate env vars at app startup — missing config should fail fast in development.

---

### Q9: Should you use `React.FC` for React Native components? Why or why not?

**Answer:**

**Avoid `React.FC` in new code.** Historical issues:
- Implicit optional `children` on all components
- Poor ergonomics with generics
- Confusion around `defaultProps` and return types

**Preferred pattern:**

```typescript
interface Props { title: string; onPress: () => void }

function MyButton({ title, onPress }: Props): React.JSX.Element {
  return (/* ... */);
}
```

Explicitly add `children?: React.ReactNode` only when needed. This is the community and React team recommendation for React 18+ and React Native 0.73+.

---

### Q10: How do you handle typing API responses and errors in a production React Native app?

**Answer:**

Layer your typing strategy:

1. **Zod/io-ts schema** at the network boundary — runtime validation
2. **`z.infer<typeof Schema>`** — auto-generated TypeScript types
3. **Discriminated union** for UI state derived from fetch result
4. **Typed error class** for domain errors

```typescript
const ProductSchema = z.object({ id: z.string(), name: z.string(), price: z.number() });
type Product = z.infer<typeof ProductSchema>;

type ProductsState =
  | { status: 'loading' }
  | { status: 'success'; products: Product[] }
  | { status: 'error'; message: string };

async function loadProducts(): Promise<Product[]> {
  const res = await fetch('/api/products');
  if (!res.ok) throw new ApiError(res.status, await res.text());
  const json: unknown = await res.json();
  return z.array(ProductSchema).parse(json);
}
```

Never cast API JSON with `as Product[]` without validation — TypeScript types don't exist at runtime.

---

## Best Practices Summary

| Practice | Reason |
|----------|--------|
| Enable `strict` from project start | Prevents null/undefined crashes |
| Prefer unions over enums | Zero runtime cost, JSON-friendly |
| Use discriminated unions for async UI state | Impossible states become unrepresentable |
| Validate API responses with Zod | Types ≠ runtime safety |
| Type navigation param lists globally | Catch navigation bugs at compile time |
| Avoid `React.FC` | Explicit props + return types are clearer |
| Use `satisfies` for config objects | Validation without losing literal inference |
| Colocate types with features | `features/auth/types.ts` scales better than one giant `types.ts` |

---

## Navigation

**Previous:** [JavaScript & TypeScript](javascript-typescript.md)

**Next:** [React Fundamentals](react-fundamentals.md)
