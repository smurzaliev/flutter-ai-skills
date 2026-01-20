# Flutter AI Skills by Samat

> Battle-tested Claude Code skills, commands, and references for modern Flutter/Dart development — Dart 3.x, Flutter 3.x, Clean Architecture, BLoC, Riverpod, Material 3, and more.

---

## Overview

Flutter AI Skills is a comprehensive skill pack for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) that provides:

| Category | Count | Description |
|----------|-------|-------------|
| **Discipline-Enforcing Skills** | 25 | Mandatory workflows (15 TDD-tested) |
| **Reference Skills** | 12 | Comprehensive guides without mandatory workflows |
| **Diagnostic Skills** | 8 | Systematic troubleshooting |
| **Commands** | 15 | Quick automated scans and scaffolding |
| **Agents** | 10 | Natural language triggered automation |
| **Total** | **70** | 45 skills + 15 commands + 10 agents |

---

## Requirements

- **Claude Code CLI** v1.0.0 or later
- **Flutter SDK** 3.x
- **Dart SDK** 3.x
- macOS, Linux, or Windows

---

## Installation

### Option 1: Clone to Your Project (Recommended)

Clone or copy the Flutter AI Skills directory into your Flutter project:

```bash
# Navigate to your Flutter project
cd your-flutter-project

# Clone Flutter AI Skills
git clone https://github.com/samat/flutter-ai-skills.git .claude/skills

# Or copy directly
cp -r /path/to/flutter-ai-skills .claude/skills
```

### Option 2: Global Installation

Install Flutter AI Skills globally for use across all projects:

```bash
# Create Claude Code skills directory
mkdir -p ~/.claude/skills

# Clone Flutter AI Skills
git clone https://github.com/samat/flutter-ai-skills.git ~/.claude/skills/flutter-ai-skills
```

### Option 3: Symlink (Development)

For development or when you want to maintain a single source:

```bash
# Create symlink in your project
ln -s /path/to/flutter-ai-skills your-project/.claude/skills
```

---

## Directory Structure

```
flutter-ai-skills/
├── CLAUDE.md                          # Project overview for Claude
├── README.md                          # This file
│
├── skills/                            # All 45 skills
│   ├── testing/                       # Testing Skills (15)
│   │   ├── tdd-workflow/
│   │   ├── unit-testing/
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

## Usage

### Using Skills

Skills are automatically loaded by Claude Code when relevant. You can also explicitly invoke them:

```bash
# Claude Code will use the skill contextually
claude "Create a new feature using clean architecture"

