# Core Components in React Native

**Navigation:** [← React Native Basics](react-native-basics.md) | [JavaScript & TypeScript →](javascript-typescript.md)

---

## Table of Contents

- [Overview](#overview)
- [Theory](#theory)
  - [View, Text, Image, and TextInput](#view-text-image-and-textinput)
  - [ScrollView vs FlatList vs SectionList vs FlashList](#scrollview-vs-flatlist-vs-sectionlist-vs-flashlist)
  - [Touchable Components: Pressable, TouchableOpacity, TouchableHighlight](#touchable-components-pressable-touchableopacity-touchablehighlight)
  - [Safe Area Handling](#safe-area-handling)
  - [PixelRatio and Responsive Sizing](#pixelratio-and-responsive-sizing)
  - [Gesture Responder System and react-native-gesture-handler](#gesture-responder-system-and-react-native-gesture-handler)
  - [Image Performance: resizeMode, Caching, and OOM Prevention](#image-performance-resizemode-caching-and-oom-prevention)
  - [ListView (Legacy)](#listview-legacy)
  - [keyExtractor and getItemLayout](#keyextractor-and-getitemlayout)
- [Code Examples](#code-examples)
- [Interview Questions & Answers](#interview-questions--answers)
- [Best Practices Summary](#best-practices-summary)

---

## Overview

React Native ships with a set of **core components** that map to native UI primitives on iOS and Android. Unlike the web, where you have dozens of HTML elements, mobile UIs are built from a small vocabulary: containers (`View`), text (`Text`), images (`Image`), inputs (`TextInput`), scrollable regions, and touch targets.

Think of core components as **LEGO bricks** — each brick has a specific job. You don't use a text brick where a container brick belongs. Mastering when to reach for `ScrollView` versus `FlatList`, or `Pressable` versus legacy touchables, is one of the most common interview topics and directly impacts app performance.

This guide covers the components and patterns you'll encounter in React Native 0.73+ interviews, with TypeScript examples and production-oriented best practices.

---

## Theory

### View, Text, Image, and TextInput

| Component | Native Mapping | Analogy |
|-----------|---------------|---------|
| `View` | `UIView` / `android.view.View` | A `<div>` — layout container, no text rendering |
| `Text` | `UILabel` / `TextView` | A `<span>` or `<p>` — **all text must live inside Text** |
| `Image` | `UIImageView` / `ImageView` | An `<img>` — local assets, remote URIs, or base64 |
| `TextInput` | `UITextField` / `EditText` | An `<input>` — single-line or multiline editable text |

**Key rules interviewers expect:**

1. **Text nesting** — `<Text>` can nest inside `<Text>` for inline styling (bold within a paragraph). Plain strings outside `<Text>` throw a runtime error.
2. **View cannot display text** — Putting `"Hello"` directly inside `<View>` fails; wrap it in `<Text>`.
3. **Image requires explicit dimensions** — Remote images need `width`/`height` or `aspectRatio` unless using `resizeMode` with a bounded container; otherwise layout is undefined.
4. **TextInput is always controlled or uncontrolled** — Like web inputs, you either bind `value` + `onChangeText` (controlled) or let the native side own state (uncontrolled with `defaultValue`).

### ScrollView vs FlatList vs SectionList vs FlashList

Choosing the wrong scroll primitive is the #1 cause of scroll jank and memory crashes in React Native apps.

| Component | Renders | Best For | Memory | Virtualization |
|-----------|---------|----------|--------|----------------|
| **ScrollView** | All children at once | Short, static content (< ~20 items), forms, settings screens | High — mounts everything | No |
| **FlatList** | Only visible items + buffer | Long homogeneous lists (feeds, chat messages) | Low | Yes |
| **SectionList** | Virtualized sections with headers | Grouped data (contacts A–Z, settings categories) | Low | Yes |
| **FlashList** | Optimized recycling (Shopify) | High-performance feeds, e-commerce product grids | Lowest | Yes (aggressive) |

**Analogy:** `ScrollView` is like printing an entire newspaper and laying it on your desk. `FlatList` is like a window that only shows the paragraph you're reading — the rest stays in storage until you scroll to it.

**When to use each:**

- **ScrollView** — Login forms, onboarding carousels with 3–5 slides, detail pages with mixed content blocks.
- **FlatList** — Instagram feed, notification list, search results.
- **SectionList** — iOS-style grouped settings, alphabetized contact list.
- **FlashList** — When FlatList profiling shows blank frames during fast scroll; requires `@shopify/flash-list`.

### Touchable Components: Pressable, TouchableOpacity, TouchableHighlight

React Native provides multiple ways to make elements tappable:

| Component | Status | Behavior |
|-----------|--------|----------|
| **Pressable** | Recommended (RN 0.63+) | Fully customizable press states via render props; supports `android_ripple`, hit slop, long press |
| **TouchableOpacity** | Legacy but widely used | Fades opacity on press; simple API |
| **TouchableHighlight** | Legacy | Darkens/lightens background underlay on press |

**Analogy:** `Pressable` is a smart light switch with configurable dimmer levels. `TouchableOpacity` is a basic on/off switch that always dims the same amount.

Interviewers want you to say: **Use `Pressable` for new code.** It supports accessibility roles, `pressed` state styling, and finer control. Legacy touchables remain in many codebases but are not the recommended path forward.

### Safe Area Handling

Modern phones have notches, dynamic islands, rounded corners, and home indicators. Content drawn under these areas gets clipped or becomes hard to interact with.

**`SafeAreaView`** (from `react-native-safe-area-context`, not the deprecated RN built-in) applies padding equal to system insets on specified edges.

**`useSafeAreaInsets()`** returns `{ top, right, bottom, left }` for manual layout — essential for custom headers, floating action buttons, and bottom sheets where automatic padding would break the design.

**Analogy:** Safe area insets are like the **margin guides** in a print layout — content stays inside the printable zone.

### PixelRatio and Responsive Sizing

React Native uses **density-independent pixels (dp)** — not physical pixels. A `width: 100` looks the same physical size on a 2x and 3x iPhone, but occupies different pixel counts.

**`PixelRatio`** APIs:

- `PixelRatio.get()` — Device pixel ratio (2, 3, etc.)
- `PixelRatio.getFontScale()` — User's accessibility font scaling
- `PixelRatio.roundToNearestPixel(size)` — Avoids blurry borders on fractional dp values
- `PixelRatio.getPixelSizeForLayoutSize(layoutSize)` — Converts dp to physical pixels

**Analogy:** dp is like using **centimeters** instead of counting individual dots on a printer — the measurement stays consistent regardless of print resolution.

For responsive layouts, combine `useWindowDimensions()` with breakpoints rather than hardcoding pixel values.

### Gesture Responder System and react-native-gesture-handler

React Native's built-in **Gesture Responder System** determines which component "owns" a touch event as it moves through the view hierarchy — similar to event bubbling/capture on the web, but with negotiation (`onStartShouldSetResponder`, `onMoveShouldSetResponder`, etc.).

**Limitations of the built-in system:**

- Touch negotiation runs on the **JS thread** — blocked JS means delayed or missed gestures.
- Conflicts between scroll views and nested touchables are common.
- Complex gestures (pinch, simultaneous pan + scroll) are difficult to implement.

**`react-native-gesture-handler` (RNGH)** moves gesture recognition to the **native/UI thread**. It provides `Gesture.Pan()`, `Gesture.Tap()`, native stack navigator swipe-back, and integrates with Reanimated for 60 FPS gesture-driven animations.

**Analogy:** The built-in responder system is a single receptionist routing phone calls through one line. RNGH is a dedicated call center with multiple native agents handling calls in parallel.

### Image Performance: resizeMode, Caching, and OOM Prevention

**`resizeMode`** controls how an image scales within its bounds:

| Mode | Behavior |
|------|----------|
| `cover` | Fill container, crop overflow (default for backgrounds) |
| `contain` | Fit entirely inside container, letterbox if needed |
| `stretch` | Distort to fill — rarely desirable |
| `center` | No scaling, centered |
| `repeat` | Tile (iOS only) |

**Caching:** React Native's default `Image` component has limited caching. Production apps often use `react-native-fast-image` for aggressive disk/memory caching and priority loading.

**OOM crashes in image lists:** Loading full-resolution images into a virtualized list causes **Out Of Memory** crashes on Android especially. Each visible row may decode a 4000×3000 bitmap even if displayed at 80×80 dp.

**Prevention strategies:**

1. Request appropriately sized thumbnails from your CDN (`?w=200`).
2. Set explicit small `width`/`height` on list item images.
3. Use `FlashList` with `estimatedItemSize` for better recycling.
4. Prefer WebP/AVIF over uncompressed PNG for photos.
5. Use a dedicated image library with memory-aware caching.

### ListView (Legacy)

`ListView` was React Native's original list component (pre-FlatList). It is **deprecated and removed** from modern React Native.

**Why never use it:**

- No `PureComponent`-level row optimization by default — developers had to manually implement `rowHasChanged`.
- `cloneWithRows` / `DataSource` API was verbose and error-prone.
- Poor performance compared to FlatList's virtualization.
- No longer maintained or documented in current RN releases.

If you encounter `ListView` in legacy code, migrate to `FlatList` or `FlashList`.

### keyExtractor and getItemLayout

**`keyExtractor`** — Returns a unique string key for each list item. React uses this for reconciliation when items are inserted, deleted, or reordered. Without stable keys, list animations break and rows may show stale data.

```typescript
keyExtractor={(item) => item.id}  // Good — stable server ID
keyExtractor={(_, index) => String(index)}  // Bad — breaks on reorder
```

**`getItemLayout`** — Pre-computes `{ length, offset, index }` for each row when all items have **fixed height**. FlatList skips measuring every row, enabling:

- Instant `scrollToIndex` without layout measurement
- Smoother scroll performance
- Correct scroll position restoration

Only provide `getItemLayout` when item heights are truly fixed and known ahead of time.

---

## Code Examples

### Core Components: Profile Card

```typescript
import React, { useState } from 'react';
import {
  View,
  Text,
  Image,
  TextInput,
  StyleSheet,
  KeyboardAvoidingView,
  Platform,
} from 'react-native';

interface ProfileCardProps {
  avatarUrl: string;
  initialBio?: string;
  onBioChange: (bio: string) => void;
}

export function ProfileCard({ avatarUrl, initialBio = '', onBioChange }: ProfileCardProps) {
  const [bio, setBio] = useState(initialBio);

  const handleChange = (text: string) => {
    setBio(text);
    onBioChange(text);
  };

  return (
    <KeyboardAvoidingView
      behavior={Platform.OS === 'ios' ? 'padding' : undefined}
      style={styles.container}
    >
      <Image
        source={{ uri: avatarUrl }}
        style={styles.avatar}
        resizeMode="cover"
        accessibilityLabel="Profile avatar"
      />

      <View style={styles.info}>
        <Text style={styles.label}>Bio</Text>
        <TextInput
          style={styles.input}
          value={bio}
          onChangeText={handleChange}
          placeholder="Tell us about yourself"
          multiline
          maxLength={160}
          textAlignVertical="top"
          accessibilityLabel="Bio input"
        />
        <Text style={styles.counter}>{bio.length}/160</Text>
      </View>
    </KeyboardAvoidingView>
  );
}

const AVATAR_SIZE = 96;

const styles = StyleSheet.create({
  container: { padding: 16 },
  avatar: {
    width: AVATAR_SIZE,
    height: AVATAR_SIZE,
    borderRadius: AVATAR_SIZE / 2,
    alignSelf: 'center',
    marginBottom: 16,
  },
  info: { gap: 8 },
  label: { fontSize: 14, fontWeight: '600', color: '#374151' },
  input: {
    minHeight: 80,
    borderWidth: 1,
    borderColor: '#D1D5DB',
    borderRadius: 8,
    padding: 12,
    fontSize: 16,
  },
  counter: { fontSize: 12, color: '#9CA3AF', textAlign: 'right' },
});
```

### FlatList with keyExtractor and getItemLayout

```typescript
import React, { useCallback } from 'react';
import {
  FlatList,
  ListRenderItem,
  StyleSheet,
  Text,
  View,
} from 'react-native';

interface Message {
  id: string;
  body: string;
  timestamp: number;
}

const ROW_HEIGHT = 72;

interface MessageListProps {
  messages: Message[];
}

export function MessageList({ messages }: MessageListProps) {
  const renderItem: ListRenderItem<Message> = useCallback(
    ({ item }) => (
      <View style={styles.row}>
        <Text style={styles.body} numberOfLines={2}>
          {item.body}
        </Text>
        <Text style={styles.time}>
          {new Date(item.timestamp).toLocaleTimeString()}
        </Text>
      </View>
    ),
    [],
  );

  const keyExtractor = useCallback((item: Message) => item.id, []);

  const getItemLayout = useCallback(
    (_: ArrayLike<Message> | null | undefined, index: number) => ({
      length: ROW_HEIGHT,
      offset: ROW_HEIGHT * index,
      index,
    }),
    [],
  );

  return (
    <FlatList
      data={messages}
      renderItem={renderItem}
      keyExtractor={keyExtractor}
      getItemLayout={getItemLayout}
      initialNumToRender={15}
      maxToRenderPerBatch={10}
      windowSize={5}
      removeClippedSubviews
    />
  );
}

const styles = StyleSheet.create({
  row: {
    height: ROW_HEIGHT,
    paddingHorizontal: 16,
    justifyContent: 'center',
    borderBottomWidth: StyleSheet.hairlineWidth,
    borderBottomColor: '#E5E7EB',
  },
  body: { fontSize: 16, color: '#111827' },
  time: { fontSize: 12, color: '#6B7280', marginTop: 4 },
});
```

### Pressable with Custom Press States

```typescript
import React from 'react';
import { Pressable, StyleSheet, Text, ViewStyle } from 'react-native';

interface ActionButtonProps {
  label: string;
  onPress: () => void;
  variant?: 'primary' | 'ghost';
  disabled?: boolean;
}

export function ActionButton({
  label,
  onPress,
  variant = 'primary',
  disabled = false,
}: ActionButtonProps) {
  return (
    <Pressable
      onPress={onPress}
      disabled={disabled}
      accessibilityRole="button"
      accessibilityState={{ disabled }}
      android_ripple={{ color: 'rgba(255,255,255,0.2)' }}
      style={({ pressed }) => [
        styles.base,
        variant === 'primary' ? styles.primary : styles.ghost,
        pressed && styles.pressed,
        disabled && styles.disabled,
      ]}
    >
      <Text
        style={[
          styles.label,
          variant === 'ghost' && styles.ghostLabel,
        ]}
      >
        {label}
      </Text>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  base: {
    paddingVertical: 14,
    paddingHorizontal: 24,
    borderRadius: 10,
    alignItems: 'center',
  },
  primary: { backgroundColor: '#2563EB' },
  ghost: { backgroundColor: 'transparent', borderWidth: 1, borderColor: '#2563EB' },
  pressed: { opacity: 0.85, transform: [{ scale: 0.98 }] },
  disabled: { opacity: 0.5 },
  label: { fontSize: 16, fontWeight: '600', color: '#FFFFFF' },
  ghostLabel: { color: '#2563EB' },
});
```

### Safe Area with useSafeAreaInsets

```typescript
import React from 'react';
import { View, Text, StyleSheet, StatusBar } from 'react-native';
import { useSafeAreaInsets } from 'react-native-safe-area-context';

export function CustomHeader({ title }: { title: string }) {
  const insets = useSafeAreaInsets();
  const HEADER_HEIGHT = 56;

  return (
    <View
      style={[
        styles.header,
        {
          paddingTop: insets.top,
          height: HEADER_HEIGHT + insets.top,
        },
      ]}
    >
      <StatusBar barStyle="dark-content" />
      <Text style={styles.title}>{title}</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  header: {
    backgroundColor: '#FFFFFF',
    justifyContent: 'center',
    alignItems: 'center',
    borderBottomWidth: StyleSheet.hairlineWidth,
    borderBottomColor: '#E5E7EB',
  },
  title: { fontSize: 18, fontWeight: '700', color: '#111827' },
});
```

### PixelRatio-Aware Border and Font Sizing

```typescript
import React from 'react';
import { PixelRatio, StyleSheet, Text, useWindowDimensions, View } from 'react-native';

const BASE_WIDTH = 375; // iPhone design reference

export function ResponsiveCard({ title, subtitle }: { title: string; subtitle: string }) {
  const { width } = useWindowDimensions();
  const scale = width / BASE_WIDTH;

  const normalize = (size: number) =>
    PixelRatio.roundToNearestPixel(size * Math.min(scale, 1.2));

  return (
    <View style={[styles.card, { padding: normalize(16) }]}>
      <Text style={[styles.title, { fontSize: normalize(18) }]}>{title}</Text>
      <Text style={[styles.subtitle, { fontSize: normalize(14) }]}>{subtitle}</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    backgroundColor: '#F9FAFB',
    borderRadius: 12,
    borderWidth: PixelRatio.roundToNearestPixel(1) / PixelRatio.get(),
    borderColor: '#E5E7EB',
  },
  title: { fontWeight: '700', color: '#111827' },
  subtitle: { color: '#6B7280', marginTop: 4 },
});
```

### SectionList with Grouped Data

```typescript
import React, { useCallback } from 'react';
import { SectionList, SectionListRenderItem, StyleSheet, Text, View } from 'react-native';

interface Contact {
  id: string;
  name: string;
}

interface ContactSection {
  title: string;
  data: Contact[];
}

interface GroupedContactsProps {
  sections: ContactSection[];
}

export function GroupedContacts({ sections }: GroupedContactsProps) {
  const renderItem: SectionListRenderItem<Contact> = useCallback(
    ({ item }) => (
      <View style={styles.row}>
        <Text style={styles.name}>{item.name}</Text>
      </View>
    ),
    [],
  );

  const renderSectionHeader = useCallback(
    ({ section }: { section: ContactSection }) => (
      <View style={styles.sectionHeader}>
        <Text style={styles.sectionTitle}>{section.title}</Text>
      </View>
    ),
    [],
  );

  return (
    <SectionList
      sections={sections}
      renderItem={renderItem}
      renderSectionHeader={renderSectionHeader}
      keyExtractor={(item) => item.id}
      stickySectionHeadersEnabled
    />
  );
}

const styles = StyleSheet.create({
  sectionHeader: {
    backgroundColor: '#F3F4F6',
    paddingHorizontal: 16,
    paddingVertical: 8,
  },
  sectionTitle: { fontSize: 14, fontWeight: '700', color: '#6B7280' },
  row: {
    paddingHorizontal: 16,
    paddingVertical: 14,
    backgroundColor: '#FFFFFF',
    borderBottomWidth: StyleSheet.hairlineWidth,
    borderBottomColor: '#E5E7EB',
  },
  name: { fontSize: 16, color: '#111827' },
});
```

### FlashList for High-Performance Feeds

```typescript
import React, { useCallback } from 'react';
import { Image, StyleSheet, Text, View } from 'react-native';
import { FlashList, ListRenderItem } from '@shopify/flash-list';

interface FeedItem {
  id: string;
  thumbnailUrl: string;
  title: string;
}

const THUMB_SIZE = 80;

export function ProductFeed({ items }: { items: FeedItem[] }) {
  const renderItem: ListRenderItem<FeedItem> = useCallback(
    ({ item }) => (
      <View style={styles.row}>
        <Image
          source={{ uri: `${item.thumbnailUrl}?w=${THUMB_SIZE * 2}` }}
          style={styles.thumb}
          resizeMode="cover"
        />
        <Text style={styles.title} numberOfLines={2}>
          {item.title}
        </Text>
      </View>
    ),
    [],
  );

  return (
    <FlashList
      data={items}
      renderItem={renderItem}
      keyExtractor={(item) => item.id}
      estimatedItemSize={THUMB_SIZE + 24}
    />
  );
}

const styles = StyleSheet.create({
  row: {
    flexDirection: 'row',
    alignItems: 'center',
    padding: 12,
    gap: 12,
  },
  thumb: {
    width: THUMB_SIZE,
    height: THUMB_SIZE,
    borderRadius: 8,
    backgroundColor: '#E5E7EB',
  },
  title: { flex: 1, fontSize: 16, color: '#111827' },
});
```

---

## Interview Questions & Answers

### Q1: Explain the core React Native components — View, Text, Image, and TextInput. What are their roles and common pitfalls?

**Answer:**

These four components form the foundation of every React Native UI:

**View** — A non-scrollable layout container. It supports Flexbox, touch handling (when wrapped in Pressable), transforms, and accessibility. It does **not** render text. Common pitfall: using `<View>` expecting it to behave like a web `<div>` with text content — all strings must be wrapped in `<Text>`.

**Text** — The only component that renders text. Supports nesting for mixed styles (e.g., bold link inside a paragraph). Inherits typographic styles from parent `<Text>` nodes. Common pitfall: forgetting `numberOfLines` + width constraint for truncation — text won't ellipsize without bounded width.

**Image** — Displays local assets (`require('./logo.png')`), remote URIs, or base64 data. Requires explicit dimensions or a bounded parent for remote images. Supports `resizeMode`, `onLoad`, `onError`, and accessibility labels. Common pitfall: loading full-resolution images without size constraints — causes layout shift and memory issues.

**TextInput** — Single-line or multiline editable field. Key props: `value`/`onChangeText` (controlled), `defaultValue` (uncontrolled), `keyboardType`, `secureTextEntry`, `autoCapitalize`, `returnKeyType`. Common pitfall: not handling keyboard overlap — pair with `KeyboardAvoidingView` or `react-native-keyboard-controller`.

Interview tip: Mention that React Native deliberately limits the component set to ensure consistent cross-platform behavior and a thin bridge to native primitives.

---

### Q2: Compare ScrollView, FlatList, SectionList, and FlashList. When would you use each?

**Answer:**

| Component | Virtualization | Use When |
|-----------|---------------|----------|
| ScrollView | No — renders all children | Content is small and static: forms, settings, onboarding (< ~20 items) |
| FlatList | Yes — windowed rendering | Long homogeneous lists: feeds, chats, search results |
| SectionList | Yes — with section headers | Grouped data: contacts A–Z, categorized settings |
| FlashList | Yes — aggressive recycling | Performance-critical lists where FlatList shows blank frames |

**ScrollView pitfalls:**
- Nesting ScrollViews (vertical inside vertical) causes gesture conflicts.
- Putting hundreds of items inside ScrollView mounts all native views — memory and startup cost explode.

**FlatList optimization props interviewers expect:**
- `keyExtractor` — stable unique keys
- `getItemLayout` — fixed-height rows only
- `initialNumToRender`, `maxToRenderPerBatch`, `windowSize` — tune render window
- `removeClippedSubviews` — Android optimization for off-screen views
- `React.memo` on row components

**FlashList extras:**
- Requires `estimatedItemSize` — helps layout engine pre-allocate
- Drop-in replacement for FlatList in most cases
- Significantly better recycling on Android

**Rule of thumb:** If the data comes from an API and could grow unbounded, never use ScrollView. If FlatList profiling shows jank during fast flings, try FlashList.

---

### Q3: What is the difference between Pressable, TouchableOpacity, and TouchableHighlight? Which should you use?

**Answer:**

**Pressable (recommended):**
- Introduced in RN 0.63 as the modern touchable primitive
- Render prop / function style: `style={({ pressed }) => [...]}`
- Supports `android_ripple`, `hitSlop`, `pressRetentionOffset`, `delayLongPress`
- Full accessibility: `accessibilityRole="button"`, `accessibilityState`
- Can detect hover (web) and focus states

**TouchableOpacity:**
- Legacy wrapper that reduces opacity on press (default 0.2)
- Simple API: `onPress`, `activeOpacity`
- Still common in existing codebases
- Less flexible — opacity feedback only

**TouchableHighlight:**
- Legacy wrapper that shows a colored underlay on press
- `underlayColor` prop controls highlight color
- Used in iOS-style list rows historically

**When to use Pressable:** Always for new code. It replaces all three legacy touchables with a unified, extensible API.

**Migration example:**

```typescript
// Legacy
<TouchableOpacity activeOpacity={0.7} onPress={handlePress}>
  <Text>Submit</Text>
</TouchableOpacity>

// Modern
<Pressable
  onPress={handlePress}
  style={({ pressed }) => [styles.button, pressed && { opacity: 0.7 }]}
>
  <Text>Submit</Text>
</Pressable>
```

Interview follow-up: For complex gestures (swipe-to-delete, drag-to-reorder), touchables alone are insufficient — use `react-native-gesture-handler`.

---

### Q4: How do SafeAreaView and useSafeAreaInsets work? When do you choose one over the other?

**Answer:**

Both come from **`react-native-safe-area-context`** (not the deprecated built-in `SafeAreaView` from `react-native`).

**Setup requirement:** Wrap your app root in `SafeAreaProvider`.

**SafeAreaView:**
- A `View` that automatically applies padding for system insets
- `edges` prop controls which sides get padding: `['top', 'bottom']`
- Best for full-screen layouts where every edge should respect safe area
- Simple — no manual math

**useSafeAreaInsets():**
- Returns `{ top, right, bottom, left }` in dp
- Best for custom layouts: floating headers, bottom sheets, tab bars with custom height, elements that intentionally extend edge-to-edge (background) while content respects insets

**When to choose:**

| Scenario | Choice |
|----------|--------|
| Standard screen with content inset on all sides | `SafeAreaView` |
| Custom header with background extending under status bar | `useSafeAreaInsets` — background full-bleed, content padded by `insets.top` |
| Bottom tab bar with custom height | `useSafeAreaInsets` — add `insets.bottom` to tab bar padding |
| Modal with only bottom home indicator concern | `SafeAreaView edges={['bottom']}` |

**Common mistake:** Double-padding — applying `SafeAreaView` inside a React Navigation screen that already handles header insets. Result: excessive top spacing.

**Analogy:** `SafeAreaView` is auto-margin on a document. `useSafeAreaInsets` is reading the ruler yourself to place elements precisely.

---

### Q5: How does PixelRatio work, and how do you build responsive layouts in React Native?

**Answer:**

React Native layout uses **density-independent pixels (dp)**. On a 3x iPhone, `width: 100` dp renders as 300 physical pixels but appears the same size as 100 dp on a 2x device.

**Key PixelRatio APIs:**

```typescript
PixelRatio.get()                          // e.g., 2 or 3
PixelRatio.getFontScale()                 // accessibility scaling
PixelRatio.roundToNearestPixel(10.7)      // 11 — avoids blurry 1px borders
PixelRatio.getPixelSizeForLayoutSize(100) // dp → physical px
```

**Responsive strategies (best to acceptable):**

1. **Flexbox-first** — Prefer `flex: 1`, percentages, and `gap` over fixed pixel widths. Layout adapts naturally.

2. **`useWindowDimensions()`** — Reactive hook that updates on rotation, foldables, iPad split view. Use with breakpoint logic:

```typescript
const { width } = useWindowDimensions();
const isTablet = width >= 768;
```

3. **Scale functions** — Normalize design values against a reference width (375 for iPhone):

```typescript
const scale = (size: number) => (width / 375) * size;
```

4. **PixelRatio for hairline borders:**

```typescript
borderWidth: 1 / PixelRatio.get(), // true 1-physical-pixel line
```

**What NOT to do:**
- Hardcode iPhone status bar height (varies by device)
- Use `Dimensions.get('window')` in render without listener — stale on rotation
- Scale fonts without respecting `PixelRatio.getFontScale()` — breaks accessibility

Interview tip: Mention that React Native has no CSS media queries — responsiveness is achieved through Flexbox, dimension hooks, and optional libraries like `react-native-responsive-screen`.

---

### Q6: Explain the Gesture Responder System and its relationship to react-native-gesture-handler.

**Answer:**

**Gesture Responder System (built-in):**

React Native's touch system uses a negotiation protocol to determine which view handles a touch:

1. Touch starts at the deepest view (deepest-first capture)
2. Views declare interest via `onStartShouldSetResponder` / `onMoveShouldSetResponder`
3. One view becomes the "responder" and receives `onResponderMove`, `onResponderRelease`
4. Parent views can steal the responder via `onResponderTerminationRequest`

**Analogy:** Like a group of people passing a talking stick — only one person holds it at a time, and others can request to take it.

**Problems:**
- Negotiation runs on the **JS thread** — if JS is busy (heavy render, sync storage), touches feel laggy
- ScrollView + Touchable nesting causes "scroll vs tap" conflicts
- Multi-touch gestures (pinch, rotation) are not supported

**react-native-gesture-handler (RNGH):**

- Recognizes gestures on the **native/UI thread**
- Provides composable gesture objects: `Gesture.Pan()`, `Gesture.Tap()`, `Gesture.Pinch()`
- Supports simultaneous and exclusive gesture relationships
- Powers React Navigation's native stack swipe-back
- Integrates with Reanimated for UI-thread-driven animations

**Setup:**

```typescript
import { GestureHandlerRootView } from 'react-native-gesture-handler';

export default function App() {
  return (
    <GestureHandlerRootView style={{ flex: 1 }}>
      {/* app content */}
    </GestureHandlerRootView>
  );
}
```

**Interview answer structure:** Built-in system for simple taps; RNGH for anything involving scroll conflicts, complex gestures, or performance-critical interactions. Always wrap the app root in `GestureHandlerRootView` when using RNGH.

---

### Q7: How do you handle images in React Native — resizeMode, caching, and preventing OOM crashes in lists?

**Answer:**

**resizeMode** determines scaling behavior within the image's layout bounds:

- **`cover`** — Fill the box, crop excess (profile avatars, card backgrounds)
- **`contain`** — Fit entirely, may letterbox (logos, product images with varying aspect ratios)
- **`stretch`** — Distort to fill — almost never correct
- **`center`** — No scaling, center the image
- **`repeat`** — Tile pattern (iOS only)

**Caching:**

The built-in `Image` component has basic memory caching but no disk cache and limited control. Production apps commonly use:

- **`react-native-fast-image`** — Priority loading, disk cache, preload API
- **CDN query params** — Request appropriately sized images (`?w=200&h=200&fit=crop`)
- **Expo Image** — Built-in caching, blurhash placeholders, transitions

**OOM crash prevention in lists:**

Out Of Memory crashes happen when each list row decodes a full-resolution bitmap into memory, even if displayed at 80×80 dp.

**Prevention checklist:**

1. **Request thumbnail-sized URLs** from your CDN — never load 4K images into list rows
2. **Set explicit `width` and `height`** on every list image
3. **Use virtualized lists** (FlatList/FlashList) — never map images inside ScrollView
4. **Limit concurrent decodes** — libraries like FastImage support priority queues
5. **Prefer WebP** over PNG for photographic content (smaller decode size)
6. **Use `recyclingKey`** (FlashList) or stable keys so native views reuse properly
7. **Profile on low-end Android** — OOM appears on 2–3 GB RAM devices first

```typescript
// Bad — full resolution in a list
<Image source={{ uri: item.fullSizeUrl }} style={{ width: 80, height: 80 }} />

// Good — CDN thumbnail, explicit size
<Image
  source={{ uri: `${item.url}?w=160&h=160&fit=cover` }}
  style={{ width: 80, height: 80 }}
  resizeMode="cover"
/>
```

---

### Q8: Why should you never use ListView? What replaced it and why is the replacement better?

**Answer:**

`ListView` was React Native's original list component, deprecated since ~2017 and **removed from modern React Native**.

**Why ListView was problematic:**

1. **DataSource API** — Required `new ListView.DataSource({ rowHasChanged })` and `cloneWithRows()` — verbose, easy to mutate incorrectly
2. **No built-in row memoization** — Developers had to manually optimize `renderRow` with `PureComponent`
3. **Poor virtualization** — Less efficient than FlatList's windowing algorithm
4. **No section support** — Required hacks for grouped lists
5. **Unmaintained** — No bug fixes, no new architecture support

**FlatList replaced it with:**

- Simple `data` array + `renderItem` prop
- Built-in `keyExtractor`, `ItemSeparatorComponent`, `ListHeaderComponent`
- `getItemLayout` for fixed-height optimization
- `onEndReached` for infinite scroll pagination
- Works with React Native's new architecture (Fabric)

**FlashList** is the next evolution for performance-critical lists.

**Migration pattern:**

```typescript
// ListView (never use)
<ListView
  dataSource={dataSource}
  renderRow={(row) => <Row item={row} />}
/>

// FlatList (modern)
<FlatList
  data={items}
  renderItem={({ item }) => <Row item={item} />}
  keyExtractor={(item) => item.id}
/>
```

Interview tip: If a candidate mentions ListView positively, it's a red flag for outdated RN knowledge. Acknowledge it only in the context of maintaining legacy codebases.

---

### Q9: What are keyExtractor and getItemLayout? Why do they matter for list performance?

**Answer:**

**keyExtractor:**

```typescript
keyExtractor={(item: Item) => item.id}
```

Returns a **unique, stable string** for each row. React uses keys to:

- Correctly reconcile rows when data is inserted, deleted, or reordered
- Preserve component state in the correct row
- Enable layout animations (`LayoutAnimation`, Reanimated layout)

**Bad keys:**

```typescript
keyExtractor={(_, index) => String(index)}  // Breaks on insert/delete/reorder
keyExtractor={(item) => item.name}           // Breaks if names duplicate
```

**Good keys:** Server-generated IDs (`uuid`, `id`), or composite keys when IDs aren't available.

**getItemLayout:**

```typescript
getItemLayout={(_, index) => ({
  length: ITEM_HEIGHT,
  offset: ITEM_HEIGHT * index,
  index,
})}
```

Tells FlatList the exact size and position of every row **without measuring**. Benefits:

- **Instant `scrollToIndex`** — no async layout measurement
- **Faster initial scroll** — no layout thrashing
- **Accurate scroll position indicators** — important for scroll bars and "scroll to top" FAB

**Critical constraint:** Only use when **every row has identical, fixed height**. Dynamic-height rows (multiline text, variable images) will scroll incorrectly with wrong offsets.

**When items have variable height:** Omit `getItemLayout` and let FlatList measure. Consider FlashList with accurate `estimatedItemSize` instead.

**Performance combo for production lists:**

```typescript
<FlatList
  data={items}
  renderItem={renderItem}           // wrapped in React.memo
  keyExtractor={(item) => item.id}
  getItemLayout={getItemLayout}     // only if fixed height
  initialNumToRender={10}
  maxToRenderPerBatch={5}
  windowSize={5}
  removeClippedSubviews={Platform.OS === 'android'}
/>
```

---

### Q10: How would you architect a performant image feed using core components? Walk through your component choices.

**Answer:**

This is a synthesis question testing multiple core component concepts. A strong answer:

**Architecture:**

1. **`FlashList`** (not ScrollView, not FlatList if perf-critical) for the feed container
2. **`Pressable`** row wrapper for tap feedback and accessibility
3. **`Image`** with CDN thumbnail URLs and explicit dimensions
4. **`Text`** with `numberOfLines` for truncated titles
5. **`useSafeAreaInsets`** for bottom padding above home indicator
6. **`keyExtractor`** with stable post IDs
7. **`estimatedItemSize`** matching approximate row height

**Example structure:**

```typescript
function FeedScreen() {
  const insets = useSafeAreaInsets();

  return (
    <FlashList
      data={posts}
      renderItem={({ item }) => <FeedRow post={item} />}
      keyExtractor={(item) => item.id}
      estimatedItemSize={320}
      contentContainerStyle={{ paddingBottom: insets.bottom }}
      onEndReached={loadMore}
      onEndReachedThreshold={0.5}
    />
  );
}

const FeedRow = React.memo(function FeedRow({ post }: { post: Post }) {
  return (
    <Pressable
      onPress={() => navigate('Post', { id: post.id })}
      style={({ pressed }) => [styles.row, pressed && { opacity: 0.95 }]}
    >
      <Image
        source={{ uri: `${post.imageUrl}?w=800&fit=cover` }}
        style={styles.image}
        resizeMode="cover"
      />
      <Text style={styles.title} numberOfLines={2}>{post.title}</Text>
    </Pressable>
  );
});
```

**Performance decisions to mention:**

- Row component wrapped in `React.memo` with stable props
- Images loaded at display-appropriate resolution, not full size
- `onEndReached` for pagination instead of loading all posts upfront
- `removeClippedSubviews` on Android
- Avoid `ScrollView` + `.map()` — the most common feed anti-pattern
- Consider `react-native-fast-image` or Expo Image for caching layer
- Profile with Flipper and test fast-scroll on low-end Android

**Gesture note:** If rows support swipe actions, add RNGH `Gesture.Pan()` rather than fighting the ScrollView responder system.

---

## Best Practices Summary

| Practice | Reason |
|----------|--------|
| Wrap all text in `<Text>` | RN throws runtime errors otherwise |
| Use `FlatList`/`FlashList` for unbounded data | ScrollView mounts all items — memory and jank |
| Prefer `Pressable` over legacy touchables | Modern API with accessibility and ripple support |
| Use `react-native-safe-area-context` | Built-in SafeAreaView is deprecated and incomplete |
| Set explicit image dimensions in lists | Prevents layout shift and OOM from unbounded decode |
| Request CDN thumbnail sizes | Full-resolution images in lists crash low-memory devices |
| Provide stable `keyExtractor` IDs | Correct reconciliation on data mutations |
| Use `getItemLayout` only for fixed-height rows | Wrong offsets cause scroll jumps with dynamic heights |
| Wrap app in `GestureHandlerRootView` | Required for RNGH and native stack gestures |
| Use `PixelRatio.roundToNearestPixel` for borders | Avoids blurry hairline borders on fractional dp |
| Never use `ListView` | Deprecated, unmaintained, inferior to FlatList |
| Memoize list row components with `React.memo` | Prevents unnecessary re-renders during scroll |

---

**Navigation:** [← React Native Basics](react-native-basics.md) | [JavaScript & TypeScript →](javascript-typescript.md)
