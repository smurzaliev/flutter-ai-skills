# Flutter Axiom: Comprehensive Skill Pack Plan

> A battle-tested Claude Code skills, commands, and references pack for modern Flutter/Dart development — Dart 3.x, Flutter 3.x, Clean Architecture, BLoC, Riverpod, Material 3, and more.

---

## Executive Summary

| Category | Count | Description |
|----------|-------|-------------|
| **Discipline-Enforcing Skills** | 25 | Mandatory workflows (15 TDD-tested) |
| **Reference Skills** | 12 | Comprehensive guides without mandatory workflows |
| **Diagnostic Skills** | 8 | Systematic troubleshooting |
| **Commands** | 15 | Quick automated scans and scaffolding |
| **Agents** | 10 | Natural language triggered automation |
| **Total** | **70** | 45 skills + 15 commands + 10 agents |

---

## Phase 1: Foundation Analysis (Pre-Development)

### Step 1.1: Define Core Flutter Development Domains

```
┌─────────────────────────────────────────────────────────────────┐
│                    FLUTTER DEVELOPMENT DOMAINS                   │
├─────────────────────────────────────────────────────────────────┤
│  Architecture    │  Testing        │  State Mgmt    │  UI/UX    │
│  ─────────────   │  ───────────    │  ───────────   │  ──────   │
│  • Clean Arch    │  • Unit         │  • BLoC        │  • Material│
│  • MVVM          │  • Widget       │  • Riverpod    │  • Cupertino│
│  • Repository    │  • Integration  │  • Provider    │  • Adaptive│
│  • DI/GetIt      │  • Golden       │  • GetX        │  • Responsive│
├─────────────────────────────────────────────────────────────────┤
│  Networking      │  Storage        │  Platform      │  DevOps   │
│  ───────────     │  ───────────    │  ───────────   │  ──────   │
│  • Dio/HTTP      │  • Hive         │  • Channels    │  • CI/CD  │
│  • GraphQL       │  • SharedPrefs  │  • FFI         │  • Flavors│
│  • WebSocket     │  • SQLite/Drift │  • Plugins     │  • Fastlane│
│  • REST API      │  • Secure Store │  • Native Code │  • Firebase│
├─────────────────────────────────────────────────────────────────┤
│  Code Gen        │  Navigation     │  Performance   │  Security │
│  ───────────     │  ───────────    │  ───────────   │  ──────   │
│  • Freezed       │  • GoRouter     │  • Profiling   │  • Auth   │
│  • JSON Serial   │  • AutoRoute    │  • Memory      │  • Encryption│
│  • Injectable    │  • Deep Links   │  • Rendering   │  • Storage│
│  • build_runner  │  • Guards       │  • Tree Shaking│  • Network│
└─────────────────────────────────────────────────────────────────┘
```

### Step 1.2: Map to Axiom-Equivalent Categories

| Axiom iOS Category | Flutter Equivalent | Priority |
|--------------------|-------------------|----------|
| TDD Skills (18) | Testing Workflows (15) | P0 |
| Architecture Skills | Clean Arch + State Mgmt (10) | P0 |
| Reference Skills (12) | API/Widget/Pattern Refs (12) | P1 |
| Diagnostic Skills (7) | Debug/Profile/Analyze (8) | P1 |
| Commands (12) | Scaffold/Lint/Test Commands (15) | P0 |
| Agents (13) | Code Review/TDD Coach Agents (10) | P2 |

---

## Phase 2: Skill Inventory Design

### 2.1 Discipline-Enforcing Skills (25 total)

These skills enforce **mandatory workflows** with strict patterns.

#### Testing Skills (15) — TDD Red/Green/Refactor

