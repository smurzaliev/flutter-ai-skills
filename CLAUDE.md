# Flutter AI Skills by Samat — Claude Code Skill Pack

> Battle-tested skills, commands, and references for modern Flutter/Dart development.

## What Is This?

Flutter AI Skills is a comprehensive skill pack providing **45 skills**, **15 commands**, and **10 agents** for Flutter development with Claude Code.

## Quick Reference

### Commands (use with `/` prefix)

| Command | Purpose |
|---------|---------|
| `/flutter-test` | Run tests with coverage |
| `/flutter-lint` | Run analyzer with fixes |
| `/generate-feature <name>` | Scaffold clean arch feature |
| `/generate-bloc <name>` | Create BLoC with events/states |
| `/generate-model <name>` | Create Freezed model |
| `/build-runner` | Run code generation |

### Key Skills

| Category | Skills |
|----------|--------|
| **TDD** | `tdd-workflow`, `unit-testing`, `widget-testing`, `bloc-testing` |
| **Architecture** | `clean-architecture`, `bloc-architecture`, `repository-pattern` |
| **Generation** | `screen` |
| **Reference** | `dart-3-features`, `material-3`, `gorouter-guide` |
| **Diagnostic** | `build-errors`, `layout-overflow`, `performance-profiler` |

## Architecture Standards

### Clean Architecture Layers

```
lib/
├── core/                    # Shared utilities, constants, themes
│   ├── error/              # Failure classes
│   ├── network/            # Dio client, interceptors
│   ├── usecases/           # Base UseCase class
│   └── utils/              # Extensions, helpers
│
├── features/               # Feature modules
│   └── feature_name/
│       ├── domain/         # Business logic (pure Dart)
│       │   ├── entities/
│       │   ├── repositories/  # Abstract interfaces
│       │   └── usecases/
│       │
│       ├── data/           # Data layer
│       │   ├── models/     # DTOs with fromJson/toJson
│       │   ├── datasources/
│       │   └── repositories/  # Implementations
│       │
│       └── presentation/   # UI layer
│           ├── bloc/       # BLoC/Cubit
│           ├── pages/
│           └── widgets/
│
└── injection_container.dart  # GetIt setup
```

### Dependency Rule

```
Presentation → Domain ← Data
     ↓           ↑        ↓
   BLoC ──→ UseCase ←── Repository
```

- **Domain** has NO dependencies on other layers
- **Data** implements domain interfaces
- **Presentation** depends only on domain

## TDD Workflow

Always follow Red/Green/Refactor:

### 1. RED — Write Failing Test First

```dart
test('should return user when repository succeeds', () async {
  // Arrange
  when(() => mockRepository.getUser(any()))
      .thenAnswer((_) async => Right(tUser));

  // Act
  final result = await usecase(GetUserParams(id: '1'));

  // Assert
  expect(result, Right(tUser));
});
```

### 2. GREEN — Minimum Code to Pass

```dart
class GetUser implements UseCase<User, GetUserParams> {
  final UserRepository repository;
  GetUser(this.repository);

  @override
  Future<Either<Failure, User>> call(GetUserParams params) {
    return repository.getUser(params.id);
  }
}
```

### 3. REFACTOR — Clean Up

Improve code while keeping tests green.

## State Management

### BLoC Pattern (Default)

```dart
// Events
sealed class AuthEvent {}
class LoginRequested extends AuthEvent {
  final String email;
  final String password;
  LoginRequested({required this.email, required this.password});
}

// States
sealed class AuthState {}
class AuthInitial extends AuthState {}
class AuthLoading extends AuthState {}
class AuthSuccess extends AuthState {
  final User user;
  AuthSuccess(this.user);
}
class AuthFailure extends AuthState {
  final String message;
  AuthFailure(this.message);
}

// BLoC
class AuthBloc extends Bloc<AuthEvent, AuthState> {
  final LoginUser loginUser;

  AuthBloc({required this.loginUser}) : super(AuthInitial()) {
    on<LoginRequested>(_onLoginRequested);
  }

  Future<void> _onLoginRequested(
    LoginRequested event,
    Emitter<AuthState> emit,
  ) async {
    emit(AuthLoading());
    final result = await loginUser(
      LoginParams(email: event.email, password: event.password),
    );
    result.fold(
      (failure) => emit(AuthFailure(failure.message)),
      (user) => emit(AuthSuccess(user)),
    );
  }
}
```

