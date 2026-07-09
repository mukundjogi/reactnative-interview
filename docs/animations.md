# Animations in React Native

## Table of Contents

- [Animation Fundamentals in React Native](#animation-fundamentals-in-react-native)
- [Animated API](#animated-api)
- [Reanimated 3 — Worklets and Shared Values](#reanimated-3--worklets-and-shared-values)
- [LayoutAnimation](#layoutanimation)
- [Gesture Handler Integration](#gesture-handler-integration)
- [Choosing the Right Animation Approach](#choosing-the-right-animation-approach)
- [Performance Best Practices](#performance-best-practices)
- [Interview Questions & Answers](#interview-questions--answers)
- [Navigation](#navigation)

---

## Animation Fundamentals in React Native

Animations in React Native can run on two threads:

| Thread | API | Best For |
|--------|-----|----------|
| **UI (Native)** | Reanimated, Animated + `useNativeDriver` | 60 FPS transforms, opacity, gestures |
| **JS** | Animated without native driver, state-driven | Layout changes, values native driver can't handle |

The goal is to keep animations off the JS thread so scrolling and gestures remain responsive even when JavaScript is busy.

---

## Animated API

The built-in `Animated` API provides `Animated.Value`, timing/spring/decay animations, and composition via `Animated.parallel`, `Animated.sequence`, and `Animated.stagger`.

### Basic Fade-In with Animated API

```typescript
import React, { useEffect, useRef } from 'react';
import { Animated, StyleSheet, Text, View } from 'react-native';

export function FadeInCard({ title }: { title: string }) {
  const opacity = useRef(new Animated.Value(0)).current;
  const translateY = useRef(new Animated.Value(20)).current;

  useEffect(() => {
    Animated.parallel([
      Animated.timing(opacity, {
        toValue: 1,
        duration: 400,
        useNativeDriver: true,
      }),
      Animated.spring(translateY, {
        toValue: 0,
        friction: 8,
        tension: 40,
        useNativeDriver: true,
      }),
    ]).start();
  }, [opacity, translateY]);

  return (
    <Animated.View
      style={[
        styles.card,
        {
          opacity,
          transform: [{ translateY }],
        },
      ]}
    >
      <Text style={styles.title}>{title}</Text>
    </Animated.View>
  );
}

const styles = StyleSheet.create({
  card: {
    padding: 16,
    backgroundColor: '#fff',
    borderRadius: 12,
    shadowColor: '#000',
    shadowOpacity: 0.1,
    shadowRadius: 8,
    elevation: 4,
  },
  title: { fontSize: 18, fontWeight: '600' },
});
```

### Animated.event for Scroll-Driven Animations

```typescript
import React, { useRef } from 'react';
import {
  Animated,
  NativeScrollEvent,
  NativeSyntheticEvent,
  ScrollView,
  StyleSheet,
  View,
} from 'react-native';

const HEADER_MAX = 120;
const HEADER_MIN = 60;
const SCROLL_RANGE = HEADER_MAX - HEADER_MIN;

export function CollapsingHeader() {
  const scrollY = useRef(new Animated.Value(0)).current;

  const headerHeight = scrollY.interpolate({
    inputRange: [0, SCROLL_RANGE],
    outputRange: [HEADER_MAX, HEADER_MIN],
    extrapolate: 'clamp',
  });

  const onScroll = Animated.event<NativeSyntheticEvent<NativeScrollEvent>>(
    [{ nativeEvent: { contentOffset: { y: scrollY } } }],
    { useNativeDriver: false }, // height animation cannot use native driver
  );

  return (
    <View style={styles.container}>
      <Animated.View style={[styles.header, { height: headerHeight }]}>
        <Animated.Text style={styles.headerText}>My App</Animated.Text>
      </Animated.View>
      <ScrollView
        scrollEventThrottle={16}
        onScroll={onScroll}
        contentContainerStyle={{ paddingTop: HEADER_MAX }}
      >
        {Array.from({ length: 30 }).map((_, i) => (
          <View key={i} style={styles.row} />
        ))}
      </ScrollView>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1 },
  header: {
    position: 'absolute',
    top: 0,
    left: 0,
    right: 0,
    backgroundColor: '#2563eb',
    justifyContent: 'center',
    alignItems: 'center',
    zIndex: 10,
  },
  headerText: { color: '#fff', fontSize: 20, fontWeight: 'bold' },
  row: { height: 80, margin: 8, backgroundColor: '#f3f4f6', borderRadius: 8 },
});
```

### Native Driver Limitations

`useNativeDriver: true` only supports:
- `transform` (translate, scale, rotate)
- `opacity`

Layout properties (`width`, `height`, `flex`, `margin`) **must** run on JS thread or use Reanimated/layout animations instead.

---

## Reanimated 3 — Worklets and Shared Values

Reanimated 3 runs animation logic on the **UI thread** via **worklets** — JavaScript functions marked with `'worklet'` that execute outside the React render cycle.

### Core Concepts

| Concept | Description |
|---------|-------------|
| **Shared Value** | Mutable value accessible from JS and UI threads (`useSharedValue`) |
| **Worklet** | Function compiled to run synchronously on UI thread |
| **Animated Style** | `useAnimatedStyle` returns styles updated on UI thread |
| **Reaction** | `useAnimatedReaction` responds to shared value changes |

### Reanimated Fade and Scale Example

```typescript
import React, { useEffect } from 'react';
import { StyleSheet, Text } from 'react-native';
import Animated, {
  Easing,
  useAnimatedStyle,
  useSharedValue,
  withSpring,
  withTiming,
} from 'react-native-reanimated';

interface ReanimatedCardProps {
  visible: boolean;
  label: string;
}

export function ReanimatedCard({ visible, label }: ReanimatedCardProps) {
  const opacity = useSharedValue(0);
  const scale = useSharedValue(0.9);

  useEffect(() => {
    opacity.value = withTiming(visible ? 1 : 0, {
      duration: 300,
      easing: Easing.out(Easing.cubic),
    });
    scale.value = withSpring(visible ? 1 : 0.9, {
      damping: 15,
      stiffness: 150,
    });
  }, [visible, opacity, scale]);

  const animatedStyle = useAnimatedStyle(() => ({
    opacity: opacity.value,
    transform: [{ scale: scale.value }],
  }));

  return (
    <Animated.View style={[styles.card, animatedStyle]}>
      <Text style={styles.label}>{label}</Text>
    </Animated.View>
  );
}

const styles = StyleSheet.create({
  card: {
    padding: 20,
    backgroundColor: '#6366f1',
    borderRadius: 16,
  },
  label: { color: '#fff', fontSize: 16 },
});
```

### Worklet Example — Custom Interpolation on UI Thread

```typescript
import Animated, {
  interpolate,
  useAnimatedScrollHandler,
  useAnimatedStyle,
  useSharedValue,
} from 'react-native-reanimated';
import { StyleSheet } from 'react-native';

export function ParallaxHeader() {
  const scrollY = useSharedValue(0);

  const scrollHandler = useAnimatedScrollHandler({
    onScroll: (event) => {
      'worklet';
      scrollY.value = event.contentOffset.y;
    },
  });

  const headerStyle = useAnimatedStyle(() => {
    'worklet';
    const translateY = interpolate(
      scrollY.value,
      [0, 200],
      [0, -100],
      'clamp',
    );
    const scale = interpolate(scrollY.value, [0, 200], [1, 1.2], 'clamp');

    return {
      transform: [{ translateY }, { scale }],
    };
  });

  return (
    <>
      <Animated.View style={[styles.header, headerStyle]} />
      <Animated.ScrollView onScroll={scrollHandler} scrollEventThrottle={16}>
        {/* content */}
      </Animated.ScrollView>
    </>
  );
}

const styles = StyleSheet.create({
  header: {
    height: 200,
    backgroundColor: '#0ea5e9',
  },
});
```

### Reanimated Layout Animations

```typescript
import Animated, { FadeIn, FadeOut, Layout } from 'react-native-reanimated';
import { FlatList, Pressable, Text } from 'react-native';

interface Item {
  id: string;
  title: string;
}

export function AnimatedList({
  items,
  onRemove,
}: {
  items: Item[];
  onRemove: (id: string) => void;
}) {
  return (
    <FlatList
      data={items}
      keyExtractor={(item) => item.id}
      renderItem={({ item }) => (
        <Animated.View
          entering={FadeIn.duration(300)}
          exiting={FadeOut.duration(200)}
          layout={Layout.springify()}
          style={{ padding: 16, backgroundColor: '#fff', margin: 8, borderRadius: 8 }}
        >
          <Text>{item.title}</Text>
          <Pressable onPress={() => onRemove(item.id)}>
            <Text style={{ color: 'red' }}>Remove</Text>
          </Pressable>
        </Animated.View>
      )}
    />
  );
}
```

---

## LayoutAnimation

`LayoutAnimation` provides automatic transitions when views are added, removed, or updated. It is **iOS-first**; on Android, enable via:

```typescript
import { LayoutAnimation, Platform, UIManager } from 'react-native';

if (Platform.OS === 'android') {
  UIManager.setLayoutAnimationEnabledExperimental?.(true);
}
```

### LayoutAnimation Example

```typescript
import React, { useState } from 'react';
import {
  LayoutAnimation,
  Pressable,
  StyleSheet,
  Text,
  View,
} from 'react-native';

export function ExpandablePanel() {
  const [expanded, setExpanded] = useState(false);

  const toggle = () => {
    LayoutAnimation.configureNext(LayoutAnimation.Presets.easeInEaseOut);
    setExpanded((prev) => !prev);
  };

  return (
    <View style={styles.container}>
      <Pressable onPress={toggle} style={styles.header}>
        <Text style={styles.headerText}>
          {expanded ? 'Collapse' : 'Expand'} Details
        </Text>
      </Pressable>
      {expanded && (
        <View style={styles.body}>
          <Text>
            LayoutAnimation automatically animates layout changes when this
            view is mounted or unmounted.
          </Text>
        </View>
      )}
    </View>
  );
}

const styles = StyleSheet.create({
  container: { margin: 16, borderRadius: 8, overflow: 'hidden' },
  header: { padding: 16, backgroundColor: '#3b82f6' },
  headerText: { color: '#fff', fontWeight: '600' },
  body: { padding: 16, backgroundColor: '#eff6ff' },
});
```

### Custom LayoutAnimation Config

```typescript
LayoutAnimation.configureNext({
  duration: 400,
  create: {
    type: LayoutAnimation.Types.spring,
    property: LayoutAnimation.Properties.opacity,
    springDamping: 0.7,
  },
  update: {
    type: LayoutAnimation.Types.spring,
    springDamping: 0.7,
  },
  delete: {
    type: LayoutAnimation.Types.easeOut,
    property: LayoutAnimation.Properties.opacity,
  },
});
```

**Prefer Reanimated layout animations** for cross-platform consistency and better performance in complex UIs.

---

## Gesture Handler Integration

`react-native-gesture-handler` (RNGH) processes gestures on the UI thread. Combined with Reanimated, it enables fluid swipe, pinch, and pan interactions.

### Setup

Wrap your app root:

```typescript
import { GestureHandlerRootView } from 'react-native-gesture-handler';

export default function App() {
  return (
    <GestureHandlerRootView style={{ flex: 1 }}>
      {/* navigation / screens */}
    </GestureHandlerRootView>
  );
}
```

### Swipeable Card with Gesture Handler + Reanimated

```typescript
import React from 'react';
import { StyleSheet, Text, View } from 'react-native';
import { Gesture, GestureDetector } from 'react-native-gesture-handler';
import Animated, {
  runOnJS,
  useAnimatedStyle,
  useSharedValue,
  withSpring,
} from 'react-native-reanimated';

const SWIPE_THRESHOLD = -120;

interface SwipeableRowProps {
  title: string;
  onDelete: () => void;
}

export function SwipeableRow({ title, onDelete }: SwipeableRowProps) {
  const translateX = useSharedValue(0);

  const pan = Gesture.Pan()
    .activeOffsetX([-10, 10])
    .onUpdate((event) => {
      translateX.value = Math.min(0, event.translationX);
    })
    .onEnd(() => {
      if (translateX.value < SWIPE_THRESHOLD) {
        translateX.value = withSpring(-400);
        runOnJS(onDelete)();
      } else {
        translateX.value = withSpring(0);
      }
    });

  const animatedStyle = useAnimatedStyle(() => ({
    transform: [{ translateX: translateX.value }],
  }));

  return (
    <View style={styles.wrapper}>
      <View style={styles.deleteBackground}>
        <Text style={styles.deleteText}>Delete</Text>
      </View>
      <GestureDetector gesture={pan}>
        <Animated.View style={[styles.row, animatedStyle]}>
          <Text>{title}</Text>
        </Animated.View>
      </GestureDetector>
    </View>
  );
}

const styles = StyleSheet.create({
  wrapper: { marginHorizontal: 16, marginVertical: 4 },
  deleteBackground: {
    ...StyleSheet.absoluteFillObject,
    backgroundColor: '#ef4444',
    justifyContent: 'center',
    alignItems: 'flex-end',
    paddingRight: 20,
    borderRadius: 8,
  },
  deleteText: { color: '#fff', fontWeight: '600' },
  row: {
    padding: 16,
    backgroundColor: '#fff',
    borderRadius: 8,
  },
});
```

### runOnJS vs runOnUI

- **`runOnJS(fn)`** — Call JavaScript functions (state updates, navigation) from UI thread worklets
- **`runOnUI(fn)`** — Execute worklet on UI thread from JS thread

Never call `setState` directly inside a worklet — always wrap with `runOnJS`.

---

## Choosing the Right Animation Approach

| Scenario | Recommended Approach |
|----------|---------------------|
| Simple fade/slide on mount | Animated API + native driver |
| Gesture-driven interactions | Reanimated 3 + Gesture Handler |
| List item enter/exit | Reanimated `entering`/`exiting` |
| Automatic layout on state change | LayoutAnimation (simple) or Reanimated Layout |
| Shared element transitions | `react-native-shared-element` or Reanimated 3 |
| Lottie illustrations | `lottie-react-native` |
| Complex SVG morphing | `react-native-skia` |

---

## Performance Best Practices

```typescript
// 1. Always prefer native driver / UI thread
useNativeDriver: true; // Animated API

// 2. Avoid animating layout properties on JS thread in scroll handlers
// Use transform instead of top/left/width/height

// 3. Cancel animations on unmount
useEffect(() => {
  const animation = Animated.timing(value, { toValue: 1, useNativeDriver: true });
  animation.start();
  return () => animation.stop();
}, []);

// 4. Use Reanimated for scroll-linked animations
// scrollHandler runs on UI thread — no bridge round-trips per frame

// 5. Reduce simultaneous animations on low-end devices
// Profile with Flipper; cap concurrent springs
```

---

## Interview Questions & Answers

### Q1: What is the difference between the Animated API and Reanimated?

**Answer:**

**Animated API** (built-in):
- Runs animations via the native driver when `useNativeDriver: true`
- Limited to transform and opacity on UI thread
- Scroll handlers and layout animations often run on JS thread
- Simpler API, no extra dependency

**Reanimated 3**:
- Executes animation logic as **worklets** on the UI thread
- Shared values update without triggering React re-renders
- Supports gesture-driven animations, layout animations, and complex interpolations at 60+ FPS
- Integrates tightly with Gesture Handler

Choose Animated for simple transitions; choose Reanimated for gesture-heavy UIs, shared element transitions, and any animation that must stay smooth during JS thread congestion.

---

### Q2: What are worklets and shared values in Reanimated 3?

**Answer:**

**Shared values** (`useSharedValue(initial)`) are mutable references accessible from both JS and UI threads. Updating `sharedValue.value` does not cause a React re-render — the UI thread reads the value directly in animated styles.

**Worklets** are functions annotated with `'worklet'` (or automatically workletized by Reanimated Babel plugin) that compile to run synchronously on the UI thread. They enable:
- Scroll handlers without bridge round-trips
- Real-time gesture tracking
- Complex math in `useAnimatedStyle`

Example flow: Pan gesture updates `translateX.value` in a worklet → `useAnimatedStyle` reads it → view moves at 60 FPS without JS involvement.

Use `runOnJS()` inside worklets when you need to trigger React state updates or navigation.

---

### Q3: When would you use LayoutAnimation, and what are its limitations?

**Answer:**

Use **LayoutAnimation** when views are added, removed, or resized and you want automatic smooth transitions without manual animation code. Ideal for:
- Expand/collapse panels
- Simple list insert/delete animations
- Toggle visibility with layout shift

**Limitations:**
- Android requires `UIManager.setLayoutAnimationEnabledExperimental(true)`
- Less predictable than Reanimated for complex layouts
- Runs on native layout system — can conflict with other animations
- No fine-grained control over individual property curves in complex scenarios
- Not ideal for gesture-driven animations

For production apps targeting both platforms with complex UI, prefer **Reanimated layout animations** (`entering`, `exiting`, `layout` props) for consistency and performance.

---

### Q4: How do you integrate react-native-gesture-handler with Reanimated?

**Answer:**

1. Wrap app in `GestureHandlerRootView`
2. Define gestures with `Gesture.Pan()`, `Gesture.Tap()`, etc.
3. Wrap target view in `<GestureDetector gesture={pan}>`
4. Use shared values updated in gesture callbacks (worklets)
5. Apply `useAnimatedStyle` to reflect shared value changes
6. Call `runOnJS(callback)` for side effects like deletion or navigation

RNGH processes touches on the UI thread, avoiding delays when JS is busy. Reanimated reads gesture translation values directly in worklets — no `setState` per frame.

For navigation stacks, use `@react-navigation/native` with gesture-enabled screens (native stack) which builds on RNGH internally.

---

### Q5: Why must useNativeDriver be false for animating height or width?

**Answer:**

The native animation driver communicates animated values to the native layer as transform matrices and opacity. **Layout properties** (width, height, flex, margin, padding) require the native layout engine to recalculate positions of sibling and child views — work that cannot be expressed as a simple GPU transform.

When `useNativeDriver: false`:
- Animation runs on JS thread
- Each frame sends layout updates across the bridge
- Performance degrades, especially during scroll

**Alternatives:**
- Animate `transform: [{ scaleY }]` instead of height (visual similar, GPU-friendly)
- Use Reanimated which can animate layout on UI thread in some cases
- Use Reanimated layout animations or maxHeight tricks for expand/collapse

---

### Q6: How do you implement a scroll-linked parallax header?

**Answer:**

**With Reanimated (recommended):**

```typescript
const scrollY = useSharedValue(0);

const scrollHandler = useAnimatedScrollHandler({
  onScroll: (e) => { scrollY.value = e.contentOffset.y; },
});

const headerStyle = useAnimatedStyle(() => ({
  transform: [
    { translateY: interpolate(scrollY.value, [0, 200], [0, -50]) },
    { scale: interpolate(scrollY.value, [0, 200], [1, 1.15]) },
  ],
}));
```

Attach `scrollHandler` to `Animated.ScrollView`. Header transforms update on UI thread every frame.

**With Animated API:**
Use `Animated.event` to bind scroll position to `Animated.Value`, then `interpolate` for transforms. Use native driver for transform/opacity only; height changes require JS thread.

Key: `scrollEventThrottle={16}` for ~60fps updates.

---

### Q7: What causes animation jank in React Native and how do you fix it?

**Answer:**

**Common causes:**

1. **JS thread blocked** — Heavy renders during animation. Fix: Reanimated worklets, reduce re-renders, defer work with `InteractionManager`.

2. **Bridge overhead** — Per-frame messages for Animated without native driver. Fix: `useNativeDriver: true` or Reanimated.

3. **Layout thrashing** — Animating width/height/margin. Fix: Use transforms instead.

4. **Too many simultaneous animations** — GPU/CPU saturation. Fix: Stagger or simplify.

5. **Large view hierarchies** — Complex trees during transition. Fix: Flatten hierarchy, use `shouldRasterizeIOS` sparingly.

6. **Debug mode overhead** — Always profile in release builds.

**Diagnosis:** Flipper frame monitor, React DevTools Profiler, and testing on low-end Android devices.

---

## Navigation

**Previous:** [Performance](performance.md)

**Next:** [Architecture Patterns](architecture-patterns.md)
