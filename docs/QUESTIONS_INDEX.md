# React Native Interview Questions — Complete Index

> Quick lookup for all **269 interview questions** across **31 topics**.  
> Click a topic to open the full guide, or scan questions to find what to review.

---

## How to Use This Index

1. **Mock interviews** — Pick 5–10 random questions across topics
2. **Gap analysis** — Mark questions you cannot answer confidently
3. **Role-based prep** — Entry: topics 1–5, 13–14; Mid: 6–18, 23; Senior: 19–28; Architect: 29–30
4. **Last-minute review** — Scan question titles the night before your interview

---

## Summary by Topic

| # | Topic | Questions | File |
|---|-------|-----------|------|
| 1 | Introduction | 7 | [introduction.md](introduction.md) |
| 2 | React Native Basics | 10 | [react-native-basics.md](react-native-basics.md) |
| 3 | Core Components | 10 | [core-components.md](core-components.md) |
| 4 | JavaScript & TypeScript | 10 | [javascript-typescript.md](javascript-typescript.md) |
| 5 | Advanced TypeScript | 10 | [typescript-advanced.md](typescript-advanced.md) |
| 6 | React Fundamentals | 11 | [react-fundamentals.md](react-fundamentals.md) |
| 7 | State Management Overview | 7 | [state-management-overview.md](state-management-overview.md) |
| 8 | Hooks & Context | 8 | [state-management-hooks-context.md](state-management-hooks-context.md) |
| 9 | Redux Toolkit | 10 | [state-management-redux.md](state-management-redux.md) |
| 10 | Zustand | 8 | [state-management-zustand.md](state-management-zustand.md) |
| 11 | MobX | 8 | [state-management-mobx.md](state-management-mobx.md) |
| 12 | TanStack Query | 8 | [state-management-react-query.md](state-management-react-query.md) |
| 13 | State Management Comparison | 12 | [state-management-comparison.md](state-management-comparison.md) |
| 14 | Components & Styling | 9 | [components-and-styling.md](components-and-styling.md) |
| 15 | Forms & Validation | 8 | [forms-and-validation.md](forms-and-validation.md) |
| 16 | Navigation | 8 | [navigation.md](navigation.md) |
| 17 | Networking | 8 | [networking.md](networking.md) |
| 18 | Push Notifications | 7 | [push-notifications.md](push-notifications.md) |
| 19 | Data Persistence | 8 | [data-persistence.md](data-persistence.md) |
| 20 | Native Modules & Bridge | 7 | [native-modules-bridge.md](native-modules-bridge.md) |
| 21 | New Architecture | 8 | [new-architecture.md](new-architecture.md) |
| 22 | Upgrading React Native | 8 | [upgrading-react-native.md](upgrading-react-native.md) |
| 23 | Dependency Injection | 7 | [dependency-injection.md](dependency-injection.md) |
| 24 | Testing | 7 | [testing.md](testing.md) |
| 25 | Performance | 8 | [performance.md](performance.md) |
| 26 | Animations | 7 | [animations.md](animations.md) |
| 27 | Architecture Patterns | 8 | [architecture-patterns.md](architecture-patterns.md) |
| 28 | Publishing | 9 | [publishing.md](publishing.md) |
| 29 | Security | 7 | [security.md](security.md) |
| 30 | Advanced Topics | 7 | [advanced-topics.md](advanced-topics.md) |
| 31 | Live Coding Challenges | 11 | [live-coding-challenges.md](live-coding-challenges.md) |

**Total: 269 Questions**

---

## 1. Introduction — 7 Questions

📄 [introduction.md](introduction.md)

1. How should I approach a React Native interview?
2. What is expected at entry, mid, senior, and architect levels?
3. How do product company interviews differ from service company interviews?
4. What timeline should I follow for interview preparation?
5. What are the most common mistakes candidates make?
6. Should I only prepare for React Native-specific topics?
7. What projects should I build for my portfolio?

---

## 2. React Native Basics — 10 Questions

📄 [react-native-basics.md](react-native-basics.md)

1. What is React Native and how does it differ from React?
2. Explain the Bridge vs JSI. Why is JSI important?
3. What is the difference between React components and native views?
4. What is Metro and how does it work?
5. What is Hermes and why should you use it?
6. Explain Fast Refresh vs Full Reload.
7. How do you write platform-specific code?
8. Compare Expo vs Bare React Native. When would you choose each?
9. Explain the React Native app lifecycle.
10. How does React Native render UI on screen?

