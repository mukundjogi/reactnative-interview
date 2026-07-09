# Navigation

**Navigation:** [← Forms & Validation](forms-and-validation.md) | [Networking →](networking.md)

---

## Table of Contents

- [Overview](#overview)
- [Theory](#theory)
  - [React Navigation Architecture](#react-navigation-architecture)
  - [Navigator Types](#navigator-types)
  - [Screen Params and Options](#screen-params-and-options)
  - [Deep Linking](#deep-linking)
  - [Navigation Guards](#navigation-guards)
  - [Typed Navigation](#typed-navigation)
- [Code Examples](#code-examples)
- [Interview Questions & Answers](#interview-questions--answers)
- [Best Practices Summary](#best-practices-summary)

---

## Overview

**React Navigation** is the de facto standard navigation library for React Native. Version 6+ introduced a simplified API, improved TypeScript support, and better integration with the native stack. Understanding navigators, param passing, deep linking, auth guards, and type-safe navigation is critical for mid-to-senior React Native interviews.

This guide covers React Navigation v6+ patterns with production-ready TypeScript examples.

---

## Theory

### React Navigation Architecture

React Navigation is **JavaScript-based** — it does not use native navigation controllers directly (unlike React Native Navigation by Wix). It renders screens as React components and manages a navigation state tree.

Core packages:

| Package | Purpose |
|---------|---------|
| `@react-navigation/native` | Core APIs, theming, linking |
| `@react-navigation/native-stack` | Native stack (iOS UINavigationController, Android Fragment) |
| `@react-navigation/bottom-tabs` | Tab bar navigation |
| `@react-navigation/drawer` | Side drawer navigation |
| `@react-navigation/material-top-tabs` | Swipeable top tabs |

Required peer dependency: `react-native-screens` (native screen optimization) and `react-native-safe-area-context`.

### Navigator Types

**Stack Navigator** — Push/pop screens with transitions. Used for hierarchical flows (list → detail → edit).

**Tab Navigator** — Switch between top-level sections without history. Bottom tabs are the most common mobile pattern.

**Drawer Navigator** — Slide-out menu, common for apps with many sections or settings.

Navigators can be nested: Root Stack → Auth/Main → Tab Navigator → Stack per tab.

### Screen Params and Options

Screens receive route params via `route.params`. Options (header title, gestures, animations) are configured statically or dynamically via `navigation.setOptions()`.

In v6, `navigation.navigate('Screen', { id: 1 })` pushes if not in stack, or navigates to existing instance by default. Use `push` to always add a new instance.

### Deep Linking

Deep linking maps URLs to screens via a **linking config**. React Navigation handles:

- **Universal links** (iOS) / **App links** (Android)
- Custom URL schemes (`myapp://product/123`)
- Web URLs for Expo/web builds

The `linking` prop on `NavigationContainer` defines path-to-screen mappings.

### Navigation Guards

React Navigation has no built-in route guards. Auth flows are implemented by:

1. **Conditional rendering** — Show Auth stack vs Main stack based on auth state.
2. **`navigation.reset()`** — Clear history on login/logout.
3. **Screen-level checks** — Redirect in `useEffect` if unauthorized.
4. **Middleware pattern** — Wrap `navigate` calls with permission checks.

### Typed Navigation

React Navigation v6 supports full TypeScript typing via param list types:

```typescript
type RootStackParamList = {
  Home: undefined;
  Profile: { userId: string };
};
```

Use `NativeStackScreenProps`, `CompositeScreenProps`, and module augmentation for nested navigators.

---

## Code Examples

### Root Navigator with Auth Guard

```typescript
import React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import { useAuth } from '../hooks/useAuth';
import { LoginScreen } from '../screens/LoginScreen';
import { HomeScreen } from '../screens/HomeScreen';
import { ProfileScreen } from '../screens/ProfileScreen';
import { SettingsScreen } from '../screens/SettingsScreen';

export type AuthStackParamList = {
  Login: undefined;
  Register: undefined;
};

export type MainTabParamList = {
  Home: undefined;
  Profile: { userId?: string };
  Settings: undefined;
};

export type RootStackParamList = {
  Auth: undefined;
  Main: undefined;
};

const RootStack = createNativeStackNavigator<RootStackParamList>();
const AuthStack = createNativeStackNavigator<AuthStackParamList>();
const MainTab = createBottomTabNavigator<MainTabParamList>();

function AuthNavigator(): React.JSX.Element {
  return (
    <AuthStack.Navigator screenOptions={{ headerShown: false }}>
      <AuthStack.Screen name="Login" component={LoginScreen} />
    </AuthStack.Navigator>
  );
}

function MainNavigator(): React.JSX.Element {
  return (
    <MainTab.Navigator>
      <MainTab.Screen name="Home" component={HomeScreen} />
      <MainTab.Screen name="Profile" component={ProfileScreen} />
      <MainTab.Screen name="Settings" component={SettingsScreen} />
    </MainTab.Navigator>
  );
}

export function RootNavigator(): React.JSX.Element {
  const { isAuthenticated } = useAuth();

  return (
    <NavigationContainer>
      <RootStack.Navigator screenOptions={{ headerShown: false }}>
        {isAuthenticated ? (
          <RootStack.Screen name="Main" component={MainNavigator} />
        ) : (
          <RootStack.Screen name="Auth" component={AuthNavigator} />
        )}
      </RootStack.Navigator>
    </NavigationContainer>
  );
}
```

### Passing and Reading Params

```typescript
import React from 'react';
import { View, Text, Button } from 'react-native';
import { NativeStackScreenProps } from '@react-navigation/native-stack';

type ProductStackParamList = {
  ProductList: undefined;
  ProductDetail: { productId: string; title: string };
};

type Props = NativeStackScreenProps<ProductStackParamList, 'ProductDetail'>;

export function ProductDetailScreen({ route, navigation }: Props): React.JSX.Element {
  const { productId, title } = route.params;

  React.useLayoutEffect(() => {
    navigation.setOptions({ title });
  }, [navigation, title]);

  return (
    <View>
      <Text>Product ID: {productId}</Text>
      <Button
        title="View Related"
        onPress={() =>
          navigation.push('ProductDetail', {
            productId: 'related-1',
            title: 'Related Product',
          })
        }
      />
    </View>
  );
}
```

### Deep Linking Configuration

```typescript
import { LinkingOptions } from '@react-navigation/native';
import { RootStackParamList } from './RootNavigator';

export const linking: LinkingOptions<RootStackParamList> = {
  prefixes: ['myapp://', 'https://myapp.com'],
  config: {
    screens: {
      Main: {
        screens: {
          Home: 'home',
          Profile: 'user/:userId',
          Settings: 'settings',
        },
      },
      Auth: {
        screens: {
          Login: 'login',
        },
      },
    },
  },
};

// Usage
<NavigationContainer linking={linking}>
  <RootNavigator />
</NavigationContainer>
```

### Typed Navigation Hooks

```typescript
import { useNavigation, useRoute, RouteProp } from '@react-navigation/native';
import { NativeStackNavigationProp } from '@react-navigation/native-stack';

type MainTabParamList = {
  Home: undefined;
  Profile: { userId: string };
};

type ProfileRouteProp = RouteProp<MainTabParamList, 'Profile'>;
type ProfileNavigationProp = NativeStackNavigationProp<MainTabParamList, 'Profile'>;

export function useProfileScreen() {
  const route = useRoute<ProfileRouteProp>();
  const navigation = useNavigation<ProfileNavigationProp>();

  return {
    userId: route.params.userId,
    goHome: () => navigation.navigate('Home'),
  };
}
```

### Drawer Navigator with Custom Content

```typescript
import React from 'react';
import { View, Text, Pressable, StyleSheet } from 'react-native';
import {
  createDrawerNavigator,
  DrawerContentScrollView,
  DrawerItemList,
  DrawerContentComponentProps,
} from '@react-navigation/drawer';

const Drawer = createDrawerNavigator();

function CustomDrawerContent(props: DrawerContentComponentProps): React.JSX.Element {
  return (
    <DrawerContentScrollView {...props}>
      <View style={styles.drawerHeader}>
        <Text style={styles.drawerTitle}>My App</Text>
      </View>
      <DrawerItemList {...props} />
      <Pressable style={styles.logoutButton} onPress={() => {/* logout */}}>
        <Text style={styles.logoutText}>Log Out</Text>
      </Pressable>
    </DrawerContentScrollView>
  );
}

export function DrawerNavigator(): React.JSX.Element {
  return (
    <Drawer.Navigator drawerContent={(props) => <CustomDrawerContent {...props} />}>
      <Drawer.Screen name="Dashboard" component={HomeScreen} />
      <Drawer.Screen name="Analytics" component={AnalyticsScreen} />
    </Drawer.Navigator>
  );
}

const styles = StyleSheet.create({
  drawerHeader: { padding: 20, borderBottomWidth: 1, borderBottomColor: '#E5E7EB' },
  drawerTitle: { fontSize: 20, fontWeight: '700' },
  logoutButton: { padding: 20, marginTop: 'auto' },
  logoutText: { color: '#EF4444', fontWeight: '600' },
});
```

---

## Interview Questions & Answers

### Q1: What are the main navigator types in React Navigation, and when do you use each?

**Answer:**

| Navigator | Use Case | Key Behavior |
|-----------|----------|--------------|
| **Native Stack** | Hierarchical flows (list → detail) | Push/pop with native transitions |
| **Bottom Tabs** | Top-level app sections | No back stack between tabs |
| **Drawer** | Many sections, settings-heavy apps | Slide-out menu |
| **Material Top Tabs** | Content categories within a screen | Swipeable tabs |

**Typical nesting pattern:**

```
Root Stack
├── Auth Stack (Login, Register)
└── Main Stack
    └── Bottom Tabs
        ├── Home Stack (Feed → Post Detail)
        ├── Search Stack
        └── Profile Stack
```

Use **stack** when users need back navigation history. Use **tabs** for parallel top-level destinations. Use **drawer** when you have 5+ sections or need a global menu. Avoid nesting too deeply — each level adds complexity to typing and deep linking.

Choose `@react-navigation/native-stack` over the JS-based `@react-navigation/stack` for better performance (uses native screen containers).

---

### Q2: How do you pass data between screens in React Navigation v6?

**Answer:**

**1. Route params** — Primary method for forward navigation:

```typescript
navigation.navigate('Profile', { userId: '123', tab: 'posts' });
// Access: route.params.userId
```

**2. `setParams`** — Update current screen params:

```typescript
navigation.setParams({ title: 'Updated Title' });
```

**3. Global state** — For data shared across many screens (user profile, cart), use Context, Zustand, or Redux rather than passing through every screen.

**4. Callbacks in params** — Avoided in v6 (not serializable, breaks deep linking). Use event listeners or global state instead.

**5. `navigation.getState()`** — Read full navigation state (rare, for debugging).

Best practice: Params should be **minimal identifiers** (IDs, slugs), not full objects. Fetch detail data in the destination screen. This keeps deep links working and params serializable.

```typescript
// Good — ID only, fetch in destination
navigation.navigate('ProductDetail', { productId: 'abc' });

// Avoid — large objects in params
navigation.navigate('ProductDetail', { product: entireProductObject });
```

---

### Q3: How do you implement authentication flow with navigation guards?

**Answer:**

React Navigation has no middleware. The standard pattern is **conditional navigator rendering**:

```typescript
function AppNavigator() {
  const { user, isLoading } = useAuth();

  if (isLoading) return <SplashScreen />;

  return (
    <NavigationContainer>
      {user ? <MainStack /> : <AuthStack />}
    </NavigationContainer>
  );
}
```

**On login** — Reset navigation to prevent back to auth:

```typescript
navigation.reset({
  index: 0,
  routes: [{ name: 'Main' }],
});
```

**On logout** — Same reset pattern back to Auth.

**Screen-level guard** for role-based access:

```typescript
function AdminScreen({ navigation }: Props) {
  const { user } = useAuth();

  useEffect(() => {
    if (!user?.isAdmin) {
      navigation.replace('Home');
    }
  }, [user, navigation]);

  if (!user?.isAdmin) return null;
  return <AdminContent />;
}
```

Interview tip: Mention that `NavigationContainer` should not unmount on auth change — only swap the inner navigator to preserve linking state.

---

### Q4: How does deep linking work in React Navigation?

**Answer:**

Deep linking connects external URLs to in-app screens via three components:

**1. URL prefixes** — Schemes and domains your app handles:

```typescript
prefixes: ['myapp://', 'https://myapp.com']
```

**2. Config mapping** — Path patterns to screen names:

```typescript
config: {
  screens: {
    Product: 'product/:id',
    Profile: 'user/:userId',
  },
}
```

**3. Platform setup:**
- **iOS** — Associated Domains entitlement, `apple-app-site-association` file.
- **Android** — Intent filters in `AndroidManifest.xml`, `assetlinks.json`.

**Flow:** URL opened → OS routes to app → React Navigation parses path → matches config → navigates to screen with extracted params.

For **Expo**, use `expo-linking` and configure in `app.json`. Test with:

```bash
npx uri-scheme open myapp://product/123 --ios
adb shell am start -W -a android.intent.action.VIEW -d "myapp://product/123"
```

Handle cold start (app not running) vs warm start — `NavigationContainer` with `linking` handles both via `getInitialURL()` and URL event listeners.

---

### Q5: What is the difference between `navigate`, `push`, `replace`, and `reset`?

**Answer:**

| Method | Behavior | Use Case |
|--------|----------|----------|
| `navigate('Screen')` | Go to screen; if exists in stack, pop to it | Default navigation |
| `push('Screen')` | Always add new instance to stack | Multiple detail pages (A → B → C) |
| `replace('Screen')` | Swap current screen, no back | Login → Home (no back to login) |
| `reset({ routes })` | Replace entire navigation state | Logout, onboarding complete |
| `goBack()` | Pop current screen | Back button |
| `popToTop()` | Pop to first screen in stack | Return to list |

```typescript
// navigate — if ProductDetail is already in stack, pops back to it
navigation.navigate('ProductDetail', { id: '1' });

// push — always creates new instance (stack: List → Detail1 → Detail2)
navigation.push('ProductDetail', { id: '2' });

// replace — user can't go back to Login after auth
navigation.replace('Home');

// reset — clear entire history on logout
navigation.reset({ index: 0, routes: [{ name: 'Login' }] });
```

In v6, `navigate` no longer pushes by default if the screen isn't in the stack — it behaves differently based on navigator type. Use `push` explicitly when you need stack accumulation.

---

### Q6: How do you implement type-safe navigation in React Navigation v6?

**Answer:**

Define param lists for each navigator and use typed hooks:

```typescript
// types/navigation.ts
export type RootStackParamList = {
  Home: undefined;
  Profile: { userId: string };
  Settings: { section?: 'account' | 'privacy' };
};

// Screen component
import { NativeStackScreenProps } from '@react-navigation/native-stack';

type Props = NativeStackScreenProps<RootStackParamList, 'Profile'>;

function ProfileScreen({ route, navigation }: Props) {
  const { userId } = route.params; // typed as string
}
```

**For nested navigators**, use `CompositeScreenProps`:

```typescript
type TabProps = BottomTabScreenProps<MainTabParamList, 'Profile'>;
type RootProps = NativeStackScreenProps<RootStackParamList>;
type Props = CompositeScreenProps<TabProps, RootProps>;
```

**Global typing** via module augmentation:

```typescript
declare global {
  namespace ReactNavigation {
    interface RootParamList extends RootStackParamList {}
  }
}
```

This enables typed `useNavigation()` without generics everywhere. Run `npx react-navigation/setup-types` for automated setup in newer versions.

---

### Q7: How do you handle nested navigation and navigating to a specific tab/screen?

**Answer:**

**Navigate to nested screen** using dot notation or nested config:

```typescript
navigation.navigate('Main', {
  screen: 'Profile',
  params: { userId: '123' },
});
```

**Deep navigate through tabs into a stack:**

```typescript
navigation.navigate('Main', {
  screen: 'HomeTab',
  params: {
    screen: 'ProductDetail',
    params: { productId: 'abc' },
  },
});
```

**Common pattern — notification tap navigates to specific content:**

```typescript
function handleNotification(data: NotificationData) {
  navigation.navigate('Main', {
    screen: 'Messages',
    params: {
      screen: 'Chat',
      params: { chatId: data.chatId },
    },
  });
}
```

**Challenges in interviews:**
- Each nesting level needs its own param list type.
- Deep linking config must mirror the same nesting structure.
- `navigation.getParent()` accesses parent navigator when needed.
- `CommonActions.navigate()` works across nested navigators with full path.

---

### Q8: What are common React Navigation performance issues and fixes?

**Answer:**

**1. Re-rendering all screens** — By default, inactive tab screens stay mounted. Use:

```typescript
<Tab.Screen
  name="HeavyScreen"
  component={HeavyScreen}
  options={{ lazy: true }}  // Don't render until first focus
/>
```

**2. Unoptimized stack** — Ensure `react-native-screens` is installed and enabled:

```typescript
import { enableScreens } from 'react-native-screens';
enableScreens(true);
```

**3. Passing large params** — Causes serialization overhead. Pass IDs, not objects.

**4. Inline screen components** — Always define screen components outside render:

```typescript
// Bad — new component every render
<Stack.Screen name="Home" component={() => <Home />} />

// Good
<Stack.Screen name="Home" component={HomeScreen} />
```

**5. Heavy header options** — Memoize `screenOptions`:

```typescript
const screenOptions = useMemo(() => ({
  headerStyle: { backgroundColor: theme.primary },
}), [theme.primary]);
```

**6. Detach inactive screens** (native stack):

```typescript
screenOptions={{ detachInactiveScreens: true }}
```

**7. Avoid `navigation.addListener('state')` for business logic** — Use focus/blur listeners or state management instead.

---

## Best Practices Summary

| Practice | Reason |
|----------|--------|
| Use native stack over JS stack | Better performance and native feel |
| Pass IDs in params, not objects | Serializable, deep-link friendly |
| Reset navigation on auth state change | Prevent back navigation to auth screens |
| Type all param lists | Catch navigation bugs at compile time |
| Nest navigators logically (Stack → Tabs → Stack) | Matches user mental model |
| Configure linking config alongside navigators | Keeps deep links in sync |
| Use `lazy: true` on heavy tab screens | Faster initial tab render |
| Install `react-native-screens` | Native screen optimization |

---

**Navigation:** [← Forms & Validation](forms-and-validation.md) | [Networking →](networking.md)