| # | Skill Name | Description | TDD? |
|---|------------|-------------|------|
| 1 | `tdd-workflow` | Master TDD red/green/refactor cycle | ✅ |
| 2 | `unit-testing` | Pure Dart function/class testing | ✅ |
| 3 | `widget-testing` | Widget tree testing with pump/find | ✅ |
| 4 | `integration-testing` | Full app integration tests | ✅ |
| 5 | `golden-testing` | Visual regression with golden files | ✅ |
| 6 | `bloc-testing` | BLoC state transition testing | ✅ |
| 7 | `riverpod-testing` | Riverpod provider testing | ✅ |
| 8 | `mocking-patterns` | Mocktail/Mockito patterns | ✅ |
| 9 | `test-fixtures` | Factory functions & test data | ✅ |
| 10 | `coverage-enforcement` | Enforce coverage thresholds | ✅ |
| 11 | `api-mocking` | Mock HTTP responses for tests | ✅ |
| 12 | `repository-testing` | Test repository implementations | ✅ |
| 13 | `usecase-testing` | Test domain use cases | ✅ |
| 14 | `navigation-testing` | Test GoRouter/navigation flows | ✅ |
| 15 | `accessibility-testing` | Semantic label & a11y tests | ✅ |

#### Architecture Skills (10) — Mandatory Patterns

| # | Skill Name | Description | TDD? |
|---|------------|-------------|------|
| 16 | `clean-architecture` | Domain/Data/Presentation layers | — |
| 17 | `bloc-architecture` | BLoC pattern implementation | — |
| 18 | `riverpod-architecture` | Riverpod provider structure | — |
| 19 | `repository-pattern` | Abstract repo + implementations | — |
| 20 | `dependency-injection` | GetIt/Injectable setup | — |
| 21 | `error-handling` | Either/Result pattern, failures | — |
| 22 | `feature-structure` | Feature-first folder organization | — |
| 23 | `api-layer` | Dio client, interceptors, models | — |
| 24 | `local-storage` | Hive/Drift/SharedPrefs patterns | — |
| 25 | `code-generation` | Freezed/JSON/Injectable setup | — |

### 2.2 Reference Skills (12 total)

These provide **comprehensive guides** without enforcing workflows.

| # | Skill Name | Description |
|---|------------|-------------|
| 26 | `dart-3-features` | Dart 3.x patterns, records, sealed classes |
| 27 | `flutter-widgets` | Common widget catalog & best practices |
| 28 | `material-3` | Material 3 theming, components, color |
| 29 | `cupertino-guide` | iOS-style widgets and HIG compliance |
| 30 | `animations` | Implicit, explicit, Hero, Rive, Lottie |
| 31 | `responsive-design` | LayoutBuilder, MediaQuery, adaptive |
| 32 | `platform-channels` | MethodChannel, EventChannel, Pigeon |
| 33 | `gorouter-guide` | GoRouter setup, guards, deep links |
| 34 | `firebase-guide` | Auth, Firestore, Functions, Crashlytics |
| 35 | `localization` | intl, ARB files, plural/gender |
| 36 | `accessibility` | Semantics, screen readers, contrast |
| 37 | `pubspec-guide` | Dependencies, assets, fonts, scripts |

### 2.3 Diagnostic Skills (8 total)

These provide **systematic troubleshooting** with pressure defense.

| # | Skill Name | Description |
|---|------------|-------------|
| 38 | `build-errors` | Diagnose Gradle/Xcode/pub errors |
| 39 | `runtime-errors` | Debug crashes, exceptions, stack traces |
| 40 | `state-debugging` | BLoC/Riverpod state inspection |
| 41 | `performance-profiler` | DevTools, timeline, jank detection |
| 42 | `memory-leaks` | Identify and fix memory issues |
| 43 | `layout-overflow` | RenderFlex, constraints debugging |
| 44 | `network-debugging` | Dio logs, Charles/Proxyman, SSL |
| 45 | `dependency-conflicts` | Resolve pub version conflicts |

### 2.4 Commands (15 total)

Quick automated scans and scaffolding via `/command` syntax.

