# Introduction: Preparing for React Native Interviews

## Table of Contents
- [Overview](#overview)
- [Interview Preparation Strategies](#interview-preparation-strategies)
- [Types of Interviews](#types-of-interviews)
- [Experience Levels](#experience-levels)
- [Product vs Service Companies](#product-vs-service-companies)
- [Timeline for Preparation](#timeline-for-preparation)
- [Common Mistakes](#common-mistakes)
- [Interview Questions & Answers](#interview-questions--answers)

## Overview

Preparing for React Native interviews requires a strategic approach. This guide provides everything you need to succeed — from understanding the interview process to mastering technical concepts across JavaScript, React, and native mobile development.

### What This Guide Covers

This comprehensive guide covers:
- **Technical Concepts**: All React Native development topics from basics to the New Architecture
- **Practical Examples**: 700+ production-ready TypeScript/React Native code examples
- **Interview Questions**: 160+ questions with detailed answers
- **State Management**: 6 different approaches with detailed comparisons
- **Best Practices**: Industry-standard approaches used at top companies
- **Real-world Scenarios**: Actual interview questions from product and service companies

### Who Should Use This Guide

- 👨‍💻 Entry-level developers (0-2 years)
- 👩‍💻 Mid-level developers (2-4 years)
- 🏗️ Senior developers (4+ years)
- 🎯 React Native architects and tech leads
- 📱 Web developers transitioning to mobile
- 🔄 Flutter or native developers switching to React Native

## Interview Preparation Strategies

### 1. Create a Study Plan

**Week 1-2: Fundamentals**
- React Native basics (components, bridge, Metro, Hermes)
- JavaScript and TypeScript fundamentals
- React hooks and component lifecycle

**Week 3-4: Core Concepts**
- State management (Context, Redux Toolkit, Zustand, TanStack Query)
- Navigation with React Navigation
- Networking and API integration

**Week 5-6: Advanced Topics**
- New Architecture (Fabric, TurboModules, JSI)
- Architecture patterns (Clean Architecture, MVVM)
- Performance optimization and profiling
- Testing (Jest, React Native Testing Library, Detox)

**Week 7-8: Mock Interviews**
- Practice coding challenges on paper or whiteboard
- System design problems for mobile apps
- Behavioral interviews using the STAR method

### 2. Hands-on Practice

**Build Projects:**

```typescript
// Example: Entry point of a React Native app
// Think of this as the front door — every app starts here
import { AppRegistry } from 'react-native';
import App from './App';
import { name as appName } from './app.json';

// Register the root component with the native host
// Like telling the phone: "When you launch this app, show App"
AppRegistry.registerComponent(appName, () => App);
```

```typescript
// App.tsx — Root component of your application
// Think of it as the foundation of a house — everything else is built on top
import React from 'react';
import { SafeAreaView, StatusBar, StyleSheet } from 'react-native';
import { NavigationContainer } from '@react-navigation/native';
import { RootNavigator } from './navigation/RootNavigator';

export default function App(): React.JSX.Element {
  return (
    // SafeAreaView respects notches and status bars
    // Like adding padding so content doesn't hide behind the camera cutout
    <SafeAreaView style={styles.container}>
      <StatusBar barStyle="dark-content" />
      {/* NavigationContainer wraps your entire navigation tree */}
      <NavigationContainer>
        <RootNavigator />
      </NavigationContainer>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#FFFFFF',
  },
});
```

**Key Projects to Build:**
- Todo app with AsyncStorage/MMKV and Context or Zustand
- Weather app with fetch/Axios and TanStack Query
- Social feed with FlatList, pagination, and optimistic updates
- E-commerce app with offline-first architecture and Redux Toolkit

### 3. Review Code Examples

Study existing open-source React Native projects:
- [React Native Community](https://github.com/react-native-community)
- [Expo Examples](https://github.com/expo/examples)
- [Ignite Boilerplate](https://github.com/infinitered/ignite)
- [React Native Paper Examples](https://callstack.github.io/react-native-paper/)

### 4. Research the Company

Before every interview, investigate:
- **Expo vs bare React Native** — which workflow do they use?
- **State management** — Redux, Zustand, MobX, or Context?
- **New Architecture adoption** — are they on Fabric/TurboModules?
- **Release process** — OTA updates with EAS/CodePush, CI/CD pipeline
- **Testing strategy** — unit, integration, E2E coverage expectations

## Types of Interviews

### Phone Screen (Initial Screening)

**Format:** 30-45 minutes  
**Focus:** Basic technical knowledge, communication skills, culture fit

**Topics Covered:**
- React Native fundamentals
- JavaScript/TypeScript basics
- React hooks (useState, useEffect)
- Basic navigation and component structure

### Technical Interview (Coding)

**Format:** 45-60 minutes  
**Focus:** Deep technical knowledge and live coding

**Topics Covered:**
- State management patterns
- Component design and custom hooks
- Performance optimization (FlatList, memoization)
- API integration and error handling
- Platform-specific considerations (iOS vs Android)

### System Design Interview

**Format:** 45-60 minutes  
**Focus:** Large-scale mobile app architecture

**Topics Covered:**
- Offline-first data sync strategies
- Authentication and token refresh flows
- Push notifications architecture
- Module boundaries and monorepo structure
- Trade-offs between Expo and bare workflow

### Behavioral Interview

**Format:** 30-45 minutes  
**Focus:** Soft skills, leadership, and cultural fit

**Topics Covered:**
- Past project experiences (STAR method)
- Cross-platform challenges you solved
- Mentoring and code review practices
- Handling production incidents and hotfixes

## Experience Levels

### Entry-Level (0-2 years)

**Expected Knowledge:**
- React Native basics (View, Text, FlatList, StyleSheet)
- JavaScript/TypeScript fundamentals
- React hooks (useState, useEffect, useRef)
- Basic navigation with React Navigation
- Simple state management with useState and Context

**Interview Focus:**
- Understanding of fundamentals
- Ability to build simple screens from scratch
- Learning capacity and curiosity
- Problem-solving approach

**Preparatory Materials:**
- [React Native Basics](react-native-basics.md)
- [JavaScript & TypeScript](javascript-typescript.md)
- [React Fundamentals](react-fundamentals.md)
- [State Management Overview](state-management-overview.md)

### Mid-Level (2-4 years)

**Expected Knowledge:**
- State management (Redux Toolkit, Zustand, TanStack Query)
- Navigation patterns (stack, tab, drawer, deep linking)
- Networking, caching, and error handling
- Data persistence (AsyncStorage, MMKV, SQLite)
- Testing with Jest and React Native Testing Library
- Performance basics (FlatList optimization, memoization)

**Interview Focus:**
- Architecture decisions and trade-offs
- Code quality and maintainability
- Best practices and patterns
- Debugging production issues

**Preparatory Materials:**
- [Redux Toolkit](state-management-redux.md)
- [Navigation](navigation.md)
- [Networking](networking.md)
- [Data Persistence](data-persistence.md)
- [Testing](testing.md)

### Senior-Level (4-7 years)

**Expected Knowledge:**
- Advanced state management and server state patterns
- Clean Architecture and feature-based folder structure
- New Architecture (Fabric, TurboModules, Codegen)
- Native modules and platform channels
- Advanced performance profiling (Flipper, React DevTools)
- CI/CD, OTA updates, and release management
- Team leadership and mentoring

**Interview Focus:**
- System design for mobile apps
- Trade-off analysis (Expo vs bare, state lib choices)
- Production incident handling
- Technical leadership and mentoring experience

**Preparatory Materials:**
- [State Management Comparison](state-management-comparison.md)
- [New Architecture](new-architecture.md)
- [Architecture Patterns](architecture-patterns.md)
- [Performance](performance.md)
- [Native Modules & Bridge](native-modules-bridge.md)

### Architect Level (7+ years)

**Expected Knowledge:**
- Complete mobile system architecture at scale
- Brownfield integration (adding RN to existing native apps)
- Monorepo strategies (Nx, Turborepo)
- Security (SSL pinning, Keychain, obfuscation)
- Multi-team coordination and technical strategy
- Evaluating build-vs-buy decisions for mobile tooling

**Interview Focus:**
- Large-scale system design
- Technical strategy and roadmap planning
- Team building and hiring
- Long-term platform decisions

**Preparatory Materials:**
- [Architecture Patterns](architecture-patterns.md)
- [Advanced Topics](advanced-topics.md)
- [Security](security.md)
- [Publishing](publishing.md)

## Product vs Service Companies

### Product Companies (Google, Meta, Airbnb, Shopify)

**Interview Style:**
- Deep technical rounds with strong CS fundamentals
- System design focused on scale and performance
- Emphasis on code quality, testing, and maintainability
- Often include take-home assignments or pair programming

**What They Look For:**
- Strong React and JavaScript/TypeScript fundamentals
- Understanding of the New Architecture and its benefits
- Performance optimization experience
- Ability to discuss trade-offs with data

**Preparation Tips:**
```typescript
// Product companies expect you to discuss performance trade-offs
// Example: Why FlatList over ScrollView for long lists

import React, { useCallback } from 'react';
import { FlatList, ListRenderItem, Text, View, StyleSheet } from 'react-native';

interface Product {
  id: string;
  name: string;
  price: number;
}

interface ProductListProps {
  products: Product[];
  onProductPress: (id: string) => void;
}

export function ProductList({ products, onProductPress }: ProductListProps): React.JSX.Element {
  // useCallback prevents re-creating this function on every render
  // FlatList uses referential equality to decide whether to re-render rows
  const renderItem: ListRenderItem<Product> = useCallback(
    ({ item }) => (
      <View style={styles.row}>
        <Text>{item.name}</Text>
        <Text>${item.price.toFixed(2)}</Text>
      </View>
    ),
    [],
  );

  const keyExtractor = useCallback((item: Product) => item.id, []);

  return (
    // FlatList virtualizes rows — only renders what's visible on screen
    // Think of it like a window into a long spreadsheet, not loading every row at once
    <FlatList
      data={products}
      renderItem={renderItem}
      keyExtractor={keyExtractor}
      initialNumToRender={10}
      maxToRenderPerBatch={10}
      windowSize={5}
      removeClippedSubviews
      onEndReachedThreshold={0.5}
    />
  );
}

const styles = StyleSheet.create({
  row: {
    padding: 16,
    flexDirection: 'row',
    justifyContent: 'space-between',
  },
});
```

### Service Companies (TCS, Infosys, Accenture, Wipro, Agencies)

**Interview Style:**
- Broader coverage across multiple technologies
- Practical, project-based questions
- Client communication and requirement gathering
- Faster-paced interviews with less depth per topic

**What They Look For:**
- Ability to deliver working features quickly
- Cross-platform development experience
- Familiarity with common libraries and tools
- Adaptability to different client tech stacks

**Preparation Tips:**
- Be ready to discuss multiple projects in detail
- Know both Expo and bare React Native workflows
- Understand basic Agile/Scrum processes
- Prepare examples of client-facing problem solving

### Startups

**Interview Style:**
- Practical coding exercises
- Full-stack or mobile-generalist expectations
- Culture fit and startup mindset
- Often fewer rounds but higher intensity

**What They Look For:**
- Ability to ship features end-to-end
- Comfort with ambiguity and rapid iteration
- Broad skill set (RN + backend + DevOps basics)

## Timeline for Preparation

### 1-Month Intensive Preparation

**Week 1: Foundation**
- React Native basics and project setup
- JavaScript/TypeScript refresh
- React hooks mastery
- Build a simple multi-screen app

**Week 2: Core Concepts**
- State management deep dive
- Navigation patterns
- API integration with error handling
- Daily coding practice (1-2 hours)

**Week 3: Advanced Topics**
- Performance optimization
- New Architecture overview
- Testing fundamentals
- Mock technical interviews

**Week 4: Final Prep**
- Mock interviews daily
- Review weak areas
- Company-specific research
- Behavioral interview preparation

### 3-Month Comprehensive Preparation

**Month 1: Core Knowledge**
- React Native and React fundamentals
- JavaScript/TypeScript mastery
- Build 2-3 portfolio projects
- State management with Context and Zustand

**Month 2: Advanced Topics**
- Redux Toolkit and TanStack Query
- Architecture patterns
- Native modules basics
- Testing and CI/CD

**Month 3: Interview Skills**
- Daily mock interviews
- System design practice
- Behavioral interview prep
- Company-specific preparation

### 6-Month Career Transition Plan

**Months 1-2:** JavaScript, TypeScript, and React fundamentals  
**Months 3-4:** React Native core concepts and navigation  
**Months 5-6:** State management, testing, and portfolio projects

## Common Mistakes

### 1. Not Practicing Coding

**Mistake:** Reading theory without writing code

**Solution:** Implement every code example yourself. Build at least two complete apps.

```typescript
// Practice by building this counter from scratch — don't just read it
import React, { useState } from 'react';
import { View, Text, Pressable, StyleSheet } from 'react-native';

export function CounterScreen(): React.JSX.Element {
  // useState gives this component memory
  // Think of it as a sticky note that remembers the current count
  const [count, setCount] = useState<number>(0);

  return (
    <View style={styles.container}>
      <Text style={styles.countText}>Count: {count}</Text>
      <Pressable
        style={styles.button}
        onPress={() => setCount((prev) => prev + 1)}
      >
        <Text style={styles.buttonText}>Increment</Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', alignItems: 'center' },
  countText: { fontSize: 32, marginBottom: 20 },
  button: { backgroundColor: '#007AFF', padding: 16, borderRadius: 8 },
  buttonText: { color: '#FFFFFF', fontSize: 16 },
});
```

### 2. Memorizing Without Understanding

**Mistake:** Memorizing answers without understanding the "why"

**Solution:** For every concept, ask yourself: "Why does React Native work this way?" and "When would I choose X over Y?"

### 3. Ignoring JavaScript and TypeScript Fundamentals

**Mistake:** Jumping straight to React Native without solid JS/TS basics

**Solution:** Master closures, async/await, the event loop, and TypeScript generics — interviewers test these heavily.

### 4. Neglecting State Management

**Mistake:** Only knowing useState without understanding global state patterns

**Solution:** Learn at least two state management approaches (Context + Redux Toolkit or Zustand) and know when to use each.

### 5. Not Knowing Platform Differences

**Mistake:** Treating iOS and Android as identical

**Solution:** Understand Platform.OS, platform-specific files (`.ios.tsx`, `.android.tsx`), and native behavioral differences.

```typescript
import { Platform, StyleSheet } from 'react-native';

const styles = StyleSheet.create({
  shadow: Platform.select({
    // iOS uses shadow* properties
    ios: {
      shadowColor: '#000',
      shadowOffset: { width: 0, height: 2 },
      shadowOpacity: 0.1,
      shadowRadius: 4,
    },
    // Android uses elevation
    android: {
      elevation: 4,
    },
    default: {},
  }),
});
```

### 6. Skipping the New Architecture

**Mistake:** Only studying the legacy bridge architecture

**Solution:** Understand JSI, Fabric, TurboModules, and Hermes — these are increasingly common interview topics in 2024+.

### 7. Not Preparing Behavioral Questions

**Mistake:** Focusing only on technical preparation

**Solution:** Prepare 5-7 STAR stories covering leadership, conflict resolution, debugging production issues, and learning new technology.

## Interview Questions & Answers

### Q1: How should I approach a React Native interview?

**Answer:**

A successful React Native interview requires strategic preparation across multiple areas:

**Technical Preparation:**
- Master JavaScript and TypeScript fundamentals (closures, async/await, generics)
- Understand React hooks deeply (useState, useEffect, useCallback, useMemo, useRef)
- Learn state management patterns (Context, Redux Toolkit, Zustand, TanStack Query)
- Study the component lifecycle, reconciliation, and performance optimization
- Know the difference between the legacy bridge and the New Architecture (JSI, Fabric)

**Practical Preparation:**
- Build 2-3 portfolio projects with clean architecture
- Contribute to open-source React Native libraries
- Practice coding challenges on LeetCode (Easy/Medium JavaScript)
- Be ready to whiteboard component trees and data flows

**Communication Skills:**
- Explain your thought process out loud while coding
- Ask clarifying questions before jumping into solutions
- Discuss trade-offs (Expo vs bare, Context vs Redux, etc.)
- Show enthusiasm for mobile development and continuous learning

```typescript
// Be prepared to discuss your code structure in interviews
// Example: Feature-based folder structure

// src/features/auth/screens/LoginScreen.tsx
import React, { useState } from 'react';
import { View, TextInput, Pressable, Text, ActivityIndicator } from 'react-native';
import { useAuth } from '../hooks/useAuth';

export function LoginScreen(): React.JSX.Element {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const { login, isLoading, error } = useAuth();

  const handleLogin = async (): Promise<void> => {
    // Always validate input before making API calls
    if (!email.trim() || !password.trim()) return;
    await login({ email: email.trim(), password });
  };

  return (
    <View style={{ flex: 1, padding: 24, justifyContent: 'center' }}>
      <TextInput
        placeholder="Email"
        value={email}
        onChangeText={setEmail}
        keyboardType="email-address"
        autoCapitalize="none"
        style={{ borderWidth: 1, borderColor: '#CCC', padding: 12, marginBottom: 12 }}
      />
      <TextInput
        placeholder="Password"
        value={password}
        onChangeText={setPassword}
        secureTextEntry
        style={{ borderWidth: 1, borderColor: '#CCC', padding: 12, marginBottom: 12 }}
      />
      {error && <Text style={{ color: 'red', marginBottom: 12 }}>{error}</Text>}
      <Pressable onPress={handleLogin} disabled={isLoading}>
        {isLoading ? <ActivityIndicator /> : <Text>Login</Text>}
      </Pressable>
    </View>
  );
}
```

**Interview Day Tips:**
- Test your setup if it's a live coding interview (VS Code, Expo Go, simulator)
- Start with a simple working solution, then optimize
- Mention testing, accessibility, and error handling even if not asked
- Send a thank-you email referencing specific discussion points

### Q2: What is expected at entry, mid, senior, and architect levels?

**Answer:**

Each level has distinct expectations for depth and breadth:

**Entry-Level (0-2 years):**
- Build screens with core components (View, Text, FlatList, Image)
- Use hooks correctly (useState, useEffect)
- Navigate between screens with React Navigation
- Make basic API calls with fetch or Axios
- Understand the difference between functional and class components

**Mid-Level (2-4 years):**
- Design reusable component libraries
- Implement global state with Redux Toolkit or Zustand
- Handle offline scenarios and data persistence
- Write unit and integration tests
- Optimize list performance and reduce unnecessary re-renders
- Debug issues using Flipper, React DevTools, and native logs

**Senior-Level (4-7 years):**
- Architect feature modules with clear boundaries
- Evaluate and choose state management, navigation, and persistence strategies
- Implement native modules or TurboModules when needed
- Lead performance audits and establish coding standards
- Mentor junior developers and conduct code reviews
- Own release processes including OTA updates

**Architect Level (7+ years):**
- Design multi-app or monorepo mobile platforms
- Make build-vs-buy decisions for tooling and infrastructure
- Plan New Architecture migration strategies
- Define security, testing, and CI/CD standards across teams
- Communicate technical vision to stakeholders

```typescript
// Senior-level code: Custom hook abstracting complex logic
// Think of this as a reusable recipe — any screen can use it

import { useState, useEffect, useCallback } from 'react';

interface UsePaginatedFetchResult<T> {
  data: T[];
  isLoading: boolean;
  error: string | null;
  hasMore: boolean;
  loadMore: () => void;
  refresh: () => void;
}

export function usePaginatedFetch<T>(
  fetchPage: (page: number) => Promise<{ items: T[]; hasMore: boolean }>,
): UsePaginatedFetchResult<T> {
  const [data, setData] = useState<T[]>([]);
  const [page, setPage] = useState(1);
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const [hasMore, setHasMore] = useState(true);

  const loadPage = useCallback(
    async (pageNum: number, append: boolean) => {
      setIsLoading(true);
      setError(null);
      try {
        const result = await fetchPage(pageNum);
        setData((prev) => (append ? [...prev, ...result.items] : result.items));
        setHasMore(result.hasMore);
        setPage(pageNum);
      } catch (err) {
        setError(err instanceof Error ? err.message : 'Unknown error');
      } finally {
        setIsLoading(false);
      }
    },
    [fetchPage],
  );

  useEffect(() => {
    loadPage(1, false);
  }, [loadPage]);

  const loadMore = useCallback(() => {
    if (!isLoading && hasMore) {
      loadPage(page + 1, true);
    }
  }, [isLoading, hasMore, page, loadPage]);

  const refresh = useCallback(() => {
    loadPage(1, false);
  }, [loadPage]);

  return { data, isLoading, error, hasMore, loadMore, refresh };
}
```

### Q3: How do product company interviews differ from service company interviews?

**Answer:**

**Product Companies** optimize for depth and scale:

| Aspect | Product Company | Service Company |
|--------|----------------|-----------------|
| Technical depth | Very deep on 2-3 topics | Broader, moderate depth |
| Coding rounds | Algorithm + RN-specific | Practical feature building |
| System design | Mobile architecture at scale | Client project architecture |
| Take-home | Common (4-8 hours) | Less common |
| CS fundamentals | Heavily tested | Moderately tested |
| Culture fit | Strong emphasis | Moderate emphasis |

**Product Company Example Questions:**
- "How would you implement infinite scroll with offline caching for 10M users?"
- "Explain the React Native New Architecture and when you'd migrate."
- "Design a real-time chat feature with optimistic UI updates."

**Service Company Example Questions:**
- "How do you handle different client requirements for iOS vs Android?"
- "Describe a React Native project you delivered end-to-end."
- "How do you estimate and communicate timelines to clients?"

**How to Prepare for Each:**

For product companies, prioritize depth — know one state management library extremely well, understand performance profiling tools, and practice system design.

For service companies, prioritize breadth — know multiple state management options, both Expo and bare workflows, and prepare detailed project stories demonstrating delivery under constraints.

### Q4: What timeline should I follow for interview preparation?

**Answer:**

Choose a timeline based on your current level and target role:

**2 Weeks (Emergency Prep):**
- Day 1-3: React Native basics + React hooks review
- Day 4-6: State management + navigation
- Day 7-9: JavaScript/TypeScript interview questions
- Day 10-12: Mock interviews and weak area review
- Day 13-14: Company research and behavioral prep

**1 Month (Recommended Minimum):**
- Week 1: Fundamentals (RN basics, JS/TS, React hooks)
- Week 2: Core concepts (state management, navigation, networking)
- Week 3: Advanced topics (performance, testing, New Architecture overview)
- Week 4: Mock interviews, portfolio review, behavioral prep

**3 Months (Comprehensive):**
- Month 1: Deep fundamentals + 2 portfolio projects
- Month 2: Advanced patterns + testing + native modules intro
- Month 3: System design + mock interviews + company-specific prep

```typescript
// Track your preparation progress with a checklist app concept
interface PrepTopic {
  id: string;
  name: string;
  completed: boolean;
  priority: 'high' | 'medium' | 'low';
}

const PREP_CHECKLIST: PrepTopic[] = [
  { id: '1', name: 'React Native Basics', completed: false, priority: 'high' },
  { id: '2', name: 'JavaScript & TypeScript', completed: false, priority: 'high' },
  { id: '3', name: 'React Hooks', completed: false, priority: 'high' },
  { id: '4', name: 'State Management', completed: false, priority: 'high' },
  { id: '5', name: 'Navigation', completed: false, priority: 'medium' },
  { id: '6', name: 'Networking & Caching', completed: false, priority: 'medium' },
  { id: '7', name: 'Testing', completed: false, priority: 'medium' },
  { id: '8', name: 'Performance', completed: false, priority: 'medium' },
  { id: '9', name: 'New Architecture', completed: false, priority: 'low' },
  { id: '10', name: 'System Design', completed: false, priority: 'low' },
];
```

**Daily Routine (1-2 hours):**
1. 30 min — Read one topic section
2. 30 min — Code the examples without looking
3. 30 min — Answer 3-5 interview questions out loud
4. Optional — One LeetCode Easy/Medium in JavaScript

### Q5: What are the most common mistakes candidates make?

**Answer:**

**Top 7 Mistakes and How to Avoid Them:**

**1. Treating React Native as "just React for mobile"**
- RN has unique concerns: bridge/JSI communication, platform differences, native modules, app lifecycle
- Study platform-specific behavior and mobile UX patterns

**2. Not understanding asynchronous JavaScript**
- Mobile apps are inherently async (API calls, storage, animations)
- Master Promises, async/await, and error handling patterns

**3. Over-engineering state management**
- Using Redux for a todo app signals poor judgment
- Know when useState/Context is sufficient vs when you need global state

**4. Ignoring list performance**
- Using ScrollView with 100+ items instead of FlatList is a red flag
- Always mention `keyExtractor`, `getItemLayout`, and memoization for lists

**5. Not handling loading and error states**
- Showing only the happy path demonstrates inexperience
- Always implement loading, error, and empty states

```typescript
// Production-ready pattern: handle all UI states
type AsyncState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; message: string };

function DataScreen(): React.JSX.Element {
  const [state, setState] = useState<AsyncState<User[]>>({ status: 'idle' });

  useEffect(() => {
    setState({ status: 'loading' });
    fetchUsers()
      .then((data) => setState({ status: 'success', data }))
      .catch((err) =>
        setState({ status: 'error', message: err.message }),
      );
  }, []);

  switch (state.status) {
    case 'loading':
      return <ActivityIndicator size="large" />;
    case 'error':
      return <Text>Error: {state.message}</Text>;
    case 'success':
      return state.data.length === 0
        ? <Text>No users found</Text>
        : <UserList users={state.data} />;
    default:
      return null;
  }
}
```

**6. Being unable to explain previous project decisions**
- Interviewers ask "Why did you choose X?" — have clear answers
- Discuss trade-offs you considered and rejected

**7. Not asking questions at the end**
- Ask about their RN version, New Architecture status, release cadence, and team structure
- Shows genuine interest and helps you evaluate the role

### Q6: Should I only prepare for React Native-specific topics?

**Answer:**

**No! React Native interviews cover four main areas:**

**1. React Native-Specific (35%)**
- Components, styling, platform differences
- Navigation, native modules, New Architecture
- Performance (FlatList, Hermes, profiling)

**2. JavaScript/TypeScript (30%)**
- Closures, prototypes, event loop
- async/await, Promises, error handling
- TypeScript generics, utility types, type narrowing

**3. React Fundamentals (25%)**
- Hooks, lifecycle, reconciliation
- State management patterns
- Component composition and custom hooks

**4. System Design & CS Fundamentals (10%)**
- Mobile app architecture
- Offline-first data sync
- Authentication flows
- Basic data structures and algorithms

```typescript
// Example combining RN + CS fundamentals: efficient caching layer
class ApiCache<T> {
  // Map provides O(1) lookup — better than plain objects for frequent get/set
  private cache = new Map<string, { data: T; expiry: number }>();

  get(key: string): T | null {
    const entry = this.cache.get(key);
    if (!entry) return null;

    // Check if cache entry has expired (TTL pattern)
    if (Date.now() > entry.expiry) {
      this.cache.delete(key);
      return null;
    }

    return entry.data;
  }

  set(key: string, data: T, ttlMs: number = 300_000): void {
    this.cache.set(key, { data, expiry: Date.now() + ttlMs });
  }

  invalidate(key: string): void {
    this.cache.delete(key);
  }

  clear(): void {
    this.cache.clear();
  }
}

// Usage in a React Native service layer
const userCache = new ApiCache<User>();

export async function getUser(id: string): Promise<User> {
  const cached = userCache.get(id);
  if (cached) return cached;

  const response = await fetch(`https://api.example.com/users/${id}`);
  const user: User = await response.json();
  userCache.set(id, user);
  return user;
}
```

**Skills Beyond React Native:**
- Problem-solving and debugging methodology
- Clear communication of technical decisions
- Collaboration and code review practices
- Continuous learning mindset

### Q7: What projects should I build for my portfolio?

**Answer:**

Build diverse projects that showcase different skills. Each project should have clean code, a README, tests, and Git history.

**1. Task Manager (Context/Zustand + MMKV)**
```typescript
// Demonstrates: State management, persistence, TypeScript
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';
import { MMKV } from 'react-native-mmkv';

const storage = new MMKV({ id: 'task-storage' });

const mmkvStorage = {
  getItem: (name: string) => storage.getString(name) ?? null,
  setItem: (name: string, value: string) => storage.set(name, value),
  removeItem: (name: string) => storage.delete(name),
};

interface Task {
  id: string;
  title: string;
  completed: boolean;
  createdAt: string;
}

interface TaskStore {
  tasks: Task[];
  addTask: (title: string) => void;
  toggleTask: (id: string) => void;
  deleteTask: (id: string) => void;
}

export const useTaskStore = create<TaskStore>()(
  persist(
    (set) => ({
      tasks: [],
      addTask: (title) =>
        set((state) => ({
          tasks: [
            ...state.tasks,
            {
              id: Date.now().toString(),
              title,
              completed: false,
              createdAt: new Date().toISOString(),
            },
          ],
        })),
      toggleTask: (id) =>
        set((state) => ({
          tasks: state.tasks.map((t) =>
            t.id === id ? { ...t, completed: !t.completed } : t,
          ),
        })),
      deleteTask: (id) =>
        set((state) => ({
          tasks: state.tasks.filter((t) => t.id !== id),
        })),
    }),
    { name: 'tasks', storage: createJSONStorage(() => mmkvStorage) },
  ),
);
```

**2. Weather App (TanStack Query + Location)**
- Demonstrates: Server state, caching, geolocation, error handling
- Use OpenWeatherMap API with stale-while-revalidate caching

**3. Social Feed (FlatList + Pagination + Optimistic Updates)**
- Demonstrates: Performance, infinite scroll, optimistic UI
- Implement pull-to-refresh and like/unlike with optimistic updates

**4. E-commerce App (Redux Toolkit + Offline-First)**
- Multi-screen flow: browse → detail → cart → checkout
- Offline cart persistence with Redux Persist
- Feature-based folder structure

**Key Project Requirements:**
- TypeScript throughout (no `any` types)
- Proper error, loading, and empty states
- At least basic unit tests for hooks and reducers
- README with setup instructions and architecture overview
- Consistent Git commits showing development progression
- ESLint + Prettier configured

---

## Navigation

**Previous:** [Live Coding Challenges](live-coding-challenges.md)

**Next:** [React Native Basics](react-native-basics.md)
