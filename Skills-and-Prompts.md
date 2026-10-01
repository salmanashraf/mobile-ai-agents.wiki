# Skills and Prompts

Skills are focused prompt modules that you can use alone or combine with agents. Use a skill when you want to add one capability to a coding session without loading a full specialist agent.

---

## How To Use A Skill

```text
1. Open skills/<platform>/<skill>.md.
2. Copy the skill prompt.
3. Paste it into Claude Code, Cursor, ChatGPT, Copilot, Windsurf, or Codex.
4. Paste code, logs, screenshots, task details, or acceptance criteria.
5. Ask for the specific review, fix, or plan.
```

You can also install skills as commands:

```bash
npx mobile-ai-agents install
```

Then run commands such as:

```text
/security-audit
/mobile-mcp-qa
/flutter-review
/memory-leak-investigation
```

---

## Android Skills

| Skill | File | Use When |
|---|---|---|
| `/anr-investigation` | `skills/android/anr-investigation.md` | Analyze Android ANRs, thread dumps, Play Console clusters |
| `/android-tdd` | `skills/android/android-tdd.md` | Write Android unit/UI tests with a red-green-refactor loop |
| `/code-review` | `skills/android/code-review.md` | Review Kotlin/Compose for coroutines, architecture, DI, lifecycle |
| `/compose-migration` | `skills/android/compose-migration.md` | Migrate Android XML/View UI to Jetpack Compose |
| `/compose-review` | `skills/android/compose-review.md` | Audit Compose recomposition, state, effects, list keys |
| `/kotlin-modernize` | `skills/android/kotlin-modernize.md` | Modernize older Kotlin to safer idioms |
| `/memory-leak-investigation` | `skills/android/memory-leak-investigation.md` | Trace LeakCanary strong references and lifecycle ownership |
| `/proguard-rules` | `skills/android/proguard-rules.md` | Generate or review R8/ProGuard keep rules |

---

## iOS Skills

| Skill | File | Use When |
|---|---|---|
| `/data-persistence` | `skills/ios/data-persistence.md` | Choose/review UserDefaults, Keychain, Core Data, SwiftData, file storage |
| `/ios-tdd` | `skills/ios/ios-tdd.md` | Write Swift/XCTest or Swift Testing tests |
| `/networking` | `skills/ios/networking.md` | Review URLSession, async/await, retries, TLS, error handling |
| `/ios-performance` | `skills/ios/performance.md` | Find main-thread, Core Data, image, and rendering performance issues |
| `/swift-concurrency` | `skills/ios/swift-concurrency.md` | Migrate callbacks to async/await and review actor isolation |
| `/swift-review` | `skills/ios/swift-review.md` | Review Swift for ARC, retain cycles, force unwraps, testability |
| `/swiftui-review` | `skills/ios/swiftui-review.md` | Review SwiftUI view structure, lifecycle, and rendering |
| `/swiftui-state` | `skills/ios/swiftui-state.md` | Choose `@State`, `@StateObject`, `@ObservedObject`, `@EnvironmentObject` |
| `/unit-testing` | `skills/ios/unit-testing.md` | Improve iOS unit test design and dependency seams |
| `/xcode-warnings` | `skills/ios/xcode-warnings.md` | Explain and fix Xcode warnings |

---

## Flutter Skills

| Skill | File | Use When |
|---|---|---|
| `/dart-modernize` | `skills/flutter/dart-modernize.md` | Upgrade older Dart to Dart 3/null-safety idioms |
| `/flutter-review` | `skills/flutter/flutter-review.md` | Review widgets, state, rebuilds, accessibility, architecture |
| `/flutter-tdd` | `skills/flutter/flutter-tdd.md` | Write widget/unit/BLoC tests |
| `/widget-extract` | `skills/flutter/widget-extract.md` | Split oversized widgets into smaller testable components |
| `/widget-gen` | `skills/flutter/widget-gen.md` | Generate a Flutter widget from plain English |

---

## React Native Skills

| Skill | File | Use When |
|---|---|---|
| `/bridge-audit` | `skills/react-native/bridge-audit.md` | Find expensive bridge calls and synchronous native bottlenecks |
| `/expo-optimize` | `skills/react-native/expo-optimize.md` | Review Expo config, OTA, bundle, permissions, release setup |
| `/new-arch-migrate` | `skills/react-native/new-arch-migrate.md` | Plan React Native New Architecture migration |
| `/rn-performance` | `skills/react-native/performance.md` | Optimize `useMemo`, `useCallback`, FlatList, animation thread |
| `/rn-review` | `skills/react-native/rn-review.md` | Review React Native components and architecture |
| `/rn-tdd` | `skills/react-native/rn-tdd.md` | Write Jest and React Native Testing Library tests |