| # | Command | Description |
|---|---------|-------------|
| 1 | `/flutter-lint` | Run `flutter analyze` with fixes |
| 2 | `/flutter-test` | Run all tests with coverage |
| 3 | `/flutter-coverage` | Generate coverage report |
| 4 | `/generate-feature` | Scaffold clean arch feature folder |
| 5 | `/generate-model` | Create Freezed model with JSON |
| 6 | `/generate-bloc` | Scaffold BLoC with events/states |
| 7 | `/generate-riverpod` | Scaffold Riverpod providers |
| 8 | `/generate-repository` | Create abstract + impl repository |
| 9 | `/generate-usecase` | Create use case with params |
| 10 | `/generate-test` | Generate test file for any source |
| 11 | `/pub-outdated` | Check and upgrade dependencies |
| 12 | `/build-runner` | Run build_runner with delete |
| 13 | `/clean-rebuild` | Full clean and rebuild |
| 14 | `/format-all` | Format entire codebase |
| 15 | `/check-todos` | Find all TODOs in codebase |

### 2.5 Agents (10 total)

Autonomous agents triggered by natural language.

| # | Agent | Description |
|---|-------|-------------|
| 1 | `code-reviewer` | Review Flutter code for best practices |
| 2 | `tdd-coach` | Guide through TDD workflow step-by-step |
| 3 | `refactor-assistant` | Suggest and apply refactoring |
| 4 | `migration-helper` | Help migrate Flutter/Dart versions |
| 5 | `performance-auditor` | Analyze and optimize performance |
| 6 | `test-writer` | Generate comprehensive tests |
| 7 | `documentation-writer` | Generate dartdoc comments |
| 8 | `dependency-auditor` | Audit dependencies for issues |
| 9 | `architecture-reviewer` | Review architecture compliance |
| 10 | `security-scanner` | Scan for security vulnerabilities |

---

## Phase 3: Directory Structure

```
flutter-axiom/
├── CLAUDE.md                          # Project overview for Claude
├── README.md                          # Human documentation (optional)
│
├── skills/                            # All 45 skills
│   │
│   ├── testing/                       # Testing Skills (15)
│   │   ├── tdd-workflow/
│   │   │   ├── SKILL.md
│   │   │   └── references/
│   │   │       └── red-green-refactor.md
│   │   ├── unit-testing/
│   │   │   ├── SKILL.md
│   │   │   └── references/
│   │   │       └── patterns.md
│   │   ├── widget-testing/
│   │   ├── integration-testing/
│   │   ├── golden-testing/
│   │   ├── bloc-testing/
│   │   ├── riverpod-testing/
│   │   ├── mocking-patterns/
│   │   ├── test-fixtures/
│   │   ├── coverage-enforcement/
│   │   ├── api-mocking/
│   │   ├── repository-testing/
│   │   ├── usecase-testing/
│   │   ├── navigation-testing/
│   │   └── accessibility-testing/
│   │
│   ├── architecture/                  # Architecture Skills (10)
│   │   ├── clean-architecture/
│   │   │   ├── SKILL.md
│   │   │   ├── references/
│   │   │   │   ├── layers.md
│   │   │   │   └── dependencies.md
│   │   │   └── assets/
│   │   │       └── feature-template/
│   │   ├── bloc-architecture/
│   │   ├── riverpod-architecture/
│   │   ├── repository-pattern/
│   │   ├── dependency-injection/
│   │   ├── error-handling/
│   │   ├── feature-structure/
│   │   ├── api-layer/
│   │   ├── local-storage/
│   │   └── code-generation/
│   │
│   ├── reference/                     # Reference Skills (12)
│   │   ├── dart-3-features/
│   │   ├── flutter-widgets/
│   │   ├── material-3/
│   │   ├── cupertino-guide/
│   │   ├── animations/
│   │   ├── responsive-design/
│   │   ├── platform-channels/
│   │   ├── gorouter-guide/
│   │   ├── firebase-guide/
│   │   ├── localization/
│   │   ├── accessibility/
│   │   └── pubspec-guide/
│   │
│   └── diagnostic/                    # Diagnostic Skills (8)
│       ├── build-errors/
│       ├── runtime-errors/
│       ├── state-debugging/
│       ├── performance-profiler/
│       ├── memory-leaks/
│       ├── layout-overflow/
│       ├── network-debugging/
│       └── dependency-conflicts/
│
├── commands/                          # All 15 commands
│   ├── flutter-lint.md
│   ├── flutter-test.md
│   ├── flutter-coverage.md
│   ├── generate-feature.md
│   ├── generate-model.md
│   ├── generate-bloc.md
│   ├── generate-riverpod.md
│   ├── generate-repository.md
│   ├── generate-usecase.md
│   ├── generate-test.md
│   ├── pub-outdated.md
│   ├── build-runner.md
│   ├── clean-rebuild.md
│   ├── format-all.md
│   └── check-todos.md
│
└── agents/                            # All 10 agents
    ├── code-reviewer.md
    ├── tdd-coach.md
    ├── refactor-assistant.md
    ├── migration-helper.md
    ├── performance-auditor.md
    ├── test-writer.md
    ├── documentation-writer.md
    ├── dependency-auditor.md
    ├── architecture-reviewer.md
    └── security-scanner.md
```

