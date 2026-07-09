# Components & Styling

**Navigation:** [← State Management Comparison](state-management-comparison.md) | [Forms & Validation →](forms-and-validation.md)

---

## Table of Contents

- [Overview](#overview)
- [Theory](#theory)
  - [Flexbox Layout Model](#flexbox-layout-model)
  - [StyleSheet API](#stylesheet-api)
  - [Responsive Design](#responsive-design)
  - [Platform-Specific Styles](#platform-specific-styles)
  - [Styled Components](#styled-components)
  - [Safe Area Handling](#safe-area-handling)
  - [Dark Mode](#dark-mode)
- [Code Examples](#code-examples)
- [Interview Questions & Answers](#interview-questions--answers)
- [Best Practices Summary](#best-practices-summary)

---

## Overview

Styling in React Native is fundamentally different from web CSS. Instead of cascading stylesheets, React Native uses a JavaScript-based styling system built on **Flexbox** as the default layout engine. Understanding Flexbox, the `StyleSheet` API, responsive patterns, platform differences, and safe area handling is essential for building polished, cross-platform mobile UIs.

This guide covers the core styling concepts you'll encounter in React Native interviews, from layout fundamentals to production patterns for dark mode and responsive design.

---

## Theory

### Flexbox Layout Model

React Native uses **Yoga**, a cross-platform Flexbox implementation. Unlike the web, where `flexDirection` defaults to `row`, React Native defaults to **`column`**.

| Property | Description | Default (RN) |
|----------|-------------|--------------|
| `flexDirection` | Main axis direction | `column` |
| `justifyContent` | Alignment along main axis | `flex-start` |
| `alignItems` | Alignment along cross axis | `stretch` |
| `flex` | Grow/shrink factor | `0` |
| `flexWrap` | Wrap children to next line | `nowrap` |

Key differences from web CSS:

- **No `display` property** — all `<View>` components are flex containers by default.
- **No cascade** — styles apply only to the element they're assigned to.
- **No units** — all dimensions are unitless numbers interpreted as density-independent pixels (dp).
- **Percentage values** are supported for width, height, padding, and margin.

### StyleSheet API

`StyleSheet.create()` validates style properties at creation time and sends a style ID to the native side instead of a full style object on every render. This improves performance and catches typos early.

```typescript
const styles = StyleSheet.create({
  container: { flex: 1, padding: 16 },
});
```

Styles can be composed using arrays — later styles override earlier ones:

```typescript
<View style={[styles.base, isActive && styles.active, customStyle]} />
```

### Responsive Design

React Native provides two primary APIs for screen dimensions:

1. **`Dimensions.get('window')`** — Static snapshot at call time; does not update on rotation or split-screen.
2. **`useWindowDimensions()`** — Hook that re-renders when dimensions change (rotation, foldables, iPad split view).

For scalable layouts, combine breakpoints with `useWindowDimensions()` or use libraries like `react-native-responsive-screen`.

### Platform-Specific Styles

Use `Platform.OS`, `Platform.select()`, or platform-specific file extensions:

- `Component.ios.tsx` / `Component.android.tsx`
- `styles.ios.ts` / `styles.android.ts`

Metro bundler resolves the correct file per platform automatically.

### Styled Components

`styled-components/native` (or `@emotion/native`) brings CSS-in-JS to React Native. It supports theming, dynamic props, and component composition. Trade-offs include bundle size and runtime overhead compared to `StyleSheet.create()`.

### Safe Area Handling

Notched devices, dynamic islands, and home indicators require respecting system insets. Use `react-native-safe-area-context`:

- `SafeAreaProvider` — Wrap your app root.
- `SafeAreaView` — Applies padding for safe insets.
- `useSafeAreaInsets()` — Fine-grained control for custom headers/footers.

Avoid hardcoding status bar heights — they differ across devices and orientations.

### Dark Mode

React Native supports system appearance via `Appearance` API and `useColorScheme()` hook. Production apps should:

- Define light/dark color tokens in a theme object.
- React to system changes with `Appearance.addChangeListener`.
- Persist user preference (system/light/dark) in storage.
- Use `StatusBar` with `barStyle` appropriate to the theme.

---

## Code Examples

### Flexbox Card Layout

```typescript
import React from 'react';
import { View, Text, StyleSheet, Image } from 'react-native';

interface ProductCardProps {
  title: string;
  price: string;
  imageUrl: string;
}

export function ProductCard({ title, price, imageUrl }: ProductCardProps): React.JSX.Element {
  return (
    <View style={styles.card}>
      <Image source={{ uri: imageUrl }} style={styles.image} />
      <View style={styles.content}>
        <Text style={styles.title} numberOfLines={2}>{title}</Text>
        <Text style={styles.price}>{price}</Text>
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    flexDirection: 'row',
    backgroundColor: '#FFFFFF',
    borderRadius: 12,
    padding: 12,
    marginVertical: 8,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.1,
    shadowRadius: 4,
    elevation: 3,
  },
  image: {
    width: 80,
    height: 80,
    borderRadius: 8,
  },
  content: {
    flex: 1,
    marginLeft: 12,
    justifyContent: 'space-between',
  },
  title: {
    fontSize: 16,
    fontWeight: '600',
    color: '#1A1A1A',
  },
  price: {
    fontSize: 18,
    fontWeight: '700',
    color: '#2563EB',
  },
});
```

### Responsive Layout with useWindowDimensions

```typescript
import React from 'react';
import { View, Text, StyleSheet, useWindowDimensions } from 'react-native';

type Breakpoint = 'phone' | 'tablet' | 'desktop';

function getBreakpoint(width: number): Breakpoint {
  if (width >= 1024) return 'desktop';
  if (width >= 768) return 'tablet';
  return 'phone';
}

export function ResponsiveGrid({ children }: { children: React.ReactNode }): React.JSX.Element {
  const { width } = useWindowDimensions();
  const breakpoint = getBreakpoint(width);

  const columns = breakpoint === 'phone' ? 1 : breakpoint === 'tablet' ? 2 : 3;
  const itemWidth = `${100 / columns}%` as `${number}%`;

  return (
    <View style={styles.grid}>
      {React.Children.map(children, (child, index) => (
        <View key={index} style={[styles.gridItem, { width: itemWidth }]}>
          {child}
        </View>
      ))}
    </View>
  );
}

const styles = StyleSheet.create({
  grid: {
    flexDirection: 'row',
    flexWrap: 'wrap',
  },
  gridItem: {
    padding: 8,
  },
});
```

### Platform-Specific Styles

```typescript
import { Platform, StyleSheet } from 'react-native';

const styles = StyleSheet.create({
  header: {
    paddingTop: Platform.select({ ios: 12, android: 8, default: 8 }),
    ...Platform.select({
      ios: {
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 1 },
        shadowOpacity: 0.15,
        shadowRadius: 3,
      },
      android: {
        elevation: 4,
      },
    }),
  },
});
```

### Styled Components with Theme

```typescript
import styled, { ThemeProvider } from 'styled-components/native';

interface Theme {
  colors: {
    primary: string;
    background: string;
    text: string;
  };
  spacing: {
    sm: number;
    md: number;
    lg: number;
  };
}

const lightTheme: Theme = {
  colors: { primary: '#2563EB', background: '#FFFFFF', text: '#1A1A1A' },
  spacing: { sm: 8, md: 16, lg: 24 },
};

const darkTheme: Theme = {
  colors: { primary: '#60A5FA', background: '#0F172A', text: '#F8FAFC' },
  spacing: { sm: 8, md: 16, lg: 24 },
};

const Container = styled.View`
  flex: 1;
  background-color: ${({ theme }) => theme.colors.background};
  padding: ${({ theme }) => theme.spacing.md}px;
`;

const Title = styled.Text`
  font-size: 24px;
  font-weight: 700;
  color: ${({ theme }) => theme.colors.text};
`;

export function ThemedScreen({ isDark }: { isDark: boolean }): React.JSX.Element {
  return (
    <ThemeProvider theme={isDark ? darkTheme : lightTheme}>
      <Container>
        <Title>Welcome</Title>
      </Container>
    </ThemeProvider>
  );
}
```

### Safe Area and Dark Mode Integration

```typescript
import React, { useMemo } from 'react';
import { StatusBar, useColorScheme, StyleSheet } from 'react-native';
import { SafeAreaProvider, SafeAreaView } from 'react-native-safe-area-context';

interface ColorScheme {
  background: string;
  text: string;
  card: string;
}

const palettes: Record<'light' | 'dark', ColorScheme> = {
  light: { background: '#F8FAFC', text: '#0F172A', card: '#FFFFFF' },
  dark: { background: '#0F172A', text: '#F8FAFC', card: '#1E293B' },
};

export function AppShell({ children }: { children: React.ReactNode }): React.JSX.Element {
  const scheme = useColorScheme() ?? 'light';
  const colors = palettes[scheme];

  const styles = useMemo(
    () =>
      StyleSheet.create({
        safe: { flex: 1, backgroundColor: colors.background },
      }),
    [colors.background],
  );

  return (
    <SafeAreaProvider>
      <SafeAreaView style={styles.safe} edges={['top', 'left', 'right']}>
        <StatusBar barStyle={scheme === 'dark' ? 'light-content' : 'dark-content'} />
        {children}
      </SafeAreaView>
    </SafeAreaProvider>
  );
}
```

---

## Interview Questions & Answers

### Q1: How does Flexbox work in React Native, and how does it differ from web CSS?

**Answer:**

React Native uses Yoga, a Flexbox implementation where every `<View>` is a flex container by default. The critical difference is the **default `flexDirection: 'column'`** — on the web it defaults to `row`.

Other key differences:

- **No cascade** — styles don't inherit from parent to child (except `Text` nesting inherits text styles).
- **No `display` property** — you cannot switch between block/inline/flex.
- **Unitless numbers** — `width: 100` means 100 density-independent pixels, not 100px or 100%.
- **`position: 'absolute'`** positions relative to the parent, not the viewport.
- **`flex: 1`** is the most common pattern to fill remaining space in a column layout.

In interviews, demonstrate understanding by explaining a typical screen layout: a header (fixed height), scrollable content (`flex: 1`), and a bottom tab bar (fixed height) — all in a column flex container.

```typescript
<View style={{ flex: 1 }}>
  <Header />           {/* fixed height */}
  <ScrollView style={{ flex: 1 }} />  {/* fills remaining space */}
  <TabBar />           {/* fixed height */}
</View>
```

---

### Q2: Why should you use `StyleSheet.create()` instead of inline style objects?

**Answer:**

`StyleSheet.create()` provides three benefits:

1. **Performance** — Style objects are registered once and referenced by ID on the native bridge, reducing serialization overhead on every render.
2. **Validation** — Invalid style property names are flagged early (in dev mode).
3. **Organization** — Styles are colocated but separated from JSX, improving readability.

Inline styles create a new object reference on every render, which can cause unnecessary re-renders in memoized child components:

```typescript
// Bad — new object every render, breaks React.memo equality
<View style={{ flex: 1, padding: 16 }} />

// Good — stable reference
const styles = StyleSheet.create({ container: { flex: 1, padding: 16 } });
<View style={styles.container} />
```

Use inline styles only for truly dynamic values (e.g., `{ width: progress * 100 }`) and combine with static styles via arrays: `style={[styles.bar, { width: progress }]}`.

---

### Q3: What is the difference between `Dimensions.get()` and `useWindowDimensions()`?

**Answer:**

| Feature | `Dimensions.get('window')` | `useWindowDimensions()` |
|---------|---------------------------|------------------------|
| Updates on rotation | No (unless listener added) | Yes, triggers re-render |
| Usage | Module-level constants | Inside components (hook) |
| Split-screen / foldables | Requires manual listener | Handles automatically |
| Performance | No re-renders | Re-renders on change |

```typescript
// Static — won't update on rotation
const { width } = Dimensions.get('window');

// Reactive — preferred for responsive layouts
const { width, height, fontScale, scale } = useWindowDimensions();
```

For responsive design, prefer `useWindowDimensions()` with breakpoint logic. Use `Dimensions.addEventListener('change', handler)` only when you need dimension updates outside a React component (rare).

Also note: `'window'` vs `'screen'` — `window` excludes system UI (status bar, nav bar); `screen` is the full physical screen.

---

### Q4: How do you implement platform-specific styles in React Native?

**Answer:**

React Native offers four approaches, from simplest to most separation:

**1. `Platform.select()`** — Best for small differences:

```typescript
paddingTop: Platform.select({ ios: 20, android: 0 }),
```

**2. `Platform.OS` conditionals in StyleSheet:**

```typescript
...(Platform.OS === 'ios' ? iosShadow : androidElevation),
```

**3. Platform-specific file extensions** — Metro resolves automatically:

```
Button.ios.tsx
Button.android.tsx
Button.tsx        // fallback
```

**4. Separate style files:**

```
styles/index.ios.ts
styles/index.android.ts
```

Interview tip: Mention that iOS uses `shadow*` properties while Android uses `elevation`. For truly native look-and-feel, platform-specific components (not just styles) are often necessary — e.g., iOS uses native navigation patterns vs Material Design on Android.

---

### Q5: When would you choose styled-components over StyleSheet?

**Answer:**

**Choose styled-components when:**

- You need **theming** with dynamic token switching (light/dark).
- Components have **prop-driven styles** (`color={isActive ? 'red' : 'blue'}`).
- Your team comes from a **web React background** with CSS-in-JS experience.
- You want **component-level encapsulation** with automatic unique class names.

**Choose StyleSheet when:**

- **Performance is critical** — StyleSheet has zero runtime overhead.
- The app is **large** and bundle size matters.
- Styles are mostly **static** with minimal dynamic variation.
- You want **React Native idiomatic** patterns.

```typescript
// styled-components — dynamic, readable for complex variants
const Button = styled.Pressable<{ variant: 'primary' | 'secondary' }>`
  background-color: ${({ variant, theme }) =>
    variant === 'primary' ? theme.colors.primary : 'transparent'};
  padding: 12px 24px;
  border-radius: 8px;
`;
```

Hybrid approach is common: `StyleSheet` for layout, styled-components for themed UI primitives.

---

### Q6: How do you handle safe areas on notched devices?

**Answer:**

Never hardcode status bar or home indicator heights. Use `react-native-safe-area-context`:

**Setup:**

```typescript
import { SafeAreaProvider } from 'react-native-safe-area-context';

export default function App() {
  return (
    <SafeAreaProvider>
      <NavigationContainer>{/* ... */}</NavigationContainer>
    </SafeAreaProvider>
  );
}
```

**Three consumption patterns:**

1. **`SafeAreaView`** — Automatic padding on specified edges:

```typescript
<SafeAreaView edges={['top', 'bottom']} style={{ flex: 1 }}>
  {children}
</SafeAreaView>
```

2. **`useSafeAreaInsets()`** — Manual control for custom headers:

```typescript
const insets = useSafeAreaInsets();
<View style={{ paddingTop: insets.top, height: 56 + insets.top }}>
  <HeaderContent />
</View>
```

3. **`initialWindowMetrics`** — SSR/initial render optimization to prevent layout jump.

Common interview follow-up: React Navigation's header handles top inset automatically. Bottom tabs need `SafeAreaView` or `tabBarStyle: { paddingBottom: insets.bottom }` for home indicator clearance.

---

### Q7: How do you implement dark mode in a React Native app?

**Answer:**

A production dark mode implementation has four layers:

**1. Detect system preference:**

```typescript
import { useColorScheme } from 'react-native';
const scheme = useColorScheme(); // 'light' | 'dark' | null
```

**2. Define theme tokens:**

```typescript
const themes = {
  light: { bg: '#FFFFFF', text: '#000000', primary: '#2563EB' },
  dark: { bg: '#0F172A', text: '#F8FAFC', primary: '#60A5FA' },
};
```

**3. Provide theme via Context:**

```typescript
const ThemeContext = createContext(themes.light);
export const useTheme = () => useContext(ThemeContext);
```

**4. Handle user override** — Store preference (`'system' | 'light' | 'dark'`) in AsyncStorage/MMKV and listen for system changes:

```typescript
useEffect(() => {
  const sub = Appearance.addChangeListener(({ colorScheme }) => {
    if (userPreference === 'system') setTheme(colorScheme);
  });
  return () => sub.remove();
}, [userPreference]);
```

Don't forget: `StatusBar` barStyle, navigation theme, splash screen, and third-party component libraries all need theme awareness.

---

### Q8: What are common Flexbox layout mistakes in React Native?

**Answer:**

**1. Forgetting default column direction** — Developers from web expect horizontal layouts by default. Always set `flexDirection: 'row'` explicitly when needed.

**2. Using `flex: 1` on everything** — Only apply to elements that should expand. Siblings without flex keep their intrinsic size.

**3. Expecting text truncation without width constraint** — `numberOfLines={1}` requires a bounded width (`flex: 1` on Text inside a row, or explicit `width`).

**4. Ignoring `alignItems` default `stretch`** — Children stretch to fill cross axis. Use `alignSelf: 'flex-start'` to prevent unwanted stretching.

**5. Nesting ScrollViews without `flex: 1`** — ScrollView inside a flex container needs bounded height:

```typescript
<View style={{ flex: 1 }}>
  <ScrollView contentContainerStyle={{ flexGrow: 1 }}>
    {/* content */}
  </ScrollView>
</View>
```

**6. Using percentage heights incorrectly** — Percentage height requires parent with explicit height. Prefer `flex: 1`.

**7. Shadow on Android** — iOS `shadow*` props don't work on Android; use `elevation` instead.

---

### Q9: How do you optimize styling performance in large React Native apps?

**Answer:**

**1. Always use `StyleSheet.create()`** for static styles — avoids object allocation per render.

**2. Memoize dynamic styles** with `useMemo`:

```typescript
const dynamicStyle = useMemo(
  () => ({ backgroundColor: isActive ? colors.active : colors.inactive }),
  [isActive, colors],
);
```

**3. Avoid inline style arrays with new objects:**

```typescript
// Bad
style={[styles.box, { marginTop: spacing }]}  // OK if spacing is primitive
style={[styles.box, computeStyle(props)]}        // Bad if computeStyle returns new object
```

**4. Use `React.memo` on styled list items** — Prevent re-rendering unchanged rows in FlatList.

**5. Prefer `useWindowDimensions` over `Dimensions` listeners** — Cleaner subscription lifecycle.

**6. Avoid deeply nested View hierarchies** — Flatten layouts where possible; each View is a native view.

**7. Use `removeClippedSubviews` on Android** for long lists with complex item layouts.

**8. Profile with Flipper/React DevTools** — Identify components re-rendering due to style reference changes.

---

## Best Practices Summary

| Practice | Reason |
|----------|--------|
| Use `StyleSheet.create()` for static styles | Performance and validation |
| Prefer `useWindowDimensions()` over `Dimensions.get()` | Reactive to orientation changes |
| Use `react-native-safe-area-context` | Correct inset handling on all devices |
| Define theme tokens, not raw colors | Enables dark mode and consistency |
| Use `Platform.select()` for minor differences | Keeps code in one file |
| Use platform file extensions for major differences | Clean separation |
| Test on multiple screen sizes and orientations | Catches responsive layout bugs |
| Flatten View hierarchies where possible | Reduces native view count |

---

**Navigation:** [← State Management Comparison](state-management-comparison.md) | [Forms & Validation →](forms-and-validation.md)