---

## 3. Core Components — 10 Questions

📄 [core-components.md](core-components.md)

1. Explain View, Text, Image, and TextInput — roles and pitfalls
2. Compare ScrollView, FlatList, SectionList, and FlashList
3. Pressable vs TouchableOpacity vs TouchableHighlight
4. SafeAreaView vs useSafeAreaInsets
5. How does PixelRatio work for responsive layouts?
6. Gesture Responder System and react-native-gesture-handler
7. Image resizeMode, caching, and OOM prevention in lists
8. Why never use ListView?
9. keyExtractor and getItemLayout for list performance
10. Architect a performant image feed with core components

---

## 4. JavaScript & TypeScript — 10 Questions

📄 [javascript-typescript.md](javascript-typescript.md)

1. What are closures and how are they used in React Native?
2. Explain async/await vs Promises. When would you use each?
3. Explain the JavaScript event loop.
4. What are TypeScript generics and why are they useful?
5. Explain Partial, Pick, and Omit utility types with examples.
6. What is optional chaining and nullish coalescing?
7. Explain destructuring in JavaScript/TypeScript.
8. How does the spread operator work?
9. What is the difference between == and ===?
10. When should you use Map instead of Object?

---

## 5. Advanced TypeScript — 10 Questions

📄 [typescript-advanced.md](typescript-advanced.md)

1. What is the difference between `type` and `interface`? When do you use each?
2. Should you use `enum` or string union types in React Native? Why?
3. What are discriminated unions and how do you use them in React Native?
4. Explain type narrowing and custom type guards. How does Zod fit in?
5. What are `as const` and `satisfies`? Give React Native examples.
6. What TypeScript compiler options matter most for React Native projects?
7. How do you type React Navigation in a type-safe way?
8. How do you type custom native modules and Expo environment variables?
9. Should you use `React.FC` for React Native components? Why or why not?
10. How do you handle typing API responses and errors in production?

---

## 6. React Fundamentals — 11 Questions

📄 [react-fundamentals.md](react-fundamentals.md)

1. What is the virtual DOM and how does React reconciliation work?
2. Explain the Rules of Hooks and why they exist.
3. What is the difference between useEffect, useLayoutEffect, and useInsertionEffect?
4. How does React 18 concurrent rendering affect React Native apps?
5. What are controlled vs uncontrolled components?
6. Explain React.memo, useMemo, and useCallback — when does each help?
7. What is lifting state up, and when should you do it?
8. How do refs work in React Native (useRef, forwardRef, imperative handles)?
9. What is the component lifecycle in functional components with hooks?
10. How does React's key prop affect list rendering and performance?
11. What is a Higher-Order Component (HOC) and is it still relevant?

---

## 7. State Management Overview — 7 Questions

📄 [state-management-overview.md](state-management-overview.md)

1. What is state in React Native, and how does it differ from props?
2. What are the main categories of state in a React Native application?
3. When should you use local state vs global state?
4. What is server state, and why is it treated differently from client state?
5. What is the Single Source of Truth principle, and why does it matter?
6. What is prop drilling, and what problems does it cause?
7. How do you decide which state management approach to use in a React Native project?

---

## 8. Hooks & Context — 8 Questions

📄 [state-management-hooks-context.md](state-management-hooks-context.md)

1. Explain useState and when you would use functional updates.
2. What is useReducer, and when should you prefer it over useState?
3. How does the Context API work, and what problem does it solve?
4. When is Context alone sufficient for state management in React Native?
5. What performance pitfalls exist with Context, and how do you fix them?
6. What is context splitting, and why does splitting state from dispatch help?
7. How do useState, useReducer, and Context compare for a shopping cart feature?
8. How would you test components that use Context?

---

## 9. Redux Toolkit — 10 Questions

📄 [state-management-redux.md](state-management-redux.md)

1. What is Redux Toolkit, and how does it improve classic Redux?
2. Explain createSlice and how Immer works inside reducers.
3. How do you configure a Redux store for a React Native app?
4. Explain useSelector and useDispatch. How do you prevent unnecessary re-renders?
5. What are selectors, and why use createSelector?
6. What is middleware in Redux, and give React Native use cases.
7. What is RTK Query, and how does it differ from storing API data in slices?
8. How does cache invalidation work in RTK Query?
9. How would you structure Redux in a large React Native application?
10. How do you test Redux reducers and async logic?