---

## Phase 4: Implementation Plan

### Stage 1: Core Foundation (Priority 0) — Week 1-2

**Goal**: Establish the essential TDD and architecture foundation.

| Day | Task | Deliverables |
|-----|------|--------------|
| 1-2 | TDD Core | `tdd-workflow`, `unit-testing`, `widget-testing` |
| 3-4 | Architecture Core | `clean-architecture`, `feature-structure` |
| 5-6 | State Management | `bloc-architecture`, `bloc-testing` |
| 7-8 | Commands Core | `/generate-feature`, `/generate-bloc`, `/flutter-test` |
| 9-10 | Integration | Test all Stage 1 skills together |

**Validation Criteria**:
- [ ] Can scaffold new feature with tests
- [ ] TDD workflow enforces red/green/refactor
- [ ] Clean architecture layers properly separated

### Stage 2: Extended Testing (Priority 0) — Week 3-4

**Goal**: Complete testing skill suite.

| Day | Task | Deliverables |
|-----|------|--------------|
| 1-2 | Advanced Testing | `integration-testing`, `golden-testing` |
| 3-4 | Mocking | `mocking-patterns`, `api-mocking`, `test-fixtures` |
| 5-6 | Domain Testing | `repository-testing`, `usecase-testing` |
| 7-8 | Coverage | `coverage-enforcement`, `/flutter-coverage` |
| 9-10 | Agents | `tdd-coach`, `test-writer` |

### Stage 3: Architecture Complete (Priority 1) — Week 5-6

**Goal**: Complete architecture and code generation skills.

| Day | Task | Deliverables |
|-----|------|--------------|
| 1-2 | State Alt | `riverpod-architecture`, `riverpod-testing` |
| 3-4 | DI & Errors | `dependency-injection`, `error-handling` |
| 5-6 | Data Layer | `repository-pattern`, `api-layer`, `local-storage` |
| 7-8 | Code Gen | `code-generation`, `/generate-model`, `/build-runner` |
| 9-10 | Commands | `/generate-repository`, `/generate-usecase`, `/generate-riverpod` |

### Stage 4: Reference Library (Priority 1) — Week 7-8

**Goal**: Build comprehensive reference documentation.

| Day | Task | Deliverables |
|-----|------|--------------|
| 1-2 | Language | `dart-3-features` |
| 3-4 | UI Core | `flutter-widgets`, `material-3`, `cupertino-guide` |
| 5-6 | UI Advanced | `animations`, `responsive-design` |
| 7-8 | Platform | `platform-channels`, `gorouter-guide` |
| 9-10 | Services | `firebase-guide`, `localization`, `accessibility`, `pubspec-guide` |

### Stage 5: Diagnostics & Agents (Priority 2) — Week 9-10

**Goal**: Complete diagnostic tools and autonomous agents.

| Day | Task | Deliverables |
|-----|------|--------------|
| 1-2 | Build Errors | `build-errors`, `dependency-conflicts` |
| 3-4 | Runtime | `runtime-errors`, `state-debugging` |
| 5-6 | Performance | `performance-profiler`, `memory-leaks`, `layout-overflow` |
| 7-8 | Network | `network-debugging` |
| 9-10 | Agents | Remaining agents: `code-reviewer`, `refactor-assistant`, etc. |