# Or reference skills directly in conversation
"Use the tdd-workflow skill to help me write tests"
```

### Using Commands

Commands are invoked with the `/` prefix:

```bash
# In Claude Code conversation
/flutter-test              # Run all tests with coverage
/generate-feature auth     # Scaffold auth feature
/generate-bloc login       # Create LoginBloc with events/states
/flutter-lint              # Run flutter analyze with fixes
/build-runner              # Run build_runner with delete
```

### Using Agents

Agents are triggered by natural language:

```bash
# In Claude Code conversation
"Review my code for best practices"        # Triggers code-reviewer
"Help me write tests for this feature"     # Triggers test-writer
"Guide me through TDD for this feature"    # Triggers tdd-coach
"Check my architecture compliance"         # Triggers architecture-reviewer
```

---

## Skill Categories

### Testing Skills (15)

| Skill | Description | TDD Enforced |
|-------|-------------|--------------|
| `tdd-workflow` | Master TDD red/green/refactor cycle | Yes |
| `unit-testing` | Pure Dart function/class testing | Yes |
| `widget-testing` | Widget tree testing with pump/find | Yes |
| `integration-testing` | Full app integration tests | Yes |
| `golden-testing` | Visual regression with golden files | Yes |
| `bloc-testing` | BLoC state transition testing | Yes |
| `riverpod-testing` | Riverpod provider testing | Yes |
| `mocking-patterns` | Mocktail/Mockito patterns | Yes |
| `test-fixtures` | Factory functions & test data | Yes |
| `coverage-enforcement` | Enforce coverage thresholds | Yes |
| `api-mocking` | Mock HTTP responses for tests | Yes |
| `repository-testing` | Test repository implementations | Yes |
| `usecase-testing` | Test domain use cases | Yes |
| `navigation-testing` | Test GoRouter/navigation flows | Yes |
| `accessibility-testing` | Semantic label & a11y tests | Yes |

### Architecture Skills (10)

| Skill | Description |
|-------|-------------|
| `clean-architecture` | Domain/Data/Presentation layers |
| `bloc-architecture` | BLoC pattern implementation |
| `riverpod-architecture` | Riverpod provider structure |
| `repository-pattern` | Abstract repo + implementations |
| `dependency-injection` | GetIt/Injectable setup |
| `error-handling` | Either/Result pattern, failures |
| `feature-structure` | Feature-first folder organization |
| `api-layer` | Dio client, interceptors, models |
| `local-storage` | Hive/Drift/SharedPrefs patterns |
| `code-generation` | Freezed/JSON/Injectable setup |

### Reference Skills (12)

| Skill | Description |
|-------|-------------|
| `dart-3-features` | Dart 3.x patterns, records, sealed classes |
| `flutter-widgets` | Common widget catalog & best practices |
| `material-3` | Material 3 theming, components, color |
| `cupertino-guide` | iOS-style widgets and HIG compliance |
| `animations` | Implicit, explicit, Hero, Rive, Lottie |
| `responsive-design` | LayoutBuilder, MediaQuery, adaptive |
| `platform-channels` | MethodChannel, EventChannel, Pigeon |
| `gorouter-guide` | GoRouter setup, guards, deep links |
| `firebase-guide` | Auth, Firestore, Functions, Crashlytics |
| `localization` | intl, ARB files, plural/gender |
| `accessibility` | Semantics, screen readers, contrast |
| `pubspec-guide` | Dependencies, assets, fonts, scripts |

### Diagnostic Skills (8)

| Skill | Description |
|-------|-------------|
| `build-errors` | Diagnose Gradle/Xcode/pub errors |
| `runtime-errors` | Debug crashes, exceptions, stack traces |
| `state-debugging` | BLoC/Riverpod state inspection |
| `performance-profiler` | DevTools, timeline, jank detection |
| `memory-leaks` | Identify and fix memory issues |
| `layout-overflow` | RenderFlex, constraints debugging |
| `network-debugging` | Dio logs, Charles/Proxyman, SSL |
| `dependency-conflicts` | Resolve pub version conflicts |

---

## Commands Reference

| Command | Description | Arguments |
|---------|-------------|-----------|
| `/flutter-lint` | Run `flutter analyze` with fixes | — |
| `/flutter-test` | Run all tests with coverage | `[test-path]` |
| `/flutter-coverage` | Generate coverage report | `[threshold]` |
| `/generate-feature` | Scaffold clean arch feature folder | `<feature-name>` |
| `/generate-model` | Create Freezed model with JSON | `<model-name>` |
| `/generate-bloc` | Scaffold BLoC with events/states | `<bloc-name>` |
| `/generate-riverpod` | Scaffold Riverpod providers | `<provider-name>` |
| `/generate-repository` | Create abstract + impl repository | `<repo-name>` |
| `/generate-usecase` | Create use case with params | `<usecase-name>` |
| `/generate-test` | Generate test file for any source | `<source-file>` |
| `/pub-outdated` | Check and upgrade dependencies | — |
| `/build-runner` | Run build_runner with delete | — |
| `/clean-rebuild` | Full clean and rebuild | — |
| `/format-all` | Format entire codebase | — |
| `/check-todos` | Find all TODOs in codebase | — |

---

## Agents Reference

| Agent | Trigger Phrases | Description |
|-------|-----------------|-------------|
| `code-reviewer` | "review my code", "check this code" | Review Flutter code for best practices |
| `tdd-coach` | "guide me through TDD", "help with TDD" | Guide through TDD workflow step-by-step |
| `refactor-assistant` | "refactor this", "improve this code" | Suggest and apply refactoring |
| `migration-helper` | "migrate to", "upgrade flutter" | Help migrate Flutter/Dart versions |
| `performance-auditor` | "optimize performance", "check performance" | Analyze and optimize performance |
| `test-writer` | "write tests for", "generate tests" | Generate comprehensive tests |
| `documentation-writer` | "document this", "add docs" | Generate dartdoc comments |
| `dependency-auditor` | "audit dependencies", "check packages" | Audit dependencies for issues |
| `architecture-reviewer` | "review architecture", "check structure" | Review architecture compliance |
| `security-scanner` | "scan for security", "check security" | Scan for security vulnerabilities |

---

## Configuration

### Customization Options

Flutter AI Skills supports multiple approaches. Configure your preferences in your project's `CLAUDE.md`:

```markdown
# Flutter AI Skills Configuration

## Preferences
- State Management: BLoC (default) | Riverpod | Provider
- Navigation: GoRouter (default) | AutoRoute
- DI Framework: GetIt + Injectable (default) | Riverpod
- HTTP Client: Dio (default) | http
- Local DB: Hive (default) | Drift | SharedPrefs
- Testing: flutter_test + mocktail (default) | mockito
- Code Gen: Freezed + json_serializable (default)
```

### Custom Skills

Add project-specific skills to:
- `skills/custom/` — Project-specific skills
- `commands/custom/` — Project-specific commands
- `agents/custom/` — Project-specific agents

---

## Best Practices

### TDD Workflow

Flutter AI Skills enforces the Red/Green/Refactor cycle:

1. **RED**: Write a failing test first
2. **GREEN**: Write minimum code to pass
3. **REFACTOR**: Clean up while tests pass

### Clean Architecture

All generated features follow Clean Architecture:

```
feature/
├── domain/
│   ├── entities/
│   ├── repositories/
│   └── usecases/
├── data/
│   ├── models/
│   ├── datasources/
│   └── repositories/
└── presentation/
    ├── bloc/
    ├── pages/
    └── widgets/
```

### Coverage Requirements

Default coverage thresholds:
- **Unit tests**: 80% minimum
- **Widget tests**: 70% minimum
- **Integration tests**: 50% minimum

---

## Troubleshooting

### Skills Not Loading

1. Verify directory structure matches expected layout
2. Check SKILL.md files have valid YAML frontmatter
3. Restart Claude Code CLI

### Commands Not Working

1. Ensure command files are in `commands/` directory
2. Verify file has `.md` extension
3. Check allowed-tools in frontmatter

### Agent Not Triggering

1. Use explicit trigger phrases
2. Verify agent file exists in `agents/` directory
3. Check skills referenced in agent exist

---

## Contributing

1. Fork the repository
2. Create a feature branch
3. Follow the skill template standards in `docs/templates/`
4. Test with a real Flutter project
5. Submit a pull request

---

## Acknowledgments

Inspired by [Axiom](https://github.com/twostraws/Axiom) for iOS development.

Created by **Samat**.

---

*Version: 1.0.0*
*Target: Flutter 3.x / Dart 3.x*
*Author: Samat*
*Last Updated: January 2026*
# flutter-ai-skills