---

## 10. Zustand — 8 Questions

📄 [state-management-zustand.md](state-management-zustand.md)

1. What is Zustand, and why is it popular in React Native?
2. How do you create and use a Zustand store?
3. How do selectors work in Zustand, and how do you optimize re-renders?
4. How does Zustand persist middleware work in React Native?
5. How do you integrate Redux DevTools with Zustand?
6. How do you handle async actions in Zustand?
7. Compare Zustand and Redux Toolkit. When would you choose each?
8. How do you test Zustand stores and components that use them?

---

## 11. MobX — 8 Questions

📄 [state-management-mobx.md](state-management-mobx.md)

1. What is MobX, and how does its reactivity model work?
2. Explain observable, action, and computed in MobX.
3. What is makeAutoObservable, and how does it differ from makeObservable?
4. What is the observer HOC, and why is it required?
5. How do you handle async operations in MobX?
6. What are MobX reactions (autorun, reaction, when)?
7. Compare MobX with Redux and Zustand.
8. How do you test MobX stores?

---

## 12. TanStack Query — 8 Questions

📄 [state-management-react-query.md](state-management-react-query.md)

1. What is TanStack Query, and what problem does it solve?
2. Explain useQuery and its key options.
3. How does useMutation differ from useQuery?
4. How does cache invalidation work in TanStack Query?
5. Explain staleTime vs gcTime (cacheTime).
6. How do you implement optimistic updates?
7. How do you configure TanStack Query for React Native?
8. When should you use TanStack Query vs Redux/RTK Query vs Zustand?

---

## 13. State Management Comparison — 12 Questions

📄 [state-management-comparison.md](state-management-comparison.md)

1. Compare Redux Toolkit, Zustand, MobX, and TanStack Query at a high level.
2. When should you use Context + hooks instead of a global state library?
3. What criteria should you use to choose a state management solution?
4. How do you handle server state vs client state in the same app?
5. Can you combine Redux and TanStack Query? How?
6. What are the performance trade-offs between Redux and Zustand?
7. When is MobX a better fit than Redux in React Native?
8. How does RTK Query compare to TanStack Query for React Native?
9. What is the cost of over-engineering state management early?
10. How do you migrate from Redux to Zustand (or vice versa)?
11. What state management patterns work best for offline-first apps?
12. How would you standardize state management across a multi-team monorepo?

---

## 14. Components & Styling — 9 Questions

📄 [components-and-styling.md](components-and-styling.md)

1. How does Flexbox work in React Native, and how does it differ from web CSS?
2. Why should you use `StyleSheet.create()` instead of inline style objects?
3. What is the difference between `Dimensions.get()` and `useWindowDimensions()`?
4. How do you implement platform-specific styles in React Native?
5. When would you choose styled-components over StyleSheet?
6. How do you handle safe areas on notched devices?
7. How do you implement dark mode in a React Native app?
8. What are common Flexbox layout mistakes in React Native?
9. How do you optimize styling performance in large React Native apps?

---

## 15. Forms & Validation — 8 Questions

📄 [forms-and-validation.md](forms-and-validation.md)

1. Controlled vs uncontrolled inputs in React Native
2. How do you use React Hook Form in React Native?
3. Formik + Yup as an alternative — when to use it?
4. Validation patterns (regex, schema, async validation)
5. Keyboard handling — KeyboardAvoidingView and keyboardShouldPersistTaps
6. Error display UX best practices
7. Multi-step form implementation
8. Accessibility in forms (labels, hints, errors)

---

## 16. Navigation — 8 Questions

📄 [navigation.md](navigation.md)

1. What are the main navigator types in React Navigation, and when do you use each?
2. How do you pass data between screens in React Navigation v6?
3. How do you implement authentication flow with navigation guards?
4. How does deep linking work in React Navigation?
5. What is the difference between `navigate`, `push`, `replace`, and `reset`?
6. How do you implement type-safe navigation in React Navigation v6?
7. How do you handle nested navigation and navigating to a specific tab/screen?
8. What are common React Navigation performance issues and fixes?

---

## 17. Networking — 8 Questions

📄 [networking.md](networking.md)

