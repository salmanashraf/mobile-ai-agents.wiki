# Agents

Agents are full specialist instructions with a purpose, input format, output format, and worked examples. Use an agent when you want structured, repeatable output rather than a quick one-off answer.

---

## How To Use An Agent

1. Choose the agent that matches the job.
2. Open `agents/<platform>/<agent>/agent.md`.
3. Copy the system prompt or invoke the installed slash/agent command in your AI tool.
4. Provide the required input fields and paste full source/log context.
5. Review the deterministic output and apply the recommended fix or generated code.

Example:

```text
Use the agent at agents/android/memory-leak-analyzer/agent.md.

PLATFORM: Android
LEAK_TRACE:
<paste LeakCanary trace>
RELATED_CODE:
<paste Fragment/ViewModel/Adapter code>
```

---

## Android Agents

| Agent | Path | Use When | What It Produces |
|---|---|---|---|
| ANR Investigation | `agents/android/anr-investigation/agent.md` | Play Console ANRs, traces, thread dumps, startup freezes | Root cause, blocking chain, fix, verification |
| Android Crash Analyzer | `agents/android/android-crash-analyzer/agent.md` | Android logcat, Crashlytics, exceptions, ANRs, LeakCanary input | 9-section crash report with corrected code |
| AXIOM | `agents/android/axiom/agent.md` | Senior Android architecture review | Severity-ranked Clean Architecture, lifecycle, coroutine, DI findings |
| Code Reviewer | `agents/android/code-reviewer/agent.md` | Kotlin/Compose file review | CRITICAL/WARNING/INFO findings and fixes |
| Compose Navigation | `agents/android/compose-navigation/agent.md` | Type-safe routes, nested graphs, deep links, bottom nav | Route model, graph code, back-stack rules, tests |
| Compose Screen Builder | `agents/android/compose-screen-builder/agent.md` | Generate a Compose screen from plain English | UiState, ViewModel, screen Composable, NavHost snippet |
| Compose UI Reviewer | `agents/android/compose-ui-reviewer/agent.md` | Recomposition, state, `remember`, LazyColumn keys | Compose-specific performance and correctness review |
| Crash Analyzer Android | `agents/android/crash-analyzer/agent.md` | Android crash logs and related code | Root cause, corrected Kotlin, prevention checklist |
| Memory Leak Analyzer | `agents/android/memory-leak-analyzer/agent.md` | LeakCanary traces, retained fragments/views/adapters | Strong-reference path, first bad owner, lifecycle fix |

---

## iOS Agents

| Agent | Path | Use When | What It Produces |
|---|---|---|---|
| Crash Analyzer iOS | `agents/ios/crash-analyzer/agent.md` | Symbolicated `.crash` files, watchdogs, EXC_BAD_ACCESS | Crash summary, root cause, fix, tests |
| Swift Reviewer | `agents/ios/swift-reviewer/agent.md` | Swift/SwiftUI code review | ARC, concurrency, state, force unwrap, testability findings |
| SWIFT | `agents/ios/swift/agent.md` | Broader iOS review and implementation guidance | Swift 5.9+/SwiftUI recommendations and fixes |

---

## Flutter Agents

| Agent | Path | Use When | What It Produces |
|---|---|---|---|
| BLoC Feature Builder | `agents/flutter/bloc-feature-builder/agent.md` | Build a complete Flutter feature layer | Entity, repository, data source, Cubit/BLoC, page, tests |
| DART | `agents/flutter/dart/agent.md` | Flutter/Dart review and implementation | Idiomatic Dart, widget, state, and architecture guidance |
| Widget Generator | `agents/flutter/widget-generator/agent.md` | Generate a Dart widget from description | Production widget with theming, accessibility, preview guidance |

---

## React Native Agents

| Agent | Path | Use When | What It Produces |
|---|---|---|---|
| BRIDGE | `agents/react-native/bridge/agent.md` | React Native architecture and bridge review | New Architecture, JSI/Fabric, hot-path findings |
| Performance Optimizer | `agents/react-native/performance-optimizer/agent.md` | Re-render bottlenecks, FlatList issues, bridge overhead | Ranked fixes with refactored TypeScript |

