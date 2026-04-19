# Awesome Kotlin Multiplatform Agent Skills

[![Agent Skills](https://img.shields.io/badge/Agent-Skills-blue?style=flat&logo=github)](https://agentskills.io)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.0+-blue?style=flat&logo=kotlin)](https://kotlinlang.org)
[![KMP](https://img.shields.io/badge/Kotlin-Multiplatform-7F52FF?style=flat&logo=kotlin)](https://www.jetbrains.com/kotlin-multiplatform/)
[![Compose Multiplatform](https://img.shields.io/badge/Compose-Multiplatform-4285F4?style=flat&logo=jetpackcompose)](https://www.jetbrains.com/lp/compose-multiplatform/)
[![License: MIT](https://img.shields.io/badge/Code-MIT-green?style=flat)](LICENSE-CODE)
[![License: CC BY 4.0](https://img.shields.io/badge/Docs-CC%20BY%204.0-lightgrey?style=flat)](LICENSE-DOCS)

A collection of **21 agent skills** that give AI coding assistants (GitHub Copilot, Claude, Gemini, Cursor, etc.) expert-level knowledge of modern Kotlin Multiplatform and Compose Multiplatform development.

Drop the `.github/skills/` folder into your project and your agent automatically follows your architecture, uses current best practices, and ships code that compiles cleanly for every target.

> Learn more about the Agent Skills standard at [agentskills.io](https://agentskills.io).

---

## Why use this

- **Every target covered** -- Android, iOS (arm64/sim/x64), JVM desktop, JS (IR), wasmJs, macOS are treated as first-class.
- **Modern defaults** -- Kotlin 2.0+ with the K2 compiler, Compose Multiplatform 1.7+, Gradle 8.7+ with Kotlin DSL and version catalogs, kotlinx 1.8+.
- **Opinionated but swappable** -- each skill explains the preferred tool *and* the alternative (Voyager vs Decompose, Koin vs kotlin-inject, SKIE vs manual Flow adapters).
- **Actionable checklists** -- every skill ends with a verification checklist the agent can self-audit against.

---

## How it works

The `Agent.md` file is the foundation. Every AI agent reads it first to understand your project conventions. Individual skills layer on top for specific tasks.

```text
       ┌───────────────────────────────────────────┐
       │                  Agent.md                 │
       │     (read by all AI agents implicitly)    │
       └─────────────────────┬─────────────────────┘
                             │
     ┌───────────────┬───────┴───────┬───────────────┐
     ▼               ▼               ▼               ▼
┌──────────┐   ┌───────────┐   ┌────────────┐  ┌────────────┐
│ Architect│   │  UI & UX  │   │ Migration  │  │  Delivery  │
├──────────┤   ├───────────┤   ├────────────┤  ├────────────┤
│structure │   │compose-mp │   │android →   │  │testing     │
│shared    │   │navigation │   │    kmp     │  │compose-test│
│expect/   │   │resources  │   │ios-swift → │  │gradle      │
│ actual   │   │a11y       │   │    kmp     │  │ci-cd       │
│          │   │animations │   │            │  │            │
│          │   │i18n       │   │            │  │            │
└──────────┘   └───────────┘   └────────────┘  └────────────┘
       │               │               │               │
       └───────────────┴───────┬───────┴───────────────┘
                               ▼
              ┌────────────────────────────────┐
              │ Data / Networking / Perf       │
              ├────────────────────────────────┤
              │ ktor-client   sqldelight       │
              │ offline-sync  serialization    │
              │ performance   binary-size      │
              └────────────────────────────────┘
```

---

## Available Skills

All skills live in `.github/skills/<category>/<skill-name>/SKILL.md`.

### Architecture

| Skill | What it covers |
|-------|----------------|
| [KMP Project Structure](.github/skills/architecture/kmp-project-structure/SKILL.md) | `commonMain` / `androidMain` / `iosMain`, source set hierarchy, module graph |
| [KMP Shared Modules](.github/skills/architecture/kmp-shared-modules/SKILL.md) | Splitting `domain` / `data` / `ui-shared`, DI boundaries across targets |
| [expect / actual](.github/skills/architecture/kmp-expect-actual/SKILL.md) | Idiomatic `expect`/`actual`, platform abstractions, when to prefer interfaces + DI |

### UI

| Skill | What it covers |
|-------|----------------|
| [Compose Multiplatform](.github/skills/ui/compose-multiplatform/SKILL.md) | Sharing UI across Android/iOS/Desktop, entry points, lifecycle |
| [Compose MP Navigation](.github/skills/ui/compose-multiplatform-navigation/SKILL.md) | Voyager or Decompose navigation, deep links, back handling |
| [KMP Resources](.github/skills/ui/kmp-resources/SKILL.md) | `compose-resources` images/strings, platform asset loading |
| [KMP Accessibility](.github/skills/ui/kmp-accessibility/SKILL.md) | Platform accessibility differences, semantics in Compose MP |
| [KMP Animations](.github/skills/ui/kmp-animations/SKILL.md) | Compose MP animation APIs, cross-platform performance notes |
| [KMP Localization](.github/skills/ui/kmp-localization/SKILL.md) | i18n with `compose-resources`, RTL, plurals, per-platform fallbacks |

### Migration

| Skill | What it covers |
|-------|----------------|
| [Android to KMP](.github/skills/migration/android-to-kmp/SKILL.md) | Extracting Android code into `commonMain` incrementally |
| [iOS Swift to KMP](.github/skills/migration/ios-swift-to-kmp/SKILL.md) | Wrapping Swift domain code, introducing KMP into an existing iOS app |

### Performance

| Skill | What it covers |
|-------|----------------|
| [KMP Performance](.github/skills/performance/kmp-performance/SKILL.md) | Coroutines on iOS, new memory model, cold start, legacy MM removal |
| [KMP Binary Size](.github/skills/performance/kmp-binary-size/SKILL.md) | Framework size reduction, exported API trimming, Kotlin/Native linking |

### Data & Networking

| Skill | What it covers |
|-------|----------------|
| [Ktor Client KMP](.github/skills/data_and_networking/ktor-client-kmp/SKILL.md) | Ktor client setup, engines per platform, auth, interceptors, retries |
| [SQLDelight](.github/skills/data_and_networking/sqldelight/SKILL.md) | Schema, queries, migrations, coroutines-extensions, multiplatform drivers |
| [KMP Offline Sync](.github/skills/data_and_networking/kmp-offline-sync/SKILL.md) | Repository pattern across targets, conflict resolution, background sync |
| [kotlinx.serialization](.github/skills/data_and_networking/kotlinx-serialization-kmp/SKILL.md) | JSON/CBOR, polymorphism, custom serializers |

### Testing & Automation

| Skill | What it covers |
|-------|----------------|
| [KMP Testing](.github/skills/testing_and_automation/kmp-testing/SKILL.md) | `commonTest` strategy, `expect`/`actual` in tests, Turbine, Ktor `MockEngine` |
| [Compose MP Testing](.github/skills/testing_and_automation/compose-multiplatform-testing/SKILL.md) | Compose UI tests across targets, screenshot strategies |

### Build & Tooling

| Skill | What it covers |
|-------|----------------|
| [KMP Gradle](.github/skills/build_and_tooling/kmp-gradle/SKILL.md) | Kotlin DSL, hierarchical source sets, fat frameworks, XCFramework |
| [KMP CI/CD](.github/skills/build_and_tooling/kmp-ci-cd/SKILL.md) | GitHub Actions matrix (macOS for iOS), building all targets, publishing Maven/SPM/CocoaPods |

---

## Quick Start

1. **Copy** the `.github/skills/` folder and `Agent.md` to your project root.
2. **Verify** the structure:
   ```text
   my-kmp-project/
   ├── Agent.md
   ├── .github/
   │   └── skills/
   │       ├── architecture/
   │       │   ├── kmp-project-structure/
   │       │   │   └── SKILL.md
   │       │   └── ...
   │       └── ...
   ├── shared/
   │   └── src/
   │       ├── commonMain/
   │       ├── androidMain/
   │       └── iosMain/
   ├── androidApp/
   ├── iosApp/
   └── ...
   ```
3. **Reload** your editor (Copilot and similar extensions may need a window reload to index new skills).

Then just ask your agent naturally:

> "How should I structure the User Profile feature across targets?"
> "Create a Ktor client with a shared auth interceptor and per-platform engines."

The agent picks the right skill automatically.

---

## Other Environments

- **Claude**: copy or symlink `.github/skills` to `.claude/skills/`.
- **OpenCode**: supports `.opencode/skill/` and `.claude/skills/`. Global skills go in `~/.config/opencode/skill/`.

---

## Adding Custom Skills

Create a folder in `.github/skills/` with a `SKILL.md` containing the required frontmatter:

```markdown
---
name: my-custom-skill
description: What this skill does
---
# Instructions
...
```

---

## License

Dual-licensed:

- **Code** (snippets, configs, scripts) -- [MIT](LICENSE-CODE)
- **Documentation** (SKILL.md, README, Agent.md) -- [CC BY 4.0](LICENSE-DOCS)

See [LICENSE](LICENSE) for details.