1. What are the differences between fetch and Axios in React Native?
2. Why doesn't fetch reject on HTTP error status codes, and how do you handle this?
3. How do you implement token refresh with Axios interceptors?
4. How do you handle errors in a React Native API layer?
5. How do you implement retry logic for failed API requests?
6. How do you cancel in-flight requests when a component unmounts?
7. How does TanStack Query change how you architect networking in React Native?
8. How do you secure API communication in React Native?

---

## 18. Push Notifications — 7 Questions

📄 [push-notifications.md](push-notifications.md)

1. Explain FCM and APNs architecture for React Native
2. Compare @react-native-firebase/messaging, Notifee, and expo-notifications
3. How do notification permissions differ on iOS vs Android 13+?
4. Handle notifications in foreground, background, and killed states
5. Deep linking from notification taps
6. Device token registration and backend sync
7. Local notifications vs remote push — when to use each?

---

## 19. Data Persistence — 8 Questions

📄 [data-persistence.md](data-persistence.md)

1. When would you choose AsyncStorage vs MMKV vs SQLite?
2. What are the limitations of AsyncStorage?
3. How does MMKV achieve better performance than AsyncStorage?
4. How do you implement database migrations in SQLite for React Native?
5. How do you securely store sensitive data in React Native?
6. What is Realm, and when would you choose it over SQLite?
7. How do you implement an offline-first architecture in React Native?
8. How do you handle data persistence with Zustand or Redux?

---

## 20. Native Modules & Bridge — 7 Questions

📄 [native-modules-bridge.md](native-modules-bridge.md)

1. Explain the old React Native bridge architecture and its limitations.
2. What is JSI, and how does it differ from the old bridge?
3. How do you create a native module for iOS and Android?
4. How do native modules communicate events back to JavaScript?
5. When should you write a native module vs using an existing library?
6. What are common pitfalls when writing native modules?
7. How do you debug native modules in React Native?

---

## 21. New Architecture — 8 Questions

📄 [new-architecture.md](new-architecture.md)

1. What are the three pillars of the React Native New Architecture?
2. How does Fabric differ from the legacy renderer?
3. What are TurboModules and how do they improve over legacy NativeModules?
4. Explain Codegen and its role in the New Architecture.
5. What is Hermes, and why is it the default JS engine?
6. What are the steps to migrate an existing app to the New Architecture?
7. What are the performance benefits of the New Architecture?
8. What challenges exist with the New Architecture adoption?

---

## 22. Upgrading React Native — 8 Questions

📄 [upgrading-react-native.md](upgrading-react-native.md)

1. How do you use React Native Upgrade Helper?
2. What is a safe step-by-step upgrade process?
3. Common Gradle and CocoaPods failures during upgrades
4. How do you verify library compatibility with New Architecture?
5. What is Bridgeless Mode?
6. Hermes compatibility issues during upgrades
7. Testing checklist after a React Native upgrade
8. When to upgrade one minor version vs jumping versions?

---

## 23. Dependency Injection — 7 Questions

📄 [dependency-injection.md](dependency-injection.md)

1. What is dependency injection and why use it in React Native?
2. How do you implement DI with React Context as a service locator?
3. When would you use InversifyJS vs manual DI in React Native?
4. How do you inject repositories and use cases into ViewModel hooks?
5. What is the difference between constructor injection and prop injection in RN?
6. How does DI improve testability in React Native apps?
7. What are common DI anti-patterns in React Native projects?

---

## 24. Testing — 7 Questions

📄 [testing.md](testing.md)

1. What is the testing pyramid for React Native applications?
2. How do you set up Jest for a React Native project?
3. What is React Native Testing Library (RNTL) and how does it differ from Enzyme?
4. How do you mock native modules and navigation in unit tests?
5. What is Detox and how does it compare to Maestro for E2E testing?
6. How do you test async behavior, hooks, and API calls in RNTL?
7. What should you include in a CI testing pipeline for React Native?

---

## 25. Performance — 8 Questions

📄 [performance.md](performance.md)

1. How do you optimize FlatList performance for a list with 10,000 items?
2. When should you use useMemo and useCallback, and when are they unnecessary?
3. What is Hermes and why does React Native use it?
4. How do you profile a React Native app to find performance bottlenecks?
5. What are the best practices for image optimization in React Native?
6. How do you reduce JavaScript bundle size in a React Native app?
7. Explain the difference between the JS thread and UI thread.
8. What is InteractionManager and when should you use it?

---

## 26. Animations — 7 Questions

📄 [animations.md](animations.md)

