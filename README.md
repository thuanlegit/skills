# AI Skills Repository

This repository is a collection of AI skills for LLMs and Agents.

## Available Skills

### Riverpod (Flutter)
- [riverpod-setup](./skills/riverpod-setup/SKILL.md): Initial setup and configuration.
- [riverpod-providers](./skills/riverpod-providers/SKILL.md): Understanding different types of providers.
- [riverpod-family](./skills/riverpod-family/SKILL.md): Using `.family` for parameterized providers.
- [riverpod-combining-providers](./skills/riverpod-combining-providers/SKILL.md): Dependency injection and combining providers.
- [riverpod-consumers](./skills/riverpod-consumers/SKILL.md): Consuming providers in widgets.
- [riverpod-testing](./skills/riverpod-testing/SKILL.md): Unit and widget testing strategies.
- [riverpod-advanced](./skills/riverpod-advanced/SKILL.md): Advanced patterns and best practices.

### Slang (Flutter i18n)
- [flutter-slang-setup](./skills/flutter-slang-setup/SKILL.md): Initial setup and basic usage.
- [flutter-slang-translations](./skills/flutter-slang-translations/SKILL.md): String interpolation, lists, maps, and dynamic keys.
- [flutter-slang-structuring](./skills/flutter-slang-structuring/SKILL.md): Namespaces, fallback, lazy loading, and DI.
- [flutter-slang-l10n-interfaces](./skills/flutter-slang-l10n-interfaces/SKILL.md): Formatting (dates, numbers) and interfaces.
- [flutter-slang-plurals-contexts](./skills/flutter-slang-plurals-contexts/SKILL.md): Pluralization and custom contexts (gender, etc).
- [flutter-slang-config-testing](./skills/flutter-slang-config-testing/SKILL.md): Configuration, testing, and CLI tools.

### GoRouter (Flutter)
- [go-router-setup](./skills/go-router-setup/SKILL.md): Setup, basic routing, and core navigation methods.
- [go-router-redirection](./skills/go-router-redirection/SKILL.md): Auth guards, redirection logic, and error handling.
- [go-router-nested](./skills/go-router-nested/SKILL.md): Nested navigation with ShellRoute and StatefulShellRoute.
- [go-router-type-safe](./skills/go-router-type-safe/SKILL.md): Compile-time safe routing with code generation.

### Supabase (Flutter)
- [flutter-supabase-setup](./skills/flutter-supabase-setup/SKILL.md): Project setup and client initialization.
- [flutter-supabase-auth](./skills/flutter-supabase-auth/SKILL.md): User authentication and session management.
- [flutter-supabase-db](./skills/flutter-supabase-db/SKILL.md): Database operations and CRUD.
- [flutter-supabase-realtime](./skills/flutter-supabase-realtime/SKILL.md): Real-time database subscriptions.
- [flutter-supabase-functions](./skills/flutter-supabase-functions/SKILL.md): Edge Functions invocation.
- [flutter-supabase-storage](./skills/flutter-supabase-storage/SKILL.md): File storage and management.

### Freezed (Flutter)
- [flutter-freezed-setup](./skills/flutter-freezed-setup/SKILL.md): Installation, code generation, and required headers.
- [flutter-freezed-classes](./skills/flutter-freezed-classes/SKILL.md): Factory constructors, @Default, and deep copyWith.
- [flutter-freezed-unions](./skills/flutter-freezed-unions/SKILL.md): Sealed classes and Dart 3 pattern matching.
- [flutter-freezed-custom](./skills/flutter-freezed-custom/SKILL.md): Custom methods, getters, and decorators (@Assert, @JsonKey).

### Drift (Flutter)
- [flutter-drift-setup](./skills/flutter-drift-setup/SKILL.md): Installation, table definitions, and code generation.
- [flutter-drift-queries](./skills/flutter-drift-queries/SKILL.md): CRUD operations, fluent API, and reactive streams.
- [flutter-drift-sql](./skills/flutter-drift-sql/SKILL.md): Type-safe SQL in .drift files and custom mapping.
- [flutter-drift-migrations](./skills/flutter-drift-migrations/SKILL.md): Versioning, Migrator APIs, and automated tests.
- [flutter-drift-advanced](./skills/flutter-drift-advanced/SKILL.md): DAOs, Type Converters, and Isolates support.

### Design Flows
- [design-page](./skills/design-page/SKILL.md): New or redesigned public web page - direction, brief gate, build, anti-slop, technical audit, polish.
- [design-screen](./skills/design-screen/SKILL.md): New or redesigned app screen (web, iOS/Android, Flutter) - task discovery, Operate-mode design, build, audits, polish.
- [design-redesign](./skills/design-redesign/SKILL.md): Replacing an existing page or screen's visual world - audit the incumbent, choose a replacement, brief gate, build.
- [design-audit](./skills/design-audit/SKILL.md): Read-only audit returning one prioritized fix plan - anti-slop, heuristic, technical, and micro-craft passes.

These four are thin orchestrators: they fix phase order and stop gates and delegate the work to the supporting design skills (`impeccable`, `no-ai-design-slop`, `frontend-design`, `prototype`), which are not part of this repository.

### Writing (Vietnamese)
- [humanizer-vi](./skills/humanizer-vi/SKILL.md): Write and edit natural Vietnamese - removes translationese, empty phrasing, flat rhythm, and register mismatch while preserving the author's voice.

## Structure

- `skills/`: Contains the definitions and source code for various AI skills.

## Future Plans

- Add more specialized skills for other frameworks and languages.
- Improve documentation and examples for each skill.

---
*Last updated: December 11, 2026*