---

## Gaming Agents

| Agent | Path | Use When | What It Produces |
|---|---|---|---|
| FORGE | `agents/gaming/forge/agent.md` | Unity/game systems review | Frame-budget, Update, allocation, architecture findings |
| UNREAL | `agents/gaming/unreal/agent.md` | Unreal logic and Blueprint guidance | Blueprint/C++ recommendations |
| Shader Generator | `agents/unity/shader-generator/agent.md` | Generate mobile-aware Unity shaders | Complete ShaderLab/HLSL shader and material setup |
| Blueprint Advisor | `agents/unreal/blueprint-advisor/agent.md` | Blueprint performance and C++ migration | Tick audit, migration candidates, generated C++ |

---

## Cross-Platform Agents

| Agent | Path | Use When | What It Produces |
|---|---|---|---|
| Accessibility Auditor | `agents/cross-platform/accessibility-auditor/agent.md` | Accessibility review across mobile UI stacks | WCAG/mobile findings, assistive-tech fixes |
| APPFORGE | `agents/cross-platform/appforge/agent.md` | Rough app idea to product plan | PRD, design plan, tasks, QA and launch prep |
| CI/CD Generator | `agents/cross-platform/ci-cd-generator/agent.md` | GitHub Actions, Bitrise, Fastlane setup | Pipeline config, secrets list, validation steps |
| CRASHER | `agents/cross-platform/crasher/agent.md` | Cross-platform crash triage | Root cause, concrete fix, regression test |
| FIGMA | `agents/cross-platform/figma/agent.md` | Turn Figma specs into mobile UI code | Compose/SwiftUI/Flutter/RN implementation plan/code |
| LAUNCHPAD | `agents/cross-platform/launchpad/agent.md` | Store growth, ASO, screenshot planning | App Store/Play Store copy and screenshot brief |
| [MOBILE-HARNESS](Mobile-Harness) | `agents/cross-platform/mobile-harness/agent.md` | Guided idea/stack selection through implementation, verification, device proof, and memory | End-to-end report with evidence gates |
| MOBILE MEMORY | `agents/cross-platform/mobile-memory/agent.md` | Preserve project context across sessions | Mobile knowledge graph, decisions, next action |
| PERF | `agents/cross-platform/perf/agent.md` | Slow startup, screen jank, battery/network/size issues | Performance diagnosis and measurement plan |
| PIPELINE | `agents/cross-platform/pipeline/agent.md` | CI/CD and release automation | Build/test/signing pipeline guidance |
| Release Notes Generator | `agents/cross-platform/release-notes-generator/agent.md` | Convert git commits into user-facing notes | Store copy, changelog, QA regression notes |
| SCRIBE | `agents/cross-platform/scribe/agent.md` | Human-readable release communication | User-focused release notes and summaries |
| Security Scanner | `agents/cross-platform/security-scanner/agent.md` | OWASP Mobile Top 10 code/config scan | Exploit scenarios, fixes, severity ranking |
| SENTINEL | `agents/cross-platform/sentinel/agent.md` | Security audit and release readiness | Security findings, risk decision, verification |
| Store Listing Writer | `agents/cross-platform/store-listing-writer/agent.md` | App Store / Play Store listing copy | ASO title, short/long description, keywords |

---

## Choosing Quickly

| Situation | Agent |
|---|---|
| Crash, ANR, exception | `CRASHER`, `android-crash-analyzer`, `crash-analyzer-ios`, `anr-investigation` |
| Android architecture | `AXIOM`, `code-reviewer`, `compose-ui-reviewer` |
| Memory leak | `memory-leak-analyzer` |
| New app or feature planning | `APPFORGE`, `MOBILE-HARNESS` |
| Security | `SENTINEL`, `security-scanner` |
| Performance | `PERF`, `performance-optimizer`, `FORGE` |
| Release and growth | `PIPELINE`, `SCRIBE`, `LAUNCHPAD`, `store-listing-writer` |

[[Home]] · [[Skills and Prompts]] · [[Workflows]]