1. What is the difference between the Animated API and Reanimated?
2. What are worklets and shared values in Reanimated 3?
3. When would you use LayoutAnimation, and what are its limitations?
4. How do you integrate react-native-gesture-handler with Reanimated?
5. Why must useNativeDriver be false for animating height or width?
6. How do you implement a scroll-linked parallax header?
7. What causes animation jank in React Native and how do you fix it?

---

## 27. Architecture Patterns — 8 Questions

📄 [architecture-patterns.md](architecture-patterns.md)

1. Explain Clean Architecture layers and how they apply to React Native.
2. How do you implement MVVM in React Native?
3. What is the Repository pattern and why use it?
4. Describe a feature-based folder structure for a large React Native app.
5. How do you apply SOLID principles in React Native development?
6. What are error boundaries and where should you place them?
7. How do use cases differ from services in React Native architecture?
8. How do you prevent architecture from becoming over-engineered in React Native?

---

## 28. Publishing — 9 Questions

📄 [publishing.md](publishing.md)

1. Walk through the iOS App Store release process for a React Native app.
2. What is an Android App Bundle (AAB) and how do you sign a release build?
3. Explain CodePush / OTA updates. What are the limitations?
4. How does Expo Updates (EAS Update) differ from CodePush?
5. Describe your versioning strategy for iOS and Android.
6. What is staged rollout and why is it important?
7. What are provisioning profiles and why are they needed on iOS?
8. How do you automate React Native releases with Fastlane?
9. What should be on your pre-release checklist for a production React Native app?

---

## 29. Security — 7 Questions

📄 [security.md](security.md)

1. Why should you never store authentication tokens in AsyncStorage?
2. Explain SSL pinning and when you would implement it.
3. How do you protect API keys in a React Native app?
4. What code obfuscation techniques apply to React Native?
5. Compare secure storage options in React Native.
6. How does jailbreak/root detection work and how should apps respond?
7. What are the top security mistakes in React Native apps?

---

## 30. Advanced Topics — 7 Questions

📄 [advanced-topics.md](advanced-topics.md)

1. When would you choose a monorepo for React Native, and Nx vs Turborepo?
2. Explain brownfield React Native integration.
3. How do you set up CI/CD for a React Native app?
4. How do you decide between Expo and bare React Native?
5. What are micro-frontends in mobile and how are they implemented?
6. How do you configure Metro for a React Native monorepo?
7. What strategies help scale React Native development across multiple teams?

---

## 31. Live Coding Challenges — 11 Questions

📄 [live-coding-challenges.md](live-coding-challenges.md)

1. Build a searchable list with FlatList
2. Counter with useReducer
3. API fetch with loading and error states
4. Optimized list rendering (1000+ items, FlashList)
5. Custom `useNetworkStatus` hook
6. Login form with validation (React Hook Form)
7. Dark mode toggle with Context
8. Debounced search API call
9. Navigation flow — List → Details with params
10. Reanimated box animation across screen
11. System design: Instagram/e-commerce app architecture (state, offline, CI/CD)

---

## Quick Reference by Category

### Fundamentals (Topics 1–6) — 58 Questions
Interview strategy, RN basics, core components, JavaScript/TypeScript, Advanced TypeScript, React (incl. HOC)

### State Management (Topics 7–13) — 69 Questions
Hooks, Context, Redux, Zustand, MobX, TanStack Query, comparisons

### UI & Forms (Topics 14–16) — 25 Questions
Styling, forms/validation, navigation

### Data & Platform (Topics 17–22) — 46 Questions
Networking, push notifications, persistence, native modules, New Architecture, upgrades

### Quality & Delivery (Topics 23–30) — 60 Questions
DI, testing, performance (incl. InteractionManager), animations, patterns, publishing, security, enterprise

### Live Interview Prep (Topic 31) — 11 Questions
10 coding challenges + Instagram/e-commerce system design mock

---

## Learning Path Cross-Reference

| Experience Level | Priority Topics |
|------------------|-----------------|
| **Entry (0–2 yrs)** | 1, 2, 3, 4, 5, 6, 14, 31 |
| **Mid (2–4 yrs)** | 9, 11, 16, 17, 18, 24, 31 |
| **Senior (4+ yrs)** | 13, 20, 21, 22, 25, 26, 27, 31 |
| **Architect** | 23, 28, 29, 30, 31 |

---

*Last updated: July 2026 — React Native 0.73+ / New Architecture era*
