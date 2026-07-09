# Push Notifications

**Navigation:** [← Networking](networking.md) | [Data Persistence →](data-persistence.md)

---

## Table of Contents

- [Overview](#overview)
- [Theory](#theory)
  - [FCM and APNs Architecture](#fcm-and-apns-architecture)
  - [Library Comparison](#library-comparison)
  - [Permission Flow iOS vs Android 13+](#permission-flow-ios-vs-android-13)
  - [App State Handling](#app-state-handling)
  - [Deep Linking from Notifications](#deep-linking-from-notifications)
  - [Token Registration and Backend Sync](#token-registration-and-backend-sync)
  - [Local vs Remote Notifications](#local-vs-remote-notifications)
- [Code Examples](#code-examples)
- [Interview Questions & Answers](#interview-questions--answers)
- [Best Practices Summary](#best-practices-summary)

---

## Overview

Push notifications are a critical channel for user engagement, transactional alerts, and re-activation in React Native apps. Unlike web push, mobile push requires platform-specific infrastructure — **Firebase Cloud Messaging (FCM)** on Android and **Apple Push Notification service (APNs)** on iOS — plus careful handling of permissions, app lifecycle states, and token lifecycle management.

This guide covers the architecture, library choices, implementation patterns, and interview topics you'll encounter from mid-level through senior React Native roles.

---

## Theory

### FCM and APNs Architecture

Both platforms follow a similar high-level flow: your backend sends a message to the platform push service, which delivers it to the device. The key difference is that **Android uses FCM end-to-end**, while **iOS requires APNs as the final delivery layer** (FCM can act as a proxy for iOS when using Firebase).

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐     ┌─────────────┐
│ Your Backend│────▶│ FCM (Google) │────▶│ Android App │     │             │
│             │     └──────────────┘     └─────────────┘     │             │
│             │     ┌──────────────┐     ┌─────────────┐     │   Device    │
│             │────▶│ FCM → APNs   │────▶│   iOS App   │────▶│             │
└─────────────┘     └──────────────┘     └─────────────┘     └─────────────┘
```

**FCM (Android):**
- Google-operated push delivery service
- Device receives messages via Google Play Services
- Supports data-only messages (silent), notification messages (system tray), and combined payloads
- Token-based targeting — each app install gets a unique FCM registration token

**APNs (iOS):**
- Apple-operated push delivery service
- Requires APNs authentication key (.p8) or certificate (.p12) configured on your backend
- Two delivery environments: **sandbox** (development) and **production**
- Device token is unique per app install; format differs from FCM tokens
- Requires push notification entitlement in Xcode and valid provisioning profile

**Payload types:**

| Type | Android (FCM) | iOS (APNs) | Visible to user? |
|------|---------------|------------|------------------|
| Notification | `notification` key | `aps.alert` | Yes (system tray) |
| Data-only | `data` key only | `content-available: 1` | No (background processing) |
| Combined | Both keys | Alert + data | Yes + background data |

**Interview key point:** On iOS, if the user force-quits the app, silent/data-only pushes may not wake the app. Notification messages with alerts still appear in the tray but won't trigger JS handlers until the user taps.

### Library Comparison

Three dominant approaches exist in the React Native ecosystem:

| Library | Best For | Pros | Cons |
|---------|----------|------|------|
| `@react-native-firebase/messaging` | Bare RN + Firebase | Full FCM/APNs integration, background handlers, token management | Requires native Firebase setup, larger binary |
| `@notifee/react-native` | Display & channel control | Rich local notifications, Android channels, iOS categories, foreground display | Does not handle token registration or remote receipt alone |
| `expo-notifications` | Expo managed/bare | Unified API, EAS push support, simpler setup | Less control over native edge cases; Expo SDK coupling |

**Recommended combination for bare React Native:**
- **Firebase Messaging** — token registration, background/quit handlers, FCM data messages
- **Notifee** — display notifications in foreground, create Android notification channels, action buttons, grouped notifications

**Expo projects** typically use `expo-notifications` exclusively, with EAS handling APNs credentials and FCM configuration.

### Permission Flow iOS vs Android 13+

**iOS:**
- Explicit opt-in required via `requestPermissions()` — user sees system dialog
- Permission covers alert, badge, and sound (configurable)
- Denied permission cannot be re-requested in-app; user must go to Settings
- Provisional authorization (iOS 12+) delivers quietly to Notification Center without prompt

**Android (API 33 / Android 13+):**
- `POST_NOTIFICATIONS` runtime permission required (similar to iOS)
- Android 12 and below: notifications enabled by default, no runtime prompt
- User can disable per-app in system settings at any time
- Notification channels (API 26+) let users control categories independently

**Permission strategy:**
1. Request at a **contextual moment** (after user sees value), not on first launch
2. Check current status before requesting
3. If denied on iOS, show in-app explanation with deep link to Settings
4. Gracefully degrade — app works without push, re-prompt later if appropriate

### App State Handling

Notifications behave differently depending on app state:

| App State | Android | iOS | JS Handler Fires? |
|-----------|---------|-----|-------------------|
| **Foreground** | Data + notification received | Notification received | Yes — must display manually (Notifee) |
| **Background** | System tray + background handler | System tray + background handler | Yes — `setBackgroundMessageHandler` |
| **Killed/Quit** | System tray only | System tray only | No — only on user tap via `getInitialNotification` |

**Foreground:** Neither platform shows a system notification automatically when the app is in foreground. You must create a local notification (Notifee / expo-notifications) to display it.

**Background:** `setBackgroundMessageHandler` runs in a headless JS context. Keep work minimal — no UI updates, no long-running tasks. iOS gives ~30 seconds for background processing.

**Killed:** Only the notification tap event is available via `getInitialNotification()` (Android) or `onNotificationOpenedApp` / `getInitialNotification` (iOS). Store pending navigation intent and process after app mounts.

### Deep Linking from Notifications

Notification payloads should include a **routing payload** that your app interprets:

```json
{
  "notification": {
    "title": "New message",
    "body": "Sarah sent you a photo"
  },
  "data": {
    "screen": "Chat",
    "chatId": "abc123",
    "deepLink": "myapp://chat/abc123"
  }
}
```

**Handling flow:**
1. User taps notification → app opens (from background or killed)
2. Read `data` payload from the notification response
3. Navigate to target screen with params
4. Clear notification badge if applicable

Use React Navigation's **linking config** or a centralized `NotificationRouter` to map payload keys to screen routes. Handle the race condition where navigation isn't ready yet (app still mounting from killed state).

### Token Registration and Backend Sync

Each app install generates a unique device token:

- **FCM token** (Android and iOS-via-Firebase) — can rotate; listen for `onTokenRefresh`
- **APNs device token** (iOS direct) — changes on app reinstall or OS update

**Backend sync pattern:**
1. Request permission
2. Get device token from FCM/APNs
3. POST token to your backend with user ID, platform, app version
4. Listen for token refresh and re-sync
5. On logout, delete token from backend
6. On login, register token against new user

**Multi-device:** One user may have multiple tokens (phone + tablet). Backend should store tokens as a collection, not a single value.

### Local vs Remote Notifications

| Aspect | Local Notifications | Remote Push |
|--------|--------------------|----|
| Trigger | App schedules on device | Backend sends via FCM/APNs |
| Network | Not required to display | Required for delivery |
| Use cases | Reminders, timers, geofences | Marketing, chat, transactional |
| Scheduling | `trigger` with date/time/interval | Server decides when to send |
| Library | Notifee, expo-notifications | Firebase Messaging + display library |

Local notifications are ideal for **offline-first reminders** (medication, calendar). Remote push requires backend infrastructure but enables **real-time, server-driven** messaging.

---

## Code Examples

### Firebase Messaging Setup with Notifee

```typescript
// src/notifications/setupNotifications.ts
import messaging, {
  FirebaseMessagingTypes,
} from '@react-native-firebase/messaging';
import notifee, { AndroidImportance, EventType } from '@notifee/react-native';
import { Platform } from 'react-native';

export async function setupNotificationChannels(): Promise<void> {
  if (Platform.OS === 'android') {
    await notifee.createChannel({
      id: 'default',
      name: 'Default',
      importance: AndroidImportance.HIGH,
      vibration: true,
    });

    await notifee.createChannel({
      id: 'messages',
      name: 'Messages',
      importance: AndroidImportance.HIGH,
      sound: 'message_tone',
    });
  }
}

export async function requestNotificationPermission(): Promise<boolean> {
  const authStatus = await messaging().requestPermission();
  const enabled =
    authStatus === messaging.AuthorizationStatus.AUTHORIZED ||
    authStatus === messaging.AuthorizationStatus.PROVISIONAL;

  return enabled;
}

export async function displayForegroundNotification(
  remoteMessage: FirebaseMessagingTypes.RemoteMessage,
): Promise<void> {
  const { notification, data } = remoteMessage;

  await notifee.displayNotification({
    title: notification?.title ?? 'New notification',
    body: notification?.body ?? '',
    data: data as Record<string, string>,
    android: {
      channelId: (data?.channelId as string) ?? 'default',
      pressAction: { id: 'default' },
      smallIcon: 'ic_notification',
    },
    ios: {
      sound: 'default',
      foregroundPresentationOptions: {
        badge: true,
        sound: true,
        banner: true,
        list: true,
      },
    },
  });
}

export function registerForegroundHandler(): () => void {
  return messaging().onMessage(async (remoteMessage) => {
    await displayForegroundNotification(remoteMessage);
  });
}

export function registerBackgroundHandler(): void {
  messaging().setBackgroundMessageHandler(async (remoteMessage) => {
    // Headless context — no UI, keep work minimal
    console.log('Background message:', remoteMessage.messageId);
  });
}

export function registerNotifeeForegroundEvents(
  onPress: (data: Record<string, string>) => void,
): () => void {
  return notifee.onForegroundEvent(({ type, detail }) => {
    if (type === EventType.PRESS && detail.notification?.data) {
      onPress(detail.notification.data as Record<string, string>);
    }
  });
}
```

### Permission Flow with Contextual Prompt

```typescript
// src/notifications/useNotificationPermission.ts
import { useCallback, useEffect, useState } from 'react';
import messaging from '@react-native-firebase/messaging';
import { Linking, Platform, PermissionsAndroid } from 'react-native';

type PermissionStatus = 'granted' | 'denied' | 'not_determined';

export function useNotificationPermission() {
  const [status, setStatus] = useState<PermissionStatus>('not_determined');

  const checkPermission = useCallback(async () => {
    if (Platform.OS === 'android' && Platform.Version >= 33) {
      const result = await PermissionsAndroid.check(
        PermissionsAndroid.PERMISSIONS.POST_NOTIFICATIONS,
      );
      setStatus(result ? 'granted' : 'denied');
      return result;
    }

    const authStatus = await messaging().hasPermission();
    const granted =
      authStatus === messaging.AuthorizationStatus.AUTHORIZED ||
      authStatus === messaging.AuthorizationStatus.PROVISIONAL;

    setStatus(granted ? 'granted' : 'denied');
    return granted;
  }, []);

  const requestPermission = useCallback(async (): Promise<boolean> => {
    if (Platform.OS === 'android' && Platform.Version >= 33) {
      const result = await PermissionsAndroid.request(
        PermissionsAndroid.PERMISSIONS.POST_NOTIFICATIONS,
      );
      const granted = result === PermissionsAndroid.RESULTS.GRANTED;
      setStatus(granted ? 'granted' : 'denied');
      return granted;
    }

    const authStatus = await messaging().requestPermission();
    const granted =
      authStatus === messaging.AuthorizationStatus.AUTHORIZED ||
      authStatus === messaging.AuthorizationStatus.PROVISIONAL;

    setStatus(granted ? 'granted' : 'denied');
    return granted;
  }, []);

  const openSettings = useCallback(() => {
    Linking.openSettings();
  }, []);

  useEffect(() => {
    checkPermission();
  }, [checkPermission]);

  return { status, checkPermission, requestPermission, openSettings };
}
```

### Token Registration and Backend Sync

```typescript
// src/notifications/tokenService.ts
import messaging from '@react-native-firebase/messaging';
import { Platform } from 'react-native';
import { apiClient } from '../api/client';

interface DeviceTokenPayload {
  token: string;
  platform: 'ios' | 'android';
  appVersion: string;
}

export async function registerDeviceToken(userId: string): Promise<void> {
  const token = await messaging().getToken();

  if (!token) {
    throw new Error('Failed to obtain FCM token');
  }

  const payload: DeviceTokenPayload = {
    token,
    platform: Platform.OS as 'ios' | 'android',
    appVersion: '1.0.0', // from app config
  };

  await apiClient.post(`/users/${userId}/device-tokens`, payload);
}

export async function unregisterDeviceToken(userId: string): Promise<void> {
  const token = await messaging().getToken();
  if (token) {
    await apiClient.delete(`/users/${userId}/device-tokens/${token}`);
    await messaging().deleteToken();
  }
}

export function listenForTokenRefresh(userId: string): () => void {
  return messaging().onTokenRefresh(async (newToken) => {
    await apiClient.post(`/users/${userId}/device-tokens`, {
      token: newToken,
      platform: Platform.OS,
    });
  });
}
```

### Deep Link Navigation from Notification Tap

```typescript
// src/notifications/notificationRouter.ts
import messaging from '@react-native-firebase/messaging';
import notifee, { EventType } from '@notifee/react-native';
import { NavigationContainerRef } from '@react-navigation/native';

type RootParamList = {
  Home: undefined;
  Chat: { chatId: string };
  OrderDetails: { orderId: string };
};

let navigationRef: NavigationContainerRef<RootParamList> | null = null;

export function setNavigationRef(
  ref: NavigationContainerRef<RootParamList>,
): void {
  navigationRef = ref;
}

function navigateFromPayload(data: Record<string, string>): void {
  if (!navigationRef?.isReady()) {
    // Queue for when navigation mounts (killed state)
    pendingNotificationData = data;
    return;
  }

  switch (data.screen) {
    case 'Chat':
      navigationRef.navigate('Chat', { chatId: data.chatId });
      break;
    case 'OrderDetails':
      navigationRef.navigate('OrderDetails', { orderId: data.orderId });
      break;
    default:
      navigationRef.navigate('Home');
  }
}

let pendingNotificationData: Record<string, string> | null = null;

export function processPendingNotification(): void {
  if (pendingNotificationData) {
    navigateFromPayload(pendingNotificationData);
    pendingNotificationData = null;
  }
}

export function setupNotificationNavigation(): () => void {
  // App opened from background via notification tap
  const unsubscribeOpened = messaging().onNotificationOpenedApp(
    (remoteMessage) => {
      if (remoteMessage.data) {
        navigateFromPayload(remoteMessage.data as Record<string, string>);
      }
    },
  );

  // App opened from killed state via notification tap
  messaging()
    .getInitialNotification()
    .then((remoteMessage) => {
      if (remoteMessage?.data) {
        navigateFromPayload(remoteMessage.data as Record<string, string>);
      }
    });

  // Notifee foreground press events
  const unsubscribeNotifee = notifee.onForegroundEvent(({ type, detail }) => {
    if (type === EventType.PRESS && detail.notification?.data) {
      navigateFromPayload(detail.notification.data as Record<string, string>);
    }
  });

  return () => {
    unsubscribeOpened();
    unsubscribeNotifee();
  };
}
```

### Local Notification Scheduling

```typescript
// src/notifications/localNotifications.ts
import notifee, {
  TimestampTrigger,
  TriggerType,
  AndroidImportance,
} from '@notifee/react-native';

export async function scheduleReminderNotification(
  title: string,
  body: string,
  fireDate: Date,
): Promise<string> {
  const trigger: TimestampTrigger = {
    type: TriggerType.TIMESTAMP,
    timestamp: fireDate.getTime(),
  };

  return notifee.createTriggerNotification(
    {
      title,
      body,
      android: {
        channelId: 'default',
        importance: AndroidImportance.HIGH,
        pressAction: { id: 'default' },
      },
    },
    trigger,
  );
}

export async function cancelScheduledNotification(
  notificationId: string,
): Promise<void> {
  await notifee.cancelNotification(notificationId);
}

export async function cancelAllScheduledNotifications(): Promise<void> {
  await notifee.cancelAllNotifications();
}
```

### Expo Notifications Alternative

```typescript
// Expo approach — src/notifications/expoSetup.ts
import * as Notifications from 'expo-notifications';
import * as Device from 'expo-device';
import { Platform } from 'react-native';

Notifications.setNotificationHandler({
  handleNotification: async () => ({
    shouldShowAlert: true,
    shouldPlaySound: true,
    shouldSetBadge: true,
    shouldShowBanner: true,
    shouldShowList: true,
  }),
});

export async function registerForPushNotificationsAsync(): Promise<
  string | undefined
> {
  if (!Device.isDevice) {
    console.warn('Push notifications require a physical device');
    return undefined;
  }

  const { status: existingStatus } =
    await Notifications.getPermissionsAsync();
  let finalStatus = existingStatus;

  if (existingStatus !== 'granted') {
    const { status } = await Notifications.requestPermissionsAsync();
    finalStatus = status;
  }

  if (finalStatus !== 'granted') {
    return undefined;
  }

  if (Platform.OS === 'android') {
    await Notifications.setNotificationChannelAsync('default', {
      name: 'Default',
      importance: Notifications.AndroidImportance.MAX,
    });
  }

  const tokenData = await Notifications.getExpoPushTokenAsync({
    projectId: 'your-eas-project-id',
  });

  return tokenData.data;
}
```

---

## Interview Questions & Answers

### Q1: Explain the FCM and APNs push notification architecture. How does a message travel from your backend to the user's device?

**Answer:**

Push delivery follows a **server → platform service → device** pipeline:

**Android (FCM):**
1. Your backend sends an HTTP POST to `https://fcm.googleapis.com/v1/projects/{projectId}/messages:send` with the device FCM token and payload
2. FCM validates credentials (service account OAuth token) and routes to the target device via Google Play Services
3. The Firebase SDK on the device receives the message and invokes the appropriate handler (foreground listener, background handler, or displays system notification)

**iOS (APNs):**
1. Your backend sends an HTTP/2 POST to `api.push.apple.com` (production) or `api.sandbox.push.apple.com` (development) with the APNs device token
2. APNs authenticates via JWT signed with your `.p8` key (or legacy certificate)
3. Apple delivers to the device; the OS displays the notification or wakes the app for silent pushes

**When using Firebase on iOS:** FCM acts as an intermediary — your backend talks only to FCM, and FCM forwards to APNs. This simplifies backend code (one API for both platforms) but adds a dependency on Firebase.

**Payload structure matters:**
- **Notification payload** — OS displays automatically (background/killed)
- **Data-only payload** — App must handle display; useful for silent sync
- **Combined** — Notification shown + data available to JS handlers

**Interview tip:** Mention that push delivery is **best-effort**, not guaranteed. APNs and FCM may throttle, delay, or drop messages. Critical flows (OTP, payment confirmation) should have in-app fallback (polling or WebSocket).

---

### Q2: Compare @react-native-firebase/messaging, Notifee, and expo-notifications. When would you use each?

**Answer:**

These libraries solve **different layers** of the push stack:

| Concern | Firebase Messaging | Notifee | expo-notifications |
|---------|-------------------|---------|-------------------|
| Token registration | Yes | No | Yes |
| Background message handler | Yes | No | Yes |
| Foreground display | No (manual) | Yes | Yes |
| Android channels | No | Yes | Yes |
| Action buttons | No | Yes | Limited |
| iOS categories | No | Yes | Yes |
| Expo managed workflow | No | Yes (with config) | Yes (native) |

**@react-native-firebase/messaging:**
- Handles the **transport layer** — receiving remote messages, token lifecycle, background/killed handlers
- Does NOT display notifications in foreground — you must use Notifee or another display library
- Required for bare React Native apps using Firebase as push provider

**@notifee/react-native:**
- Handles the **presentation layer** — displaying notifications, channels, badges, actions, grouping
- Works with Firebase Messaging: receive via FCM, display via Notifee
- Best choice when you need rich Android notification features (progress bars, styled layouts, quick reply)

**expo-notifications:**
- **All-in-one** for Expo projects — token, permissions, display, scheduling
- Simpler API but less granular control
- Push credentials managed via EAS (APNs key, FCM server key)
- Good for teams prioritizing speed over native customization

**Recommended bare RN stack:** Firebase Messaging + Notifee
**Recommended Expo stack:** expo-notifications alone (or with EAS Push)

---

### Q3: How does the notification permission flow differ between iOS and Android 13+?

**Answer:**

**iOS — always required explicit consent:**
```typescript
const authStatus = await messaging().requestPermission();
// Shows system dialog: "App would like to send you notifications"
// Options: Allow | Don't Allow
```
- User must opt in; no notifications without permission
- Permission covers alert, badge, sound (request specific options)
- **Once denied, you cannot re-prompt** — must direct user to Settings → App → Notifications
- iOS 12+ supports **provisional authorization** — notifications delivered quietly to Notification Center without prompt (good for gradual opt-in)

**Android 13+ (API 33) — runtime permission introduced:**
```typescript
const granted = await PermissionsAndroid.request(
  PermissionsAndroid.PERMISSIONS.POST_NOTIFICATIONS,
);
```
- Before API 33, notifications were enabled by default at install time
- Android 13+ requires explicit `POST_NOTIFICATIONS` runtime permission (mirrors iOS)
- Must declare in `AndroidManifest.xml`: `<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />`
- Android 12 and below: no runtime prompt needed

**Android notification channels (API 26+):**
- Even with permission granted, users can disable individual channels
- Always create channels before displaying notifications
- Check channel importance — user may have muted a channel

**Best practice for both platforms:**
1. Don't request on first launch — wait for contextual moment
2. Show a pre-permission explainer screen ("Get notified about new messages")
3. If denied, offer "Enable in Settings" button with `Linking.openSettings()`
4. Re-check permission status on app foreground (user may change in Settings)

---

### Q4: How do you handle push notifications in foreground, background, and killed app states?

**Answer:**

Each state requires a different handler:

**Foreground (app visible):**
```typescript
messaging().onMessage(async (remoteMessage) => {
  // System does NOT show notification automatically
  await notifee.displayNotification({ ... });
});
```
- Both platforms suppress system tray notifications when app is foregrounded
- You must manually display using Notifee or in-app banner
- Full JS context available — can update UI directly

**Background (app minimized):**
```typescript
// Register in index.js (outside React component tree)
messaging().setBackgroundMessageHandler(async (remoteMessage) => {
  // Headless JS — no React, no UI
  // Process data, update local storage, schedule local notification
});
```
- Notification with `notification` key displays in system tray automatically
- Background handler runs in isolated JS context (~30 seconds on iOS)
- Cannot call `setState` or navigate — no React tree mounted

**Killed/Quit (app not running):**
- No JS executes until user taps the notification
- Retrieve tap data on next launch:
```typescript
const initialNotification = await messaging().getInitialNotification();
if (initialNotification) {
  // Navigate based on initialNotification.data
}
```
- Also handle `onNotificationOpenedApp` for background → foreground via tap

**Common interview pitfall:** Forgetting that `setBackgroundMessageHandler` must be registered in **`index.js`**, not inside a React component. Registering inside a component won't work for killed-state background delivery.

**State diagram:**
```
Message arrives
  ├── Foreground → onMessage → display via Notifee
  ├── Background → system tray + setBackgroundMessageHandler
  └── Killed → system tray only → getInitialNotification on tap
```

---

### Q5: How do you implement deep linking when a user taps a push notification?

**Answer:**

Deep linking from notifications requires a **payload → route mapping** strategy:

**Step 1 — Backend sends routing data:**
```json
{
  "notification": { "title": "Order shipped", "body": "Track your package" },
  "data": {
    "screen": "OrderDetails",
    "orderId": "ORD-12345"
  }
}
```

**Step 2 — Handle tap in all entry points:**
```typescript
// Background tap
messaging().onNotificationOpenedApp((msg) => {
  navigateFromPayload(msg.data);
});

// Killed state tap
const initial = await messaging().getInitialNotification();
if (initial) navigateFromPayload(initial.data);

// Foreground Notifee tap
notifee.onForegroundEvent(({ type, detail }) => {
  if (type === EventType.PRESS) navigateFromPayload(detail.notification?.data);
});
```

**Step 3 — Navigation with readiness guard:**
```typescript
function navigateFromPayload(data: Record<string, string>) {
  if (!navigationRef.isReady()) {
    pendingRoute = data; // Process after NavigationContainer mounts
    return;
  }
  navigationRef.navigate(data.screen, { id: data.orderId });
}
```

**Integration with React Navigation linking:**
```typescript
const linking = {
  prefixes: ['myapp://'],
  config: {
    screens: {
      OrderDetails: 'order/:orderId',
      Chat: 'chat/:chatId',
    },
  },
};
```

**Key challenges to mention:**
- **Race condition** — Navigation may not be ready when app launches from killed state; queue the route
- **Cold start delay** — Auth may not be loaded yet; wait for auth state before navigating to protected screens
- **Duplicate navigation** — Guard against navigating twice if both `getInitialNotification` and `onNotificationOpenedApp` fire
- **Universal links** — For marketing campaigns, combine push data with HTTPS deep links for fallback when app isn't installed

---

### Q6: How do you manage FCM/APNs token registration and sync with your backend?

**Answer:**

Token lifecycle management is critical for reliable push delivery:

**Registration flow:**
```typescript
async function syncDeviceToken(userId: string) {
  const token = await messaging().getToken();
  await api.post('/device-tokens', {
    token,
    platform: Platform.OS,
    appVersion: DeviceInfo.getVersion(),
    deviceId: await DeviceInfo.getUniqueId(),
  });
}
```

**When to sync:**
| Event | Action |
|-------|--------|
| User logs in | Register token with user ID |
| User logs out | Delete token from backend |
| Token refresh (`onTokenRefresh`) | Update backend with new token |
| App update | Re-register (token may change) |
| Permission granted | Register immediately |

**Token refresh handling:**
```typescript
messaging().onTokenRefresh(async (newToken) => {
  await api.put('/device-tokens', { token: newToken });
});
```

**Backend data model:**
```typescript
interface DeviceToken {
  id: string;
  userId: string;
  token: string;
  platform: 'ios' | 'android';
  appVersion: string;
  createdAt: Date;
  lastUsedAt: Date;
}
```

**Multi-device support:** Store tokens as a **one-to-many** relationship (user → tokens[]). When sending a push, target all active tokens for the user.

**Stale token cleanup:** FCM/APNs return error codes for invalid tokens. Backend should remove tokens that fail delivery and periodically prune inactive tokens.

**Security considerations:**
- Associate tokens with authenticated user sessions
- Delete tokens on logout to prevent cross-user notification leakage
- Rate-limit token registration endpoint
- Never expose FCM server key or APNs private key in the app

---

### Q7: What is the difference between local and remote push notifications? When would you use each?

**Answer:**

**Remote push notifications** are sent from your backend through FCM/APNs:

- Require network connectivity for delivery
- Enable real-time, server-driven messaging (chat, breaking news, order updates)
- Backend controls timing, targeting, and content
- Support user segmentation and A/B testing from server
- Require token registration and backend infrastructure

**Local notifications** are scheduled by the app on the device:

- Do not require network to fire (already scheduled locally)
- Triggered by time, interval, or location (geofence)
- Use cases: reminders, alarms, timer completion, offline scheduled events
- Created via Notifee `createTriggerNotification` or expo-notifications `scheduleNotificationAsync`

```typescript
// Local — fires in 1 hour regardless of network
await notifee.createTriggerNotification(
  { title: 'Take your medication', body: 'Daily reminder' },
  { type: TriggerType.TIMESTAMP, timestamp: Date.now() + 3600000 },
);

// Remote — server decides when to send
// POST to FCM with device token
```

**Hybrid pattern (common in production):**
1. Server sends silent data push → app receives in background
2. App schedules local notification with personalized content
3. Benefits: rich local display control + server-triggered timing

**When to use which:**

| Scenario | Type | Why |
|----------|------|-----|
| Chat message received | Remote | Real-time, server knows when message sent |
| Daily medication reminder | Local | Reliable offline scheduling |
| Promotional campaign | Remote | Server controls audience and timing |
| Timer/alarm completion | Local | No server needed, precise timing |
| Calendar event reminder | Local | Synced from local calendar data |
| Breaking news alert | Remote | Server-driven, time-sensitive |

**Interview tip:** Mention that iOS limits the number of pending local notifications (64) and that excessive scheduling can impact battery. Remote pushes are subject to APNs throttling if the app sends too many silent notifications.

---

## Best Practices Summary

| Practice | Reason |
|----------|--------|
| Request permission at a contextual moment | Higher opt-in rates than first-launch prompt |
| Use Firebase Messaging + Notifee (bare RN) | Separation of transport and presentation layers |
| Register background handler in `index.js` | Required for killed-state background processing |
| Display foreground notifications via Notifee | System doesn't show tray notifications in foreground |
| Sync tokens on login, logout, and refresh | Prevent stale or cross-user token issues |
| Include routing data in notification payload | Enable deep linking on tap |
| Queue navigation for killed-state taps | Navigation may not be ready on cold start |
| Create Android notification channels before display | Required on API 26+; users control per channel |
| Handle permission denial gracefully | Offer Settings link; app must work without push |
| Clean up stale tokens on backend | FCM/APNs errors indicate invalid tokens |
| Test on physical devices | Simulators have limited push support (especially iOS) |
| Never store FCM server key in the app | Backend-only secret; use server to send pushes |

---

**Navigation:** [← Networking](networking.md) | [Data Persistence →](data-persistence.md)
