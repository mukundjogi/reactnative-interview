# State Management Comparison

**Navigation:** [← Previous: TanStack Query](state-management-react-query.md) | [Next: Components & Styling →](components-and-styling.md)

---

## Table of Contents

1. [Introduction](#introduction)
2. [The Six Approaches at a Glance](#the-six-approaches-at-a-glance)
3. [Detailed Comparison Matrix](#detailed-comparison-matrix)
4. [Boilerplate & Developer Experience](#boilerplate--developer-experience)
5. [Performance Comparison](#performance-comparison)
6. [When to Choose Each Approach](#when-to-choose-each-approach)
7. [Recommended Architecture Patterns](#recommended-architecture-patterns)
8. [Migration Paths](#migration-paths)
9. [Real-World Decision Scenarios](#real-world-decision-scenarios)
10. [Interview Questions & Answers](#interview-questions--answers)
11. [Key Takeaways](#key-takeaways)

---

## Introduction

React Native teams face a critical architectural decision: **how to manage state**. The ecosystem offers at least six viable approaches — each optimized for different problems. Senior interviews expect you to compare them holistically, recommend combinations, and articulate migration strategies.

This guide compares:

1. **Hooks & Context** (built-in React)
2. **Redux Toolkit** (predictable global store)
3. **Zustand** (minimal global store)
4. **MobX** (reactive observables)
5. **TanStack Query** (server state cache)
6. **Hybrid combinations** (the production reality)

**Critical insight:** These are not always mutually exclusive. The best RN apps often combine **TanStack Query for server state** with **Zustand or Context for client state**.

---

## The Six Approaches at a Glance

| Approach | Category | Bundle Size | Learning Curve | Best For |
|----------|----------|-------------|----------------|----------|
| useState/useReducer | Local | 0 KB | Low | Component UI state |
| Context API | Shared client | 0 KB | Low-Medium | Theme, auth, locale |
| Redux Toolkit | Global client | ~15 KB | Medium-High | Enterprise, RTK Query |
| Zustand | Global client | ~1 KB | Low | Modern RN default |
| MobX | Global client | ~16 KB | Medium | OOP, computed-heavy domains |
| TanStack Query | Server | ~13 KB | Medium | API caching & sync |

---

## Detailed Comparison Matrix

### Feature Comparison

| Feature | Context | Redux Toolkit | Zustand | MobX | TanStack Query |
|---------|---------|---------------|---------|------|----------------|
| Provider required | Yes | Yes | No | Optional | Yes (QueryClient) |
| Selective re-renders | Manual | Manual (selectors) | Built-in | Automatic | Per query hook |
| DevTools | Limited | Excellent | Good | Good | Excellent |
| Middleware | No | Yes | Yes | Reactions | Global handlers |
| Persistence | Manual | redux-persist | persist middleware | reactions | persist-client |
| Async built-in | Manual | thunks/RTK Query | In actions | flow/runInAction | useQuery/useMutation |
| Time-travel debug | No | Yes | No | Limited | No |
| TypeScript DX | Good | Excellent | Excellent | Good | Excellent |
| Testing | Provider mocks | Reducer tests | Direct store | Class tests | MSW + hooks |
| Server cache | No | RTK Query | No | No | Core feature |
| Normalization | Manual | createEntityAdapter | Manual | Manual | Manual/structural sharing |

### Mental Model Comparison

```
Context:     Provider value → all consumers re-render (unless optimized)
Redux:       dispatch(action) → reducer → new state → selector → UI
Zustand:     set(partial) → subscribers with matching selectors → UI
MobX:        action mutates observable → tracked observers → UI
TanStack:    queryFn → cache by key → stale/fresh lifecycle → UI
```

---

## Boilerplate & Developer Experience

### Adding a Counter Feature

**useState (local):**
```typescript
const [count, setCount] = useState(0);
// 2 lines — can't share across screens
```

**Context:**
```typescript
// ~40 lines: createContext, Provider, hook, memoization
const CountContext = createContext<CountContextValue | null>(null);
export function CountProvider({ children }) {
  const [count, setCount] = useState(0);
  const value = useMemo(() => ({ count, increment: () => setCount(c => c + 1) }), [count]);
  return <CountContext.Provider value={value}>{children}</CountContext.Provider>;
}
```

**Redux Toolkit:**
```typescript
// ~30 lines: slice + typed hooks + Provider setup
const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: { increment: (state) => { state.value += 1; } },
});
```

**Zustand:**
```typescript
// ~10 lines
const useCounterStore = create((set) => ({
  count: 0,
  increment: () => set((s) => ({ count: s.count + 1 })),
}));
```

**MobX:**
```typescript
// ~15 lines
class CounterStore {
  count = 0;
  constructor() { makeAutoObservable(this); }
  increment() { this.count += 1; }
}
```

**TanStack Query:** Not applicable for local counter — use for server-fetched count.

### DX Winner by Scenario

| Scenario | Winner |
|----------|--------|
| Simplest local state | useState |
| Shared theme/auth | Zustand or Context |
| Large team conventions | Redux Toolkit |
| Rich domain model | MobX |
| API-heavy app | TanStack Query |
| Fastest prototype | Zustand + TanStack Query |

---

## Performance Comparison

### Re-render Behavior

| Library | Default Re-render Scope | Optimization Required |
|---------|------------------------|----------------------|
| Context | All consumers on value change | High (split, memo) |
| Redux | Selector-dependent | Medium (createSelector) |
| Zustand | Selector-dependent | Low (primitive selectors) |
| MobX | Observable-dependent | Low (wrap observer) |
| TanStack Query | Query hook dependent | Low (select option) |

### Context Performance Trap

```typescript
// ❌ 100 components re-render on any auth change
<AuthContext.Provider value={{ user, cart, theme, settings }}>
```

```typescript
// ✅ Split contexts — theme change doesn't re-render auth consumers
<AuthProvider>
  <ThemeProvider>
    <CartProvider>
```

### Benchmark Considerations (Qualitative)

For React Native specifically:

1. **FlatList with 1000 items** — MobX/Zustand selectors outperform naive Context
2. **Frequent API polling** — TanStack Query deduplication saves network + renders
3. **App startup** — Zustand/MMKV persist faster than redux-persist on large state
4. **Memory** — TanStack Query gcTime prevents unbounded cache growth

### Performance Recommendations

- Keep high-frequency state **local** (typing, scroll)
- Use **selectors** (Zustand/Redux) or **observer** (MobX)
- **Split Context** by domain and state/dispatch
- **Don't put server lists in global client store** without virtualization strategy
- Use **`React.memo`** on expensive list items regardless of state library

---

## When to Choose Each Approach

### useState / useReducer

**Choose when:**
- State is scoped to one screen or component
- No sharing across distant components
- Form wizards, modals, toggles

**Avoid when:**
- Same state needed in tab bar and nested screen
- Complex cross-field validation (consider useReducer)

### Context API

**Choose when:**
- Low-frequency shared state (theme, locale, auth)
- Small-medium app, minimal dependencies
- Team prefers React built-ins

**Avoid when:**
- High-frequency updates cause re-render issues
- State shape grows beyond 2-3 domains in one provider
- Need fine-grained subscriptions without third-party helpers

### Redux Toolkit

**Choose when:**
- Enterprise app with established Redux patterns
- Need RTK Query unified with client state
- Complex middleware (logging, analytics, saga-like flows)
- Large team needs strict unidirectional conventions
- Time-travel debugging valuable

**Avoid when:**
- Small app where boilerplate exceeds benefit
- Team has no Redux experience and tight deadlines
- Only need simple global state

### Zustand

**Choose when:**
- Modern greenfield React Native app
- Want minimal boilerplate + TypeScript DX
- Client state only (pair with TanStack Query)
- Need persist middleware without redux-persist complexity

**Avoid when:**
- Organization mandates Redux
- Need RTK Query specifically integrated in store

### MobX

**Choose when:**
- Domain model rich with computed derivations
- Team prefers OOP/class-based stores
- Automatic dependency tracking desired
- Complex form/state machines with interdependent fields

**Avoid when:**
- Team uncomfortable with implicit reactivity
- Strict immutable/event-sourcing requirements
- Need Redux ecosystem tooling

### TanStack Query

**Choose when:**
- Any significant API integration
- Need caching, background sync, invalidation
- Multiple screens share same API data
- Offline-first read patterns

**Avoid when:**
- App has zero network requests (rare)
- Real-time-only data with no HTTP cache benefit (still useful for initial fetch)

---

## Recommended Architecture Patterns

### Pattern 1: Modern Standard (Recommended)

```
TanStack Query  →  Server state (products, user profile, feeds)
Zustand         →  Client state (cart, auth token, UI prefs)
useState        →  Local UI state (modals, inputs)
React Navigation →  Navigation state (params, stacks)
```

**Used by:** Most new RN apps in 2024-2026.

### Pattern 2: Enterprise Redux

```
Redux Toolkit   →  Client state slices
RTK Query       →  Server state endpoints
redux-persist   →  Offline client state
```

**Used by:** Large orgs with existing Redux investment.

### Pattern 3: Minimal / Startup

```
Context         →  Auth + Theme
TanStack Query  →  All API data
useState        →  Everything else local
```

**Used by:** MVPs, small teams, Expo prototypes.

### Pattern 4: MobX Domain-Driven

```
MobX stores     →  Rich client domain models
TanStack Query  →  Server fetch + cache
observer        →  Reactive UI binding
```

**Used by:** Apps with complex business logic (finance, healthcare forms).

### Anti-Pattern: Everything in Redux

```typescript
// ❌ Storing API responses manually with loading flags per screen
state.products.list.loading
state.products.list.data
state.products.list.error
state.products.list.lastFetched
// Reinventing TanStack Query badly
```

---

## Migration Paths

### Context → Zustand

**When:** Re-render performance issues, provider nesting too deep.

**Steps:**
1. Create Zustand store mirroring context state shape
2. Replace `useContext` with `useStore` selector hook
3. Move Provider logic into store actions
4. Remove Context Provider from tree
5. Add persist middleware if needed

```typescript
// Before: useAuth() from Context
// After:
const user = useAuthStore((s) => s.user);
const signIn = useAuthStore((s) => s.signIn);
```

**Effort:** Low (1-2 days per context domain)

### Redux → Zustand

**When:** Redux overhead exceeds benefit, no RTK Query dependency.

**Steps:**
1. Identify slices to migrate (start with simplest: settings, cart)
2. Create equivalent Zustand stores
3. Replace `useSelector`/`useDispatch` with Zustand hooks
4. Keep Redux for remaining slices during transition
5. Remove Redux Provider when last slice migrated

**Effort:** Medium (1-2 weeks for medium app)

### Manual Fetch → TanStack Query

**When:** useEffect + useState fetch patterns everywhere.

**Steps:**
1. Install TanStack Query, wrap app with QueryClientProvider
2. Extract fetch functions to api/ module
3. Replace useEffect fetches with useQuery hooks
4. Replace POST/PUT with useMutation + invalidation
5. Remove loading/error state from Redux/Context
6. Configure focusManager for RN

```typescript
// Before
const [data, setData] = useState(null);
const [loading, setLoading] = useState(true);
useEffect(() => { fetchData().then(setData).finally(() => setLoading(false)); }, []);

// After
const { data, isLoading } = useQuery({ queryKey: ['data'], queryFn: fetchData });
```

**Effort:** Medium (incremental, screen by screen)

### Redux + manual API → Redux + RTK Query

**When:** Already on Redux, want integrated server cache.

**Steps:**
1. Create RTK Query API slice
2. Migrate endpoints one at a time
3. Remove manual async thunks for migrated endpoints
4. Remove redundant loading state from slices
5. Use tag-based invalidation

**Effort:** Medium-High

### MobX ↔ Zustand

**When:** Team direction change or simplifying architecture.

**Steps:**
1. Map observables to Zustand state fields
2. Map actions to Zustand actions
3. Replace `observer` components with selector-based hooks
4. Convert computed getters to selector functions or get() derivations

**Effort:** Medium (conceptual model shift)

---

## Real-World Decision Scenarios

### Scenario 1: E-Commerce App

| State | Solution |
|-------|----------|
| Product catalog | TanStack Query |
| Cart | Zustand + persist |
| Auth | Zustand or Context |
| Checkout form | useState/useReducer local |
| Search input | Local debounced state |

### Scenario 2: Social Media Feed

| State | Solution |
|-------|----------|
| Feed posts | TanStack Query (infinite) |
| Like counts | Optimistic mutation |
| Current user | TanStack Query + Zustand token |
| Compose modal | useState local |
| Real-time messages | WebSocket + optional query invalidation |

### Scenario 3: Enterprise B2B App

| State | Solution |
|-------|----------|
| All API data | RTK Query |
| Permissions/roles | Redux slice |
| Complex workflows | Redux + middleware |
| Audit logging | Redux middleware |

### Scenario 4: Fitness Tracking

| State | Solution |
|-------|----------|
| Workout history | TanStack Query |
| Active workout timer | useReducer local |
| User preferences | Zustand persist |
| Live heart rate | Local state + native module stream |

---

## Interview Questions & Answers

### Q1: Compare all six state management approaches in React Native.

**Answer:**

| Approach | Type | Strengths | Weaknesses |
|----------|------|-----------|------------|
| **useState/useReducer** | Local | Zero deps, simple | No sharing, prop drilling |
| **Context** | Shared client | Built-in, no deps | Re-render pitfalls |
| **Redux Toolkit** | Global client | Predictable, DevTools, RTK Query | Boilerplate, learning curve |
| **Zustand** | Global client | Minimal API, selectors, tiny bundle | Less enterprise convention |
| **MobX** | Global client | Auto reactivity, computed values | Implicit magic, OOP required |
| **TanStack Query** | Server | Caching, sync, mutations | Not for client UI state |

**Production reality:** Combine TanStack Query (server) + Zustand/Context (client) + useState (local). Redux and MobX fit specific team/architecture contexts.

No single library solves all state problems — classify state first, then pick tools.

---

### Q2: What is the recommended state architecture for a new React Native app in 2026?

**Answer:**

**Recommended stack:**

```
┌─────────────────────────────────────┐
│           React Native UI           │
├─────────────┬───────────┬───────────┤
│  useState   │  Zustand  │ TanStack  │
│  (local UI) │ (client)  │  Query    │
│             │           │ (server)  │
├─────────────┴───────────┴───────────┤
│  MMKV/AsyncStorage (persistence)    │
├─────────────────────────────────────┤
│  React Navigation (nav state)       │
└─────────────────────────────────────┘
```

**Rationale:**
- **TanStack Query** eliminates manual fetch/cache boilerplate
- **Zustand** handles auth, cart, preferences with minimal overhead
- **useState** keeps ephemeral UI state colocated
- **MMKV** for fast persistence

Use Redux if organization standardizes on it. Use Context for very simple apps or auth-only sharing.

---

### Q3: How do you decide between Context and Zustand?

**Answer:**

**Choose Context when:**
- App has 1-2 shared domains (theme + auth)
- Update frequency is low
- Zero dependencies is a hard requirement
- Team knows Context optimization patterns (split, memo)

**Choose Zustand when:**
- Context re-render issues appear in Profiler
- 3+ global domains to share
- Need selective subscriptions without manual context splitting
- Want persist middleware simply
- Need store access outside React (API interceptors)

**Migration signal:** When you're splitting contexts, adding `use-context-selector`, or wrapping many components in `React.memo` — time for Zustand.

Both are valid; Zustand is the pragmatic upgrade path from Context pain.

---

### Q4: Redux Toolkit vs Zustand — which should you pick?

**Answer:**

**Redux Toolkit wins when:**
- Team already uses Redux
- RTK Query is desired for unified store
- Strict flux patterns required
- Complex middleware pipeline
- Large enterprise with Redux expertise

**Zustand wins when:**
- Greenfield RN project
- Minimize boilerplate and bundle size
- TanStack Query handles server state separately
- Small-medium team wants productivity
- Selective re-renders without createSelector ceremony

**Performance:** Comparable when both use proper selectors. Zustand has less setup overhead.

**Testing:** Both test easily; Zustand slightly simpler (no Provider).

Interview answer: "I'd default Zustand + TanStack Query for new projects; Redux for enterprise continuity or RTK Query mandate."

---

### Q5: Where does MobX fit in the modern React Native ecosystem?

**Answer:**

MobX occupies a **niche but valid** position:

**Strong fit:**
- Complex domain models (insurance forms, medical workflows)
- Many interdependent computed values
- Teams from OOP/Java/C# backgrounds
- Fine-grained reactivity without selector wiring

**Weaker fit:**
- Teams expecting Redux-style explicit events
- Open source RN community (Zustand/Redux dominate)
- Strict immutability audit requirements

MobX + TanStack Query is a legitimate production stack. MobX doesn't replace TanStack Query for server cache.

Declining relative popularity vs Zustand, but MobX skills remain valuable in enterprises that adopted it early.

---

### Q6: Why shouldn't you store all API data in Redux or Zustand?

**Answer:**

API data is **server state** with unique properties:

1. **Staleness** — can be outdated vs server truth
2. **Async lifecycle** — loading, error, retry, background refetch
3. **Cache invalidation** — mutations require coordinated updates
4. **Deduplication** — same endpoint called from multiple screens
5. **Garbage collection** — unused data should be evicted

Storing in Redux/Zustand without sync strategy leads to:
- Manual `isLoading`/`error` flags everywhere
- Duplicate fetches across screens
- Stale data after mutations
- Reinventing TanStack Query/RTK Query poorly

**Correct approach:** TanStack Query (or RTK Query) owns server cache. Redux/Zustand holds **client** state: auth token, UI preferences, optimistic UI flags if needed.

---

### Q7: Compare the performance characteristics of Context, Redux, Zustand, and MobX.

**Answer:**

**Context:** Worst default — all consumers re-render on value change. Fix with split contexts, memo, state/dispatch separation. High optimization effort.

**Redux:** Re-renders depend on selector. `useSelector` with referential equality. `createSelector` memoizes derived data. Medium optimization effort.

**Zustand:** Re-renders only when selected slice changes (Object.is). Primitive selectors are optimal. Low optimization effort.

**MobX:** Tracks observables read during render. Only components reading changed observables re-render. Requires `observer` wrapper. Low optimization effort once pattern established.

**TanStack Query:** Each hook subscribes to its query cache entry. `select` option reduces re-renders further.

**RN-specific:** For FlatList performance, prefer Zustand/MobX selectors or TanStack Query over monolithic Context. Always memoize list items.

---

### Q8: What are common migration paths between state libraries?

**Answer:**

| From | To | Trigger | Effort |
|------|-----|---------|--------|
| Context | Zustand | Re-render issues | Low |
| Redux | Zustand | Boilerplate fatigue | Medium |
| useEffect fetch | TanStack Query | Cache bugs | Medium |
| Redux thunks | RTK Query | Server state mess | Medium |
| MobX | Zustand | Team simplification | Medium |
| Zustand | Redux | Enterprise mandate | Medium-High |

**Migration principles:**
1. Migrate incrementally — one domain at a time
2. Run both libraries temporarily during transition
3. Start with server state (TanStack Query) — highest ROI
4. Don't big-bang rewrite
5. Maintain feature parity with tests at each step

Most common path in industry: **manual fetch → TanStack Query** and **Context → Zustand**.

---

### Q9: How much boilerplate does each approach require?

**Answer:**

Ranked from least to most boilerplate (typical global feature):

1. **useState** — 1-5 lines (not shared)
2. **Zustand** — 10-20 lines per store
3. **MobX** — 15-30 lines per class store
4. **Context + useReducer** — 40-60 lines with proper optimization
5. **Redux Toolkit slice** — 30-50 lines + store wiring
6. **Redux classic** — 80+ lines (avoid in new code)
7. **TanStack Query** — 15-25 lines per query hook (+ shared queryClient setup)

**Total app setup cost:**
- Zustand + TanStack Query: ~50 lines root setup
- Redux + RTK Query: ~100-150 lines root setup + folder structure
- Context only: ~30 lines but scaling cost hidden in optimization

Boilerplate isn't just lines — it's ongoing maintenance. Redux pays off when team structure benefits from conventions; Zustand pays off when speed matters.

---

### Q10: How do you handle state in a large-scale React Native app with multiple teams?

**Answer:**

**Governance principles:**

1. **State classification document** — define local/client/server/nav categories
2. **Library boundaries** — e.g., "TanStack Query for all API data, Zustand for shared client, no API in Zustand"
3. **Feature folders** — each team owns `features/checkout/` with colocated store/queries
4. **Shared query key factory** — prevent cache key collisions
5. **Typed hooks** — enforce `useAppSelector` / custom query hooks
6. **Code review checklist** — no new Context providers without ADR
7. **Performance budget** — Profiler checks on shared list screens

**Architecture:**
```
src/
  features/          # team-owned verticals
    checkout/
      store.ts       # zustand slice
      queries.ts     # tanstack hooks
      components/
  shared/
    stores/          # cross-feature client state
    api/             # fetch functions
    queryKeys.ts     # centralized keys
```

Regular architecture reviews prevent state library sprawl (Redux + MobX + Context + 5 query clients).

---

### Q11: What questions should you ask before choosing a state management library?

**Answer:**

**Technical questions:**
1. What types of state dominate? (UI, client, server)
2. How often does shared state update?
3. Is offline support required?
4. What's the API surface? (REST, GraphQL, WebSocket)
5. What persistence is needed?

**Team questions:**
6. What does the team already know?
7. Is there an organizational standard?
8. How large is the codebase / team?
9. What debugging tools are required?

**Product questions:**
10. App complexity now vs in 2 years?
11. Performance sensitivity (lists, animations)?
12. Time to market constraints?

**Decision output:** Document in ADR (Architecture Decision Record) with chosen stack, rationale, and migration plan.

Red flags: choosing Redux "because it's enterprise" without server state strategy; choosing MobX without team OOP comfort; using Context for cart in high-traffic e-commerce.

---

### Q12: Give a complete state management recommendation for three app types.

**Answer:**

**1. MVP Startup (3 developers, 3-month deadline):**
- TanStack Query for API
- Context for auth (upgrade to Zustand if perf issues)
- useState for forms/modals
- AsyncStorage for token persistence
- **Avoid:** Redux, MobX

**2. Enterprise B2B (20 developers, existing Redux):**
- Redux Toolkit for client state
- RTK Query for API (or TanStack Query if splitting allowed)
- redux-persist for offline settings
- Strict slice conventions + middleware for analytics
- **Avoid:** Introducing MobX/Zustand without ADR

**3. Consumer Social App (high performance, real-time):**
- TanStack Query for feeds/profiles (infinite queries)
- Zustand for client prefs + draft posts
- Optimistic mutations for likes/comments
- useState for ephemeral UI
- WebSocket hook for live events → invalidate queries
- **Avoid:** Monolithic Context, storing feed in Redux manually

Always separate **server state** from **client state** regardless of app type. This single principle guides 80% of architecture decisions.

---

## Key Takeaways

1. **No single library fits all state** — classify state first (local, client, server, navigation)
2. **Modern default:** TanStack Query + Zustand + useState
3. **Context is fine** until re-render or complexity pain — then Zustand
4. **Redux remains valid** for enterprise and RTK Query ecosystems
5. **MobX excels** at reactive domain models with computed values
6. **Never store API cache manually** in client stores without sync strategy
7. **Migrate incrementally** — server state first (TanStack Query), then client state
8. **Performance** depends more on selector discipline than library choice
9. **Document decisions** in ADRs for team alignment
10. **Interview tip:** Always mention hybrid architectures — pure single-library answers signal inexperience

---

**Navigation:** [← Previous: TanStack Query](state-management-react-query.md) | [Next: Components & Styling →](components-and-styling.md)