---

## Gaming Skills

| Skill | File | Use When |
|---|---|---|
| `/blueprint-to-cpp` | `skills/gaming/blueprint-to-cpp.md` | Convert Unreal Blueprint logic to C++ |
| `/game-perf` | `skills/gaming/game-perf.md` | Review mobile game frame budget, draw calls, allocations |
| `/shader-gen` | `skills/gaming/shader-gen.md` | Generate shader code from a visual description |
| `/unity-tdd` | `skills/gaming/unity-tdd.md` | Write Unity EditMode/PlayMode tests |
| `/shader-review` | `skills/unity/shader-review.md` | Review Unity shaders for mobile budget and render pipeline correctness |

---

## Cross-Platform Skills

| Skill | File | Use When |
|---|---|---|
| `/accessibility-audit` | `skills/cross-platform/accessibility-audit.md` | Audit UI accessibility across mobile platforms |
| `/api-versioning` | `skills/cross-platform/api-versioning.md` | Plan API versioning and deprecation for mobile clients |
| `/clean-code-audit` | `skills/cross-platform/clean-code-audit.md` | Audit architecture boundaries, model separation, maintainability |
| `/crash-triage` | `skills/cross-platform/crash-triage.md` | Quickly classify crash type, origin, root cause, fix, test |
| `/deeplink-debug` | `skills/cross-platform/deeplink-debug.md` | Debug Android/iOS deep links and app links |
| `/feature-slice` | `skills/cross-platform/feature-slice.md` | Break an epic into shippable mobile tasks |
| `/grill-mobile` | `skills/cross-platform/grill-mobile.md` | Ask product/technical questions before coding |
| `/mobile-app-design` | `skills/cross-platform/mobile-app-design.md` | Create, redesign, or fully reskin mobile app screens and flows |
| `/mobile-mcp-qa` | `skills/cross-platform/mobile-mcp-qa.md` | Run device/emulator/simulator QA with Mobile MCP; prepare Android with [[Android Device QA Setup]] |
| `/mobile-memory-graph` | `skills/cross-platform/mobile-memory-graph.md` | Build a mobile knowledge graph from project files |
| `/mobile-memory-search` | `skills/cross-platform/mobile-memory-search.md` | Search local Mobile AI Agents memory |
| `/mobile-memory-save` | `skills/cross-platform/mobile-memory-save.md` | Save session decisions, findings, progress, and next action |
| `/perf-audit` | `skills/cross-platform/perf-audit.md` | Diagnose slow screens, startup, jank, battery, size |
| `/prd-verification` | `skills/cross-platform/prd-verification.md` | Verify implementation against PRD/design/tasks/evidence |
| `/release-prep` | `skills/cross-platform/release-prep.md` | Run release checklist from freeze to store |
| `/security-audit` | `skills/cross-platform/security-audit.md` | Full mobile app security audit for release readiness |
| `/store-listing` | `skills/cross-platform/store-listing.md` | Write ASO App Store / Play Store listing copy |
| `/crash-analysis` | `skills/shared/crash-analysis.md` | Shared crash analysis prompt for Android/iOS |
| `/security-scan` | `skills/shared/security-scan.md` | Quick OWASP Mobile Top 10 security scan |

---

## Skill Combinations

| Goal | Combine |
|---|---|
| Release readiness | `/security-audit` + `/perf-audit` + `/release-prep` |
| Device evidence | `/mobile-mcp-qa` + `device-proof-report` + `/mobile-memory-save` |
| Crash fix | `/crash-triage` + platform TDD skill + platform reviewer |
| Android ANR | `/anr-investigation` + `/perf-audit` + `/android-tdd` |
| Memory leak | `/memory-leak-investigation` + `/android-tdd` |
| PRD completion | `/prd-verification` + `/mobile-mcp-qa` |
| Mobile UI reskin | `/grill-mobile` + `/mobile-app-design` + `/prd-verification` + `/mobile-mcp-qa` |

---

## Prompts

Prompts are one-shot helpers in `prompts/<platform>/`. Use them when you want a quick result without loading a full agent.

Examples:

- Android unit test generation
- Gradle dependency audit
- Compose layout generation
- Flutter golden test
- Flutter widget from design
- React Native navigation setup
- iOS Swift concurrency explainer
- Game balance table
- Shader from reference

[[Home]] · [[Agents]] · [[Workflows]]
