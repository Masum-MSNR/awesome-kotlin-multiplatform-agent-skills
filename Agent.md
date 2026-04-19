# AGENTS Guidelines for This Repository

This repository contains a Kotlin Multiplatform (KMP) project. When working on the project interactively with an AI coding agent, please follow the guidelines below to ensure architectural consistency, maximum performance across every target, and a smooth development experience.

## 1. Project Specifications
- **Kotlin:** 2.0+ (K2 compiler enabled by default)
- **Gradle:** 8.7+ with the **Kotlin DSL** (`build.gradle.kts`) and **version catalogs** (`libs.versions.toml`)
- **KMP plugin:** `org.jetbrains.kotlin.multiplatform` (the modern replacement for `kotlin-multiplatform-mobile`)
- **Targets:**
  - `androidTarget()`
  - `iosArm64()`, `iosSimulatorArm64()`, `iosX64()`
  - `jvm()` (desktop / backend)
  - `js(IR) { browser(); nodejs() }`
  - `wasmJs { browser() }` (optional, experimental)
  - `macosArm64()` / `macosX64()` (optional, desktop)
- **Minimum platforms:** iOS 14+, Android SDK 24+, JVM 17, modern evergreen browsers.

## 2. Architecture & Design Patterns
We follow a layered Clean Architecture split across KMP source sets:
- **`commonMain` (pure Kotlin):** domain entities, use cases, repository *interfaces*, shared data implementations (Ktor, SQLDelight, kotlinx.serialization). No platform imports.
- **`androidMain` / `iosMain` / `jvmMain`:** thin platform adapters. `actual` declarations for `expect` APIs (drivers, storage locations, system services). Keep as small as possible.
- **Presentation:** either **Compose Multiplatform** in `commonMain` for shared UI, or per-platform UI (Jetpack Compose / SwiftUI) with shared presenters/view-models in `commonMain`.
- **Dependency Injection:** **Koin** (runtime) *or* **kotlin-inject** (compile-time). Declare modules in `commonMain` and wire platform `actual`s in `androidMain`/`iosMain`.

## 3. Shared Libraries
- **Networking:** [Ktor client](https://ktor.io) (multiplatform) with platform engines: `OkHttp` (Android/JVM), `Darwin` (iOS/macOS), `Js` (browser).
- **Persistence:** [SQLDelight](https://sqldelight.github.io/sqldelight/) with the `coroutines-extensions` module. Drivers: `AndroidSqliteDriver`, `NativeSqliteDriver`, `JdbcSqliteDriver`.
- **Serialization:** [`kotlinx.serialization`](https://github.com/Kotlin/kotlinx.serialization) (JSON primarily, CBOR/ProtoBuf where it pays).
- **Date/Time:** [`kotlinx.datetime`](https://github.com/Kotlin/kotlinx-datetime) only — never `java.time` in `commonMain`.
- **Concurrency:** [`kotlinx.coroutines`](https://github.com/Kotlin/kotlinx.coroutines) with `Flow`/`StateFlow`/`SharedFlow`.
- **Logging:** [Kermit](https://github.com/touchlab/Kermit) or Napier.

## 4. Concurrency
- Prefer structured concurrency via `CoroutineScope` tied to lifecycle owners (Android `viewModelScope`, iOS-side manual `CoroutineScope` cancelled on deinit).
- `Dispatchers.IO` **does** exist on Kotlin/Native since coroutines 1.7 — use it for blocking I/O; use `Dispatchers.Default` for CPU work.
- The **new Kotlin/Native memory model** is the default (since Kotlin 1.9); the old freezing model is gone. Shared mutable state across threads is allowed, but still prefer immutable data + `Flow`.
- Expose `StateFlow`/`SharedFlow` from shared modules; on iOS, adapt with **SKIE** (`Flow<T>` → Swift `AsyncSequence`) or a hand-written adapter.

## 5. iOS Interop
- Package the shared module as an **XCFramework** (for SPM or manual drop-in) or via the **CocoaPods** Gradle plugin for legacy pipelines.
- Keep the **exported API surface small** — it directly affects framework size and Swift ergonomics. Only export what `iosApp` needs.
- Use [SKIE](https://skie.touchlab.co/) to get sealed classes, suspend functions, and `Flow` as first-class Swift types. Without SKIE, add hand-written `FlowWrapper`/`Cancellable` adapters.

## 6. Testing Philosophy
- **Common tests:** `kotlin.test` in `commonTest` — runs on every target by default.
- **Coroutines/Flow:** `kotlinx-coroutines-test` + [Turbine](https://github.com/cashapp/turbine) for `Flow` assertions.
- **HTTP:** Ktor `MockEngine` in `commonTest` for deterministic network tests.
- **Database:** in-memory SQLDelight driver per platform, or a shared `commonTest` harness using `JdbcSqliteDriver`.
- **Platform tests:** `androidUnitTest`, `iosTest`, `jvmTest` for things that must actually run on-device/VM (time zones, file paths, secure storage).

## 7. External Documentation
- When unsure of a KMP API, consult the official [Kotlin Multiplatform docs](https://kotlinlang.org/docs/multiplatform.html) and the [Compose Multiplatform docs](https://www.jetbrains.com/help/kotlin-multiplatform-dev/). For libraries, check the project's GitHub releases / Maven Central for current stable versions.

## 8. Useful Agent Skills Recap

| Skill Folder              | Purpose                                                    |
| ------------------------- | ---------------------------------------------------------- |
| `architecture/`           | Project structure, shared modules, `expect`/`actual`.      |
| `ui/`                     | Compose Multiplatform, navigation, resources, a11y, i18n.  |
| `migration/`              | Android → KMP, iOS Swift → KMP.                            |
| `performance/`            | Coroutines on iOS, binary size, cold start.                |
| `data_and_networking/`    | Ktor, SQLDelight, offline sync, serialization.             |
| `testing_and_automation/` | `commonTest`, Turbine, Ktor `MockEngine`, Compose tests.   |
| `build_and_tooling/`      | Kotlin DSL Gradle, XCFramework, CI matrices, publishing.   |

---

Following these practices ensures that the agent-assisted development workflow stays reliable and consistent across every Kotlin Multiplatform target. When in doubt, always refer to the specific agent skills provided in `.github/skills/` for deeper task-specific context.

*Note to developers: Update this file whenever the project makes architectural shifts (new target, DI change, navigation library swap) to ensure AI agents stay aligned with your conventions.*