### Stage 6: Polish & Package (Priority 2) — Week 11-12

**Goal**: Final testing, documentation, and packaging.

| Day | Task | Deliverables |
|-----|------|--------------|
| 1-3 | Integration Testing | Test all skills in real Flutter project |
| 4-6 | Bug Fixes | Address issues found during testing |
| 7-8 | Documentation | CLAUDE.md, skill descriptions polish |
| 9-10 | Packaging | Create distributable .skill files |

---

## Phase 5: Skill Template Standards

### 5.1 SKILL.md Template

```markdown
---
name: skill-name
description: Brief description of what this skill does. Use when [specific triggers]. Covers [key topics].
---

# Skill Name

## Overview
Brief 2-3 sentence explanation.

## Mandatory Workflow (for discipline-enforcing skills)

### Step 1: [Action]
- Specific instruction
- Code example if needed

### Step 2: [Action]
...

## Patterns

### Pattern Name
```dart
// Code example
```

## Anti-Patterns (What NOT to do)

### ❌ Bad Pattern
```dart
// Bad example
```

### ✅ Good Pattern
```dart
// Good example
```

## References
- See [REFERENCE.md](references/REFERENCE.md) for detailed API
- See [EXAMPLES.md](references/EXAMPLES.md) for more patterns
```

### 5.2 Command Template

```markdown
---
description: What this command does
argument-hint: [optional-args]
allowed-tools: Bash(flutter:*), Bash(dart:*), Read, Write
---

# Command Instructions

[Detailed instructions for Claude to execute]
```

### 5.3 Agent Template

```markdown
---
name: agent-name
description: What this agent does and when to use it
model: claude-sonnet-4-20250514
skills: skill-1, skill-2
---

# Agent System Prompt

You are a [role]...

## Your Process
1. Step one
2. Step two

## Output Format
[Expected output structure]
```

---

## Phase 6: Quality Checklist

### Per-Skill Validation

- [ ] SKILL.md has valid YAML frontmatter
- [ ] Description includes clear triggers ("Use when...")
- [ ] Body under 500 lines
- [ ] Large references split into separate files
- [ ] Code examples are valid Dart/Flutter
- [ ] Anti-patterns documented
- [ ] Tested with real Flutter project

### Per-Command Validation

- [ ] Description is clear and concise
- [ ] argument-hint shows expected input
- [ ] allowed-tools properly scoped
- [ ] Tested execution works

### Per-Agent Validation

- [ ] Skills list includes only existing skills
- [ ] Process steps are clear
- [ ] Output format defined
- [ ] Tested autonomous execution

---

## Phase 7: Customization Points

### User-Configurable Options

These should be documented so users can customize:

| Option | Default | Customize |
|--------|---------|-----------|
| State Management | BLoC | Riverpod, Provider, GetX |
| Navigation | GoRouter | AutoRoute, Navigator 2.0 |
| DI Framework | GetIt + Injectable | Riverpod, Provider |
| HTTP Client | Dio | http, Chopper |
| Local DB | Hive | Drift, Isar, SharedPrefs |
| Testing | flutter_test + mocktail | mockito |
| Code Gen | Freezed + json_serializable | built_value |

### Extension Points

Users can add custom skills to these directories:
- `skills/custom/` — Project-specific skills
- `commands/custom/` — Project-specific commands
- `agents/custom/` — Project-specific agents

---

## Next Steps

1. **Review this plan** — Confirm skill inventory matches your needs
2. **Prioritize** — Which skills do you need first?
3. **Customize** — Which state management/DI/etc. do you prefer?
4. **Generate** — I'll create the skills based on your priorities

### Questions for You

1. **State Management**: Primary choice — BLoC, Riverpod, or both?
2. **Navigation**: GoRouter, AutoRoute, or custom?
3. **Priority Skills**: Top 10 skills you need immediately?
4. **Existing Project**: Do you have a Flutter project to test against?
5. **Special Requirements**: Any domain-specific needs (Firebase, GraphQL, etc.)?

---

*Plan Version: 1.0*
*Created: January 2026*
*Target: Flutter 3.x / Dart 3.x*
