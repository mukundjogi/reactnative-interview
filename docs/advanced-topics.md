# Advanced Topics in React Native

## Table of Contents

- [Enterprise React Native Landscape](#enterprise-react-native-landscape)
- [Monorepos with Nx and Turborepo](#monorepos-with-nx-and-turborepo)
- [Brownfield Integration](#brownfield-integration)
- [CI/CD with Fastlane and EAS](#cicd-with-fastlane-and-eas)
- [Expo vs Bare React Native Decision Framework](#expo-vs-bare-react-native-decision-framework)
- [Micro-Frontends in Mobile](#micro-frontends-in-mobile)
- [New Architecture Adoption Strategy](#new-architecture-adoption-strategy)
- [Team Scaling and Module Boundaries](#team-scaling-and-module-boundaries)
- [Interview Questions & Answers](#interview-questions--answers)
- [Navigation](#navigation)

---

## Enterprise React Native Landscape

Large organizations adopt React Native for:
- **Code sharing** across iOS and Android (and optionally web)
- **Faster iteration** compared to dual native teams
- **Shared business logic** with React web apps

Enterprise challenges differ from startup MVPs:

| Challenge | Enterprise Need |
|-----------|-----------------|
| Multiple apps sharing code | Monorepos |
| Existing native apps | Brownfield integration |
| Compliance & release gates | CI/CD pipelines |
| Team autonomy | Feature modules / micro-frontends |
| Long-term maintenance | Architecture standards, ADRs |

---

## Monorepos with Nx and Turborepo

Monorepos colocate multiple apps and shared packages in one repository with unified tooling.

```
my-org/
├── apps/
│   ├── consumer-app/          # React Native app
│   ├── merchant-app/          # Second RN app
│   └── marketing-web/         # React web
├── packages/
│   ├── ui/                    # Shared component library
│   ├── api-client/            # Shared API layer
│   ├── utils/                 # Shared utilities
│   └── config-eslint/         # Shared lint config
├── nx.json / turbo.json
└── package.json
```

### Turborepo Setup

```json
// turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "pipeline": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**", ".next/**"]
    },
    "lint": {},
    "test": {
      "dependsOn": ["^build"]
    },
    "typecheck": {
      "dependsOn": ["^build"]
    }
  }
}
```

```json
// package.json (root)
{
  "workspaces": ["apps/*", "packages/*"],
  "scripts": {
    "build": "turbo run build",
    "test": "turbo run test",
    "lint": "turbo run lint",
    "dev:consumer": "turbo run start --filter=consumer-app"
  },
  "devDependencies": {
    "turbo": "^2.0.0"
  }
}
```

### Nx for React Native

```bash
npx create-nx-workspace@latest myorg --preset=react-native
nx generate @nx/react-native:app shop-app
nx generate @nx/react-native:library shared-ui
```

```json
// nx.json excerpt
{
  "targetDefaults": {
    "build": { "cache": true },
    "test": { "cache": true }
  },
  "namedInputs": {
    "production": ["default", "!{projectRoot}/**/*.test.ts"]
  }
}
```

### Sharing Code Between RN Apps

```typescript
// packages/api-client/src/products.ts
export interface Product {
  id: string;
  name: string;
  price: number;
}

export async function fetchProducts(baseUrl: string): Promise<Product[]> {
  const response = await fetch(`${baseUrl}/products`);
  if (!response.ok) throw new Error('Failed to fetch');
  return response.json();
}
```

```typescript
// apps/consumer-app/src/screens/ProductScreen.tsx
import { fetchProducts } from '@myorg/api-client';

export function ProductScreen() {
  // Uses shared package — single source of truth
}
```

### Metro Configuration for Monorepos

```javascript
// apps/consumer-app/metro.config.js
const path = require('path');
const { getDefaultConfig } = require('@react-native/metro-config');

const projectRoot = __dirname;
const monorepoRoot = path.resolve(projectRoot, '../..');

const config = getDefaultConfig(projectRoot);

config.watchFolders = [monorepoRoot];
config.resolver.nodeModulesPaths = [
  path.resolve(projectRoot, 'node_modules'),
  path.resolve(monorepoRoot, 'node_modules'),
];
config.resolver.disableHierarchicalLookup = true;

module.exports = config;
```

### Nx vs Turborepo

| Feature | Nx | Turborepo |
|---------|-----|-----------|
| Caching | Local + distributed (Nx Cloud) | Local + Vercel remote cache |
| Code generation | Rich generators | Minimal (bring your own) |
| Dependency graph | Built-in visualization | Pipeline-based |
| Learning curve | Steeper | Gentler |
| Best for | Large orgs, multi-platform | JS/TS monorepos, incremental adoption |

---

## Brownfield Integration

Brownfield integration embeds React Native into existing native iOS (Swift/ObjC) or Android (Kotlin/Java) apps rather than greenfield RN-only apps.

### Integration Approaches

| Approach | Description | Use Case |
|----------|-------------|----------|
| **Single RN screen** | Native app hosts one RN root view | Add one feature (chat, settings) |
| **RN as primary** | Native shell with RN navigation | Gradual migration |
| **Multiple RN instances** | Separate RN roots per feature | Independent feature teams |
| **Full migration** | Replace native screens incrementally | Long-term strategy |

### iOS — Embed RN in UIViewController

```swift
// ChatViewController.swift
import UIKit
import React

class ChatViewController: UIViewController {
  var bridge: RCTBridge!
  var rootView: RCTRootView!

  override func viewDidLoad() {
    super.viewDidLoad()

    guard let jsCodeLocation = RCTBundleURLProvider.sharedSettings()
      .jsBundleURL(forBundleRoot: "index") else { return }

    bridge = RCTBridge(bundleURL: jsCodeLocation, moduleProvider: nil, launchOptions: nil)
    rootView = RCTRootView(bridge: bridge, moduleName: "ChatScreen", initialProperties: [
      "userId": UserSession.shared.id
    ])

    rootView.frame = view.bounds
    rootView.autoresizingMask = [.flexibleWidth, .flexibleHeight]
    view.addSubview(rootView)
  }
}
```

### Android — Embed RN in Activity/Fragment

```kotlin
// ChatActivity.kt
class ChatActivity : AppCompatActivity(), DefaultReactNativeHost {
  private lateinit var reactRootView: ReactRootView
  private lateinit var reactInstanceManager: ReactInstanceManager

  override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)

    reactRootView = ReactRootView(this)
    reactInstanceManager = ReactInstanceManager.builder()
      .setApplication(application)
      .setCurrentActivity(this)
      .setBundleAssetName("index.android.bundle")
      .setJSMainModulePath("index")
      .addPackages(PackageList(this).packages)
      .setUseDeveloperSupport(BuildConfig.DEBUG)
      .build()

    val props = Bundle().apply { putString("userId", UserSession.id) }
    reactRootView.startReactApplication(reactInstanceManager, "ChatScreen", props)
    setContentView(reactRootView)
  }

  override fun onDestroy() {
    reactRootView.unmountReactApplication()
    reactInstanceManager.onHostDestroy(this)
    super.onDestroy()
  }
}
```

### Brownfield Challenges

1. **Bundle loading** — Dev server vs embedded bundle in production
2. **Navigation** — Coordinating native and RN navigation stacks
3. **Shared state** — Passing auth tokens via initial props or native modules
4. **Multiple RN versions** — Avoid; use single RN version per app
5. **Memory** — Each RN instance loads full runtime; prefer single root when possible

### React Native Brownfield Helper Libraries

- **`react-native-brownfield`** — Simplifies embedding APIs
- **Expo Dev Client** — Custom dev builds for brownfield Expo modules

---

## CI/CD with Fastlane and EAS

### GitHub Actions + Fastlane Pipeline

```yaml
# .github/workflows/release.yml
name: Release

on:
  push:
    tags: ['v*']

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm test -- --coverage

  ios-release:
    needs: test
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: cd ios && pod install
      - name: Fastlane iOS
        run: cd ios && fastlane release
        env:
          MATCH_PASSWORD: ${{ secrets.MATCH_PASSWORD }}
          APP_STORE_CONNECT_API_KEY: ${{ secrets.ASC_API_KEY }}

  android-release:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - run: npm ci
      - name: Fastlane Android
        run: cd android && fastlane internal
        env:
          PLAY_STORE_JSON_KEY: ${{ secrets.PLAY_STORE_JSON_KEY }}
```

### EAS Build + EAS Submit (Expo)

```json
// eas.json
{
  "cli": { "version": ">= 12.0.0" },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal",
      "ios": { "simulator": false }
    },
    "production": {
      "autoIncrement": true
    }
  },
  "submit": {
    "production": {
      "ios": { "appleId": "dev@company.com", "ascAppId": "123456789" },
      "android": { "track": "internal" }
    }
  }
}
```

```bash
# CI commands
eas build --platform all --profile production --non-interactive
eas submit --platform ios --latest
eas update --branch production --message "Hotfix"
```

### CI/CD Best Practices

| Practice | Benefit |
|----------|---------|
| Cache node_modules and Pods | Faster builds |
| Separate lanes per track | internal → beta → production |
| Automate version bumping | Consistency, no human error |
| Artifact signing in CI | Reproducible releases |
| E2E tests before store upload | Catch regressions |
| Slack/Teams notifications | Team visibility |

---

## Expo vs Bare React Native Decision Framework

| Factor | Expo | Bare RN |
|--------|------|---------|
| **Setup speed** | Fastest (minutes) | Slower (Xcode, Android Studio) |
| **Native modules** | Config plugins + dev client | Direct native code access |
| **OTA updates** | EAS Update built-in | CodePush or custom |
| **Build service** | EAS Build (cloud) | Self-hosted CI |
| **Team skill required** | Lower native knowledge | iOS/Android expertise needed |
| **Customization** | High with config plugins | Unlimited |
| **Enterprise adoption** | Growing (SDK 50+) | Traditional default |

### Decision Tree

```
Need custom native module without community support?
├── Yes → Bare RN (or Expo with custom dev client + config plugin)
└── No
    ├── Team lacks native mobile engineers?
    │   └── Expo (managed or prebuild)
    └── Existing native app to integrate?
        ├── Yes → Bare RN brownfield
        └── No → Expo for speed; bare for max control
```

### Expo Prebuild (Best of Both Worlds)

```bash
npx expo prebuild
# Generates ios/ and android/ folders
# Still use Expo modules and EAS
# Can eject native code when needed
```

Use **Expo** when:
- Startup/MVP with standard native needs
- Team is JS-focused
- Want integrated OTA, builds, and updates
- Using supported Expo modules

Use **Bare RN** when:
- Heavy custom native code (proprietary SDKs)
- Brownfield integration into existing apps
- Strict native build requirements
- Full control over native project structure

---

## Micro-Frontends in Mobile

Micro-frontends decompose a mobile app into independently deployable feature modules owned by separate teams.

### Mobile Micro-Frontend Patterns

```
┌─────────────────────────────────────────────┐
│              App Shell (Host)                │
│  ┌─────────┐ ┌─────────┐ ┌─────────────┐   │
│  │ Auth MF │ │ Shop MF │ │ Profile MF  │   │
│  └─────────┘ └─────────┘ └─────────────┘   │
└─────────────────────────────────────────────┘
```

### Implementation Approaches

**1. Feature modules in monorepo (most common)**

```
features/checkout/  — Team A owns
features/catalog/   — Team B owns
features/account/   — Team C owns
```

Each feature exports a navigation stack; app shell composes them.

```typescript
// app/navigation/RootNavigator.tsx
import { AuthNavigator } from '@features/auth';
import { ShopNavigator } from '@features/shop';
import { AccountNavigator } from '@features/account';

export function RootNavigator() {
  return (
    <Stack.Navigator>
      <Stack.Screen name="Auth" component={AuthNavigator} />
      <Stack.Screen name="Shop" component={ShopNavigator} />
      <Stack.Screen name="Account" component={AccountNavigator} />
    </Stack.Navigator>
  );
}
```

**2. Dynamic module loading (advanced)**

Load feature JS bundles at runtime from CDN — similar to web module federation but challenging on mobile due to:
- No native dynamic import of arbitrary bundles in standard RN
- App Store review concerns
- Shared dependency deduplication

**3. Multiple RN instances (brownfield)**

Each team ships a mini-app embedded in native shell — true independent deployment but high memory cost.

### Module Boundary Rules

```typescript
// features/shop/index.ts — Public API only
export { ShopNavigator } from './navigation/ShopNavigator';
export { useCart } from './hooks/useCart';
// Do NOT export internal components
```

- Features communicate via **shared events**, **navigation**, or **shared state store**
- No direct imports between feature internals
- Shared UI in `packages/ui`
- Contract tests between modules

### RePack (Webpack Module Federation for RN)

```javascript
// webpack.config.mjs (RePack)
import { FederatedModulePlugin } from '@callstack/repack';
// Enables runtime module federation — advanced, used by large orgs
```

RePack enables true runtime micro-frontend loading but adds significant complexity. Most teams use **monorepo feature modules** with unified release instead.

---

## New Architecture Adoption Strategy

```markdown
## Migration Phases

### Phase 1: Enable flags (RN 0.73+)
- Set newArchEnabled=true (Android) and RCT_NEW_ARCH_ENABLED=1 (iOS)
- Verify third-party libraries compatibility

### Phase 2: Audit dependencies
- Check reactnative.directory for New Architecture support
- Replace or patch incompatible libraries

### Phase 3: Migrate custom native modules
- Convert Bridge modules to TurboModules
- Convert ViewManagers to Fabric components

### Phase 4: Performance validation
- Benchmark startup, list scroll, memory
- Profile with Flipper and native tools
```

---

## Team Scaling and Module Boundaries

| Team Size | Recommended Structure |
|-----------|----------------------|
| 1-3 devs | Feature folders, shared hooks |
| 4-10 devs | Monorepo with feature packages |
| 10+ devs | Feature teams + platform team + design system |
| Multi-app | Monorepo with shared packages + app shells |

**Platform team responsibilities:**
- RN version upgrades
- Shared navigation, auth, analytics
- CI/CD pipelines
- Design system (`packages/ui`)
- Architecture decision records (ADRs)

---

## Interview Questions & Answers

### Q1: When would you choose a monorepo for React Native, and Nx vs Turborepo?

**Answer:**

Choose a **monorepo** when:
- Multiple RN apps share significant code (UI, API client, utils)
- Web and mobile share business logic
- You want atomic changes across apps and packages
- Unified CI/CD and dependency management

**Turborepo** — Best for teams wanting fast incremental adoption, simple pipeline caching, and minimal tooling opinion. Ideal for JS/TS-focused orgs already using npm/yarn workspaces.

**Nx** — Best for larger organizations needing code generators, dependency graph visualization, affected commands, and multi-platform support (RN + web + backend). Higher setup cost but stronger governance.

Both require **Metro monorepo configuration** (`watchFolders`, `nodeModulesPaths`) for React Native apps to resolve shared packages.

---

### Q2: Explain brownfield React Native integration.

**Answer:**

Brownfield integration adds React Native to **existing native apps** rather than creating RN-only apps from scratch.

**Approach:**
1. Add RN dependencies to existing Xcode / Gradle project
2. Create RN bundle entry point for the feature module
3. Embed `RCTRootView` (iOS) or `ReactRootView` (Android) in native screen
4. Pass initial props (auth token, user ID) from native to RN
5. Coordinate navigation between native and RN screens

**Use cases:**
- Large enterprise apps adding one RN-powered feature (chat, checkout)
- Gradual migration from native to RN screen-by-screen
- Acquired startup code integrated into parent app

**Challenges:** Bundle management, memory (multiple RN instances), navigation coordination, and ensuring single RN version across the app.

Libraries like `react-native-brownfield` and Expo Dev Client simplify the integration surface.

---

### Q3: How do you set up CI/CD for a React Native app?

**Answer:**

**Pipeline stages:**
1. **Lint + TypeScript** — Fast feedback on every PR
2. **Unit tests** — Jest with coverage thresholds
3. **Build** — Android debug + iOS simulator build
4. **E2E tests** — Detox/Maestro on release candidate
5. **Deploy** — Fastlane/EAS to TestFlight + Play internal track
6. **OTA** — EAS Update / CodePush after native release validated

**Tools:**
- **GitHub Actions / Bitrise / CircleCI** — CI runners
- **Fastlane** — iOS/Android release automation
- **EAS Build** — Cloud native builds for Expo
- **Fastlane Match** — Certificate management
- **Sentry/Crashlytics** — Post-release monitoring

**Key practices:**
- Cache dependencies aggressively
- Separate workflows for PR checks vs release
- Tag-triggered production releases
- Staged rollout automation
- Secrets in CI vault, never in repo

---

### Q4: How do you decide between Expo and bare React Native?

**Answer:**

**Choose Expo when:**
- Team is primarily JavaScript developers
- Standard native capabilities suffice (camera, notifications, maps via Expo modules)
- Want integrated build (EAS), OTA (EAS Update), and config plugins
- Rapid MVP or startup iteration speed matters
- Using Expo SDK 50+ with New Architecture support

**Choose bare React Native when:**
- Proprietary or unsupported native SDKs required
- Brownfield integration into existing native app
- Full control over native project files needed
- Organization mandates specific native build configurations
- Native engineering team maintains iOS/Android directly

**Hybrid:** Expo Prebuild generates native folders while keeping Expo tooling — good middle ground for teams that may need native code later.

Decision should be revisited at major milestones — starting Expo and prebuilding when native needs emerge is a common successful path.

---

### Q5: What are micro-frontends in mobile and how are they implemented?

**Answer:**

Micro-frontends divide a mobile app into **independently owned feature modules** that teams develop, test, and potentially deploy separately.

**Practical RN implementation (most common):**
- Monorepo with `features/` packages per team
- Each feature exports a navigator and public hooks
- App shell composes feature navigators
- Strict module boundaries — no cross-feature internal imports
- Shared design system in `packages/ui`

**Advanced (rare):**
- RePack module federation for runtime bundle loading
- Multiple RN instances in brownfield native shell
- OTA per module (complex versioning)

Unlike web, true runtime micro-frontend loading is hard in RN due to single bundle model and store review. Most enterprises achieve team autonomy through **monorepo module boundaries** with unified release trains rather than independent deployment per feature.

---

### Q6: How do you configure Metro for a React Native monorepo?

**Answer:**

Metro must resolve packages outside the app directory:

```javascript
const path = require('path');
const { getDefaultConfig } = require('@react-native/metro-config');

const projectRoot = __dirname;
const monorepoRoot = path.resolve(projectRoot, '../..');

const config = getDefaultConfig(projectRoot);

config.watchFolders = [monorepoRoot];
config.resolver.nodeModulesPaths = [
  path.resolve(projectRoot, 'node_modules'),
  path.resolve(monorepoRoot, 'node_modules'),
];
config.resolver.disableHierarchicalLookup = true;

module.exports = config;
```

**Key settings:**
- `watchFolders` — Metro watches shared packages for changes
- `nodeModulesPaths` — Resolves hoisted dependencies from root
- `disableHierarchicalLookup` — Prevents duplicate React copies

**Common issues:**
- "Invalid hook call" from duplicate React — enforce single React version via resolutions
- Symlinked packages not updating — ensure watchFolders includes package paths
- Native modules in shared packages — autolinking from app root

Test hot reload across package boundaries during development.

---

### Q7: What strategies help scale React Native development across multiple teams?

**Answer:**

1. **Monorepo with feature packages** — Clear ownership boundaries
2. **Platform team** — Maintains RN upgrades, CI/CD, design system, shared infra
3. **Architecture Decision Records (ADRs)** — Document patterns (navigation, state, error handling)
4. **Shared design system** — `packages/ui` with Storybook/component catalog
5. **Contract testing** — Features expose typed public APIs; breaking changes caught in CI
6. **Release trains** — Coordinated weekly/biweekly releases vs per-team deploys
7. **RN version upgrade committee** — Evaluate library compatibility before upgrading
8. **Documentation and onboarding** — Standard project templates, lint rules, PR templates
9. **Feature flags** — Decouple deployment from release for safe rollouts
10. **Code ownership (CODEOWNERS)** — GitHub requires feature team approval for their module

Avoid: shared mutable global state across features, circular dependencies, and each team choosing different state management libraries without platform guidance.

---

## Navigation

**Previous:** [Security](security.md)

**Next:** [Live Coding Challenges](live-coding-challenges.md)