## Error Handling

Use Either from dartz or fpdart:

```dart
// Failure classes
abstract class Failure {
  final String message;
  const Failure(this.message);
}

class ServerFailure extends Failure {
  const ServerFailure([super.message = 'Server error occurred']);
}

class CacheFailure extends Failure {
  const CacheFailure([super.message = 'Cache error occurred']);
}

// Repository returns Either
Future<Either<Failure, User>> getUser(String id);

// UseCase usage
final result = await getUser(id);
result.fold(
  (failure) => showError(failure.message),
  (user) => showUser(user),
);
```

## Code Generation

### Freezed Models

```dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'user_model.freezed.dart';
part 'user_model.g.dart';

@freezed
class UserModel with _$UserModel {
  const factory UserModel({
    required String id,
    required String name,
    required String email,
    @Default(false) bool isActive,
  }) = _UserModel;

  factory UserModel.fromJson(Map<String, dynamic> json) =>
      _$UserModelFromJson(json);
}
```

Run generation: `dart run build_runner build --delete-conflicting-outputs`

## Testing Patterns

### Widget Test

```dart
testWidgets('LoginPage shows error on failure', (tester) async {
  // Arrange
  when(() => mockBloc.state).thenReturn(AuthFailure('Invalid credentials'));

  // Act
  await tester.pumpWidget(
    MaterialApp(
      home: BlocProvider<AuthBloc>.value(
        value: mockBloc,
        child: const LoginPage(),
      ),
    ),
  );

  // Assert
  expect(find.text('Invalid credentials'), findsOneWidget);
});
```

### BLoC Test

```dart
blocTest<AuthBloc, AuthState>(
  'emits [AuthLoading, AuthSuccess] when login succeeds',
  build: () {
    when(() => mockLoginUser(any()))
        .thenAnswer((_) async => Right(tUser));
    return AuthBloc(loginUser: mockLoginUser);
  },
  act: (bloc) => bloc.add(LoginRequested(
    email: 'test@test.com',
    password: 'password',
  )),
  expect: () => [
    AuthLoading(),
    AuthSuccess(tUser),
  ],
);
```

## Preferred Packages

| Category | Package | Purpose |
|----------|---------|---------|
| State | `flutter_bloc` | BLoC pattern |
| DI | `get_it`, `injectable` | Dependency injection |
| Network | `dio` | HTTP client |
| Storage | `hive_flutter` | Local database |
| Routing | `go_router` | Navigation |
| Code Gen | `freezed`, `json_serializable` | Models |
| Testing | `mocktail`, `bloc_test` | Mocking, BLoC tests |
| Functional | `dartz` or `fpdart` | Either, Option |

## File Naming

```
# Classes
user_repository.dart       → UserRepository
auth_bloc.dart            → AuthBloc
login_page.dart           → LoginPage

# Tests mirror source
lib/features/auth/domain/usecases/login_user.dart
test/features/auth/domain/usecases/login_user_test.dart

# Generated files
user_model.dart           → user_model.freezed.dart, user_model.g.dart
```

## Common Commands

```bash
# Run tests
flutter test

# Run tests with coverage
flutter test --coverage

# Analyze code
flutter analyze

# Format code
dart format .

# Code generation
dart run build_runner build --delete-conflicting-outputs

# Clean and rebuild
flutter clean && flutter pub get
```

---

*See README.md for full documentation and skill reference.*
