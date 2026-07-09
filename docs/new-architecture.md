# New Architecture

**Navigation:** [← Native Modules & Bridge](native-modules-bridge.md) | [Upgrading React Native →](upgrading-react-native.md)

---

## Table of Contents

- [Overview](#overview)
- [Theory](#theory)
  - [Why the New Architecture](#why-the-new-architecture)
  - [Fabric Renderer](#fabric-renderer)
  - [TurboModules](#turbomodules)
  - [Codegen](#codegen)
  - [Hermes Engine](#hermes-engine)
  - [Migration Steps](#migration-steps)
  - [Benefits and Trade-offs](#benefits-and-trade-offs)
- [Code Examples](#code-examples)
- [Interview Questions & Answers](#interview-questions--answers)
- [Best Practices Summary](#best-practices-summary)

---

## Overview

The React Native New Architecture replaces the legacy asynchronous bridge with a modern, synchronous, type-safe system built on JSI (JavaScript Interface). It comprises three pillars: **Fabric** (new renderer), **TurboModules** (new native modules), and **Codegen** (automated bindings). Combined with the **Hermes** JavaScript engine, the New Architecture delivers significant performance improvements and is the default for React Native 0.76+.

This guide covers the architecture components, migration process, and interview topics essential for senior React Native roles.

---

## Theory

### Why the New Architecture

The legacy bridge had fundamental limitations:

- **Async-only communication** — Every native call queued and serialized
- **No type safety** — Runtime errors from incorrect method signatures
- **Eager module loading** — All native modules loaded at startup
- **No synchronous layout** — Layout calculations required async round trips
- **JSON serialization bottleneck** — Performance overhead on every call

The New Architecture solves these with direct JSI bindings, lazy loading, compile-time type generation, and synchronous rendering.

### Fabric Renderer

Fabric is the **new rendering system** that replaces the legacy UI Manager:

- **Synchronous layout** — Yoga layout runs on JS thread via JSI without bridge crossing
- **Shadow tree** — C++ shadow tree mirrors React tree for layout calculation
- **Concurrent rendering** — Supports React 18 concurrent features (Suspense, transitions)
- **Type-safe native components** — Codegen generates component props from TypeScript specs
- **Priority-based rendering** — Urgent updates (touch) prioritized over non-urgent (data)

### TurboModules

TurboModules replace legacy NativeModules:

- **Lazy loading** — Modules loaded only when first accessed
- **JSI direct calls** — No serialization, synchronous when needed
- **Codegen bindings** — TypeScript spec generates C++ JSI glue code
- **Strong typing** — Compile-time validation of method signatures
- **Backward compatible** — Legacy modules still work via interop layer

### Codegen

Codegen is a build-time tool that reads TypeScript/Flow specs and generates:

- C++ JSI bindings (TurboModule implementations)
- Objective-C++ protocol stubs (iOS)
- Java abstract classes (Android)
- JavaScript type definitions

This eliminates manual bridge code and ensures type consistency across all layers.

### Hermes Engine

Hermes is a JavaScript engine optimized for React Native:

- **Ahead-of-time bytecode compilation** — Faster startup (no JIT warmup)
- **Smaller memory footprint** — Important for low-end Android devices
- **Built-in debugger** — Integrated with React Native DevTools
- **Default since RN 0.70** — Enabled by default in new projects
- **Required for New Architecture** — JSI integration is Hermes-first

### Migration Steps

Migration is incremental and backward-compatible:

1. Enable New Architecture flag in native config
2. Update libraries to New Architecture-compatible versions
3. Migrate custom native modules to TurboModules
4. Migrate custom native components to Fabric components
5. Test thoroughly on both platforms
6. Remove legacy bridge interop when all modules migrated

### Benefits and Trade-offs

**Benefits:**
- 2-3x faster startup with lazy module loading
- Synchronous native calls eliminate bridge latency
- React 18 concurrent features fully supported
- Type-safe native interfaces reduce runtime crashes
- Better memory management with shared C++ layer

**Trade-offs:**
- Library ecosystem still catching up
- Migration effort for custom native code
- Larger binary size (C++ runtime)
- Debugging tools still maturing

---

## Code Examples

### Enabling New Architecture

**Android (`android/gradle.properties`):**

```properties
newArchEnabled=true
hermesEnabled=true
```

**iOS (`ios/Podfile`):**

```ruby
ENV['RCT_NEW_ARCH_ENABLED'] = '1'
```

**Verify at runtime:**

```typescript
import { Platform } from 'react-native';

export function getArchitectureInfo(): {
  isNewArch: boolean;
  isHermes: boolean;
  platform: string;
} {
  return {
    isNewArch: global.RN$Bridgeless === true || global.__turboModuleProxy != null,
    isHermes: global.HermesInternal != null,
    platform: Platform.OS,
  };
}
```

### TurboModule Spec with Codegen

```typescript
// specs/NativeLocalStorage.ts
import type { TurboModule } from 'react-native';
import { TurboModuleRegistry } from 'react-native';

export interface Spec extends TurboModule {
  setItem(key: string, value: string): void;
  getItem(key: string): string | null;
  removeItem(key: string): void;
  clear(): void;
}

export default TurboModuleRegistry.getEnforcing<Spec>('LocalStorage');
```

**package.json Codegen config:**

```json
{
  "codegenConfig": {
    "name": "AppSpecs",
    "type": "modules",
    "jsSrcsDir": "specs",
    "android": {
      "javaPackageName": "com.myapp.specs"
    }
  }
}
```

### Fabric Component Spec

```typescript
// specs/NativeCustomViewNativeComponent.ts
import type { ViewProps } from 'react-native';
import type { DirectEventHandler, Double } from 'react-native/Libraries/Types/CodegenTypes';
import codegenNativeComponent from 'react-native/Libraries/Utilities/codegenNativeComponent';

type OnValueChangeEvent = Readonly<{ value: Double }>;

interface NativeProps extends ViewProps {
  value: Double;
  onValueChange?: DirectEventHandler<OnValueChangeEvent>;
}

export default codegenNativeComponent<NativeProps>('CustomView');
```

### Using TurboModule in Application Code

```typescript
import NativeLocalStorage from '../specs/NativeLocalStorage';

export const localStorage = {
  set(key: string, value: string): void {
    NativeLocalStorage.setItem(key, value);
  },

  get(key: string): string | null {
    return NativeLocalStorage.getItem(key);
  },

  remove(key: string): void {
    NativeLocalStorage.removeItem(key);
  },

  clear(): void {
    NativeLocalStorage.clear();
  },
};
```

### Checking Library Compatibility

```typescript
import { TurboModuleRegistry } from 'react-native';

function isModuleAvailable(moduleName: string): boolean {
  try {
    return TurboModuleRegistry.get(moduleName) != null;
  } catch {
    return false;
  }
}

export function checkLibraryCompatibility(): Record<string, boolean> {
  const modules = [
    'ReanimatedModule',
    'RNGestureHandlerModule',
    'RNCSafeAreaContext',
    'RNScreensModule',
  ];

  return modules.reduce(
    (acc, name) => ({ ...acc, [name]: isModuleAvailable(name) }),
    {},
  );
}
```

### Migration Helper — Feature Flag Pattern

```typescript
import { NativeModules, TurboModuleRegistry } from 'react-native';

function getStorageModule() {
  const turboModule = TurboModuleRegistry.get('LocalStorage');
  if (turboModule) return turboModule;

  return NativeModules.LocalStorage;
}

export const storage = {
  async setItem(key: string, value: string): Promise<void> {
    const module = getStorageModule();
    if ('setItem' in module && typeof module.setItem === 'function') {
      module.setItem(key, value);
    } else {
      await module.setItem(key, value);
    }
  },
};
```

---

## Interview Questions & Answers

### Q1: What are the three pillars of the React Native New Architecture?

**Answer:**

**1. Fabric (Renderer)**
- Replaces the legacy UIManager
- C++ shadow tree for synchronous layout via JSI
- Supports React 18 concurrent rendering (Suspense, useTransition)
- Priority-based update scheduling (touch events > data updates)

**2. TurboModules (Native Modules)**
- Replace legacy NativeModules bridge
- Lazy-loaded — modules initialized on first access, not at startup
- JSI direct calls — synchronous when needed, no JSON serialization
- Strongly typed via Codegen specs

**3. Codegen (Build Tool)**
- Reads TypeScript/Flow specs at build time
- Generates C++ JSI bindings, native stubs, and JS types
- Ensures type consistency across JS ↔ C++ ↔ ObjC/Java layers
- Eliminates manual bridge boilerplate

**Foundation: JSI (JavaScript Interface)**
All three pillars sit on JSI — a C++ API providing direct JS-to-native communication without the async bridge.

```
React JS ──→ Fabric (rendering)
         ──→ TurboModules (native APIs)
         ──→ Codegen (generated bindings)
              ↓
            JSI (C++ layer)
              ↓
         Native Platform (iOS/Android)
```

---

### Q2: How does Fabric differ from the legacy renderer?

**Answer:**

| Aspect | Legacy Renderer | Fabric |
|--------|----------------|--------|
| Layout | Async via bridge | Sync via JSI on JS thread |
| Shadow tree | Managed per-platform | Unified C++ shadow tree |
| React 18 | Limited support | Full concurrent features |
| Update priority | FIFO queue | Priority-based (interactive > deferred) |
| Native components | Manual prop serialization | Codegen-typed props |
| Thread model | JS → Bridge → UI thread | JS → JSI → UI thread (direct) |

**Fabric rendering pipeline:**

1. React renders component tree (JS thread)
2. Fabric creates/updates C++ shadow tree (JS thread, via JSI)
3. Yoga calculates layout synchronously (JS thread)
4. Layout results sent to UI thread for native view updates
5. Only the **diff** crosses to UI thread — not the entire tree

**Key benefit for interviews:** Fabric enables **synchronous measure/layout** calls. In the old architecture, measuring a native component required an async bridge round trip (~16ms). Fabric does this synchronously, enabling faster lists and animations.

**Concurrent rendering:** Fabric supports React 18's `startTransition` — non-urgent updates (search filtering) can be interrupted by urgent updates (button press).

---

### Q3: What are TurboModules and how do they improve over legacy NativeModules?

**Answer:**

**Legacy NativeModules problems:**
- All modules loaded at app startup (slow launch)
- Every method call serialized to JSON and queued
- No compile-time type checking
- No synchronous method support

**TurboModules improvements:**

**1. Lazy loading:**
```typescript
// Only loaded when first called — faster startup
const module = TurboModuleRegistry.getEnforcing<Spec>('MyModule');
```

**2. Synchronous methods:**
```typescript
// TurboModule spec
interface Spec extends TurboModule {
  getConstants(): { apiUrl: string };  // Sync — no Promise
  fetchData(): Promise<Data>;           // Async when needed
}
```

**3. Type-safe Codegen:**
```typescript
// TypeScript spec → Codegen → C++/ObjC/Java stubs
// Compile error if native implementation doesn't match spec
```

**4. Direct JSI calls:**
```
JS: module.getConstants()
  → JSI: direct C++ method call (no serialization)
  → Return value directly (no JSON parse)
```

**Performance impact:**
- Startup: Only load modules actually used (vs all at launch)
- Runtime: Synchronous reads eliminate async overhead
- Memory: Shared C++ objects between JS and native

---

### Q4: Explain Codegen and its role in the New Architecture.

**Answer:**

Codegen is a **build-time code generator** that creates glue code from TypeScript/Flow specifications:

**Input — TypeScript spec:**
```typescript
export interface Spec extends TurboModule {
  getDeviceInfo(): { model: string; os: string };
  setBrightness(level: number): void;
}
```

**Output — Generated files:**

| Platform | Generated File | Purpose |
|----------|---------------|---------|
| C++ | `AppSpecsJSI.h/.cpp` | JSI method bindings |
| iOS | `NativeModuleSpec.h/.mm` | ObjC++ protocol |
| Android | `NativeModuleSpec.java` | Abstract Java class |
| JS | Type definitions | Runtime type checking |

**Configuration in package.json:**
```json
{
  "codegenConfig": {
    "name": "AppSpecs",
    "type": "modules",
    "jsSrcsDir": "specs",
    "android": { "javaPackageName": "com.app.specs" }
  }
}
```

**Two Codegen types:**
- `"type": "modules"` — TurboModule specs
- `"type": "components"` — Fabric native component specs

**Developer workflow:**
1. Write TypeScript spec in `specs/` directory
2. Run `npx react-native codegen` (or automatic during build)
3. Implement generated native abstract class/protocol
4. Register module in native app config

**Interview key point:** Codegen ensures that if you change the spec, the build fails unless native implementations are updated — catching integration bugs at compile time instead of runtime.

---

### Q5: What is Hermes, and why is it the default JS engine?

**Answer:**

**Hermes** is a JavaScript engine built specifically for React Native by Meta:

| Feature | Hermes | JavaScriptCore (JSC) |
|---------|--------|---------------------|
| Compilation | AOT bytecode | JIT (just-in-time) |
| Startup time | Fast (precompiled bytecode) | Slower (JIT warmup) |
| Memory usage | Lower | Higher |
| Bundle format | Bytecode (.hbc) | Source or bytecode |
| Debugging | Hermes debugger + RN DevTools | Safari debugger (iOS) |
| Intl support | Built-in | Platform-dependent |

**Why Hermes is default (RN 0.70+):**

1. **Faster startup** — Bytecode loaded directly, no parse/compile step
2. **Smaller app size** — Bytecode is more compact than source
3. **Predictable performance** — No JIT deoptimization surprises
4. **JSI integration** — Built for New Architecture from the start
5. **Better on Android** — Low-end devices benefit most from lower memory

**Bytecode compilation:**
```bash
# Automatic during release build
hermesc -O -emit-binary -out=index.android.bundle.hbc index.android.bundle
```

**Checking if Hermes is enabled:**
```typescript
const isHermes = () => !!global.HermesInternal;
```

**Trade-off:** Hermes doesn't support `eval()` and has slightly different JS feature support timeline vs V8/JSC. Always test on Hermes during development, not just JSC.

---

### Q6: What are the steps to migrate an existing app to the New Architecture?

**Answer:**

**Phase 1 — Preparation:**
1. Upgrade to React Native 0.76+ (New Architecture default)
2. Audit third-party libraries for compatibility ([reactnative.directory](https://reactnative.directory))
3. Update incompatible libraries to New Architecture versions
4. Enable Hermes if not already enabled

**Phase 2 — Enable New Architecture:**
```properties
# android/gradle.properties
newArchEnabled=true
```
```ruby
# ios/Podfile
ENV['RCT_NEW_ARCH_ENABLED'] = '1'
```

**Phase 3 — Migrate custom native modules:**
1. Create TypeScript spec files in `specs/`
2. Configure Codegen in `package.json`
3. Run Codegen to generate stubs
4. Refactor native implementations to extend generated classes
5. Remove manual `RCT_EXPORT_METHOD` / `@ReactMethod` bridge code

**Phase 4 — Migrate custom native components:**
1. Create Fabric component spec with `codegenNativeComponent`
2. Implement native view managers conforming to generated protocol
3. Register Fabric components

**Phase 5 — Test and validate:**
- Run full test suite on both platforms
- Performance benchmark (startup time, scroll FPS, memory)
- Test all third-party SDK integrations
- Verify deep linking, push notifications, background tasks

**Phase 6 — Interop cleanup:**
- Remove legacy bridge fallbacks
- Remove `NativeModules` imports replaced by TurboModuleRegistry
- Update documentation

**Timeline estimate:** 2-4 weeks for apps with custom native code; 1-3 days for JS-only apps.

---

### Q7: What are the performance benefits of the New Architecture?

**Answer:**

**Measurable improvements:**

| Metric | Legacy | New Architecture | Improvement |
|--------|--------|-----------------|-------------|
| App startup (TTI) | ~2.5s | ~1.5s | ~40% faster |
| Native module call | ~3-5ms (async) | ~0.1ms (sync) | ~30x faster |
| Layout calculation | Async (16ms+) | Sync (<1ms) | ~16x faster |
| Memory at startup | All modules loaded | Lazy loaded | ~20-30% less |
| Scroll FPS (complex lists) | 45-55 FPS | 58-60 FPS | Smoother |

**Why these improvements happen:**

1. **Lazy module loading** — Only load what's needed at startup
2. **No JSON serialization** — Direct memory access via JSI
3. **Synchronous layout** — No bridge round trip for Yoga calculations
4. **Priority rendering** — Touch events processed before data updates
5. **Hermes bytecode** — Faster JS execution from precompiled bytecode
6. **Shared C++ layer** — Less duplication between iOS and Android

**Real-world scenarios:**
- **Complex forms** — Synchronous validation without bridge delay
- **Large lists** — Faster cell measurement and layout
- **Animations** — Smoother 60fps with Reanimated 3 + Fabric
- **App startup** — Noticeably faster cold start, especially on Android

**Caveat:** Benefits depend on app complexity. JS-only apps see moderate gains; apps with heavy native module usage see the largest improvements.

---

### Q8: What challenges exist with the New Architecture adoption?

**Answer:**

**1. Library ecosystem compatibility:**
Not all libraries support Fabric/TurboModules yet. Check [reactnative.directory](https://reactnative.directory) for compatibility status. Common issues:
- Older native modules crash under New Architecture
- Some libraries need specific New Architecture versions
- Community modules may be abandoned

**2. Custom native code migration:**
Teams with significant native code must rewrite modules to TurboModule specs. This requires:
- C++ knowledge for JSI bindings (Codegen helps)
- Understanding of Codegen workflow
- Testing on both platforms

**3. Debugging maturity:**
- Flipper integration still evolving for New Architecture
- C++ crash debugging requires native debugging skills
- Stack traces span JS → C++ → native layers

**4. Binary size increase:**
C++ runtime and JSI layer add ~2-4MB to app size (partially offset by Hermes bytecode being smaller).

**5. Interop period complexity:**
During migration, apps may run both legacy and new systems simultaneously via the interop layer, making debugging harder.

**6. Team skill requirements:**
Native developers need to understand Codegen, JSI, and C++ in addition to ObjC/Java/Kotlin.

**Mitigation strategies:**
- Enable New Architecture early in development (not pre-production)
- Migrate libraries incrementally
- Use the interop layer for unmigrated modules
- Set a deadline to drop legacy bridge support
- RN 0.76+ makes New Architecture the default — delaying increases migration cost

---

## Best Practices Summary

| Practice | Reason |
|----------|--------|
| Enable New Architecture on RN 0.76+ | Default architecture, legacy being deprecated |
| Use Hermes in all environments | Consistent behavior dev-to-prod |
| Write TurboModule specs with Codegen | Type-safe, auto-generated bindings |
| Check library compatibility before upgrading | Avoid runtime crashes from incompatible modules |
| Benchmark before and after migration | Quantify performance improvements |
| Migrate custom modules incrementally | Reduce risk, maintain app stability |
| Test on low-end Android devices | Biggest performance gains appear here |
| Keep Codegen specs as source of truth | Single definition for JS and native layers |

---

**Navigation:** [← Native Modules & Bridge](native-modules-bridge.md) | [Upgrading React Native →](upgrading-react-native.md)
