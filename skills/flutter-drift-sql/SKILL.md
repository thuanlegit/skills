---
name: flutter-drift-sql
description: Expert guidance on using .drift files, writing type-safe custom SQL, and integrating SQLite extensions in Drift.
---

# Flutter Drift SQL

## Overview
This skill provides instructions on how to leverage custom SQL within Drift. It covers using `.drift` files for table and query definitions, writing raw SQL queries that remain type-safe, and using advanced SQLite features.

## Workflow

### 1. Using .drift Files
Create a `.drift` file (e.g., `lib/database/tables.drift`) to define your schema and queries:

```sql
CREATE TABLE users (
  id INT NOT NULL PRIMARY KEY AUTOINCREMENT,
  name TEXT NOT NULL,
  email TEXT NOT NULL UNIQUE
);

findUserByEmail: SELECT * FROM users WHERE email = :email;
```

### 2. Integrating .drift Files
Include the `.drift` file in your `@DriftDatabase` annotation:

```dart
@DriftDatabase(
  include: {'tables.drift'},
)
class MyDatabase extends _$MyDatabase {
  // ...
}
```

### 3. Custom SQL Queries in Dart
You can also write raw SQL directly in your Dart code while maintaining type safety:

```dart
Future<List<User>> searchUsers(String query) {
  return customSelect(
    'SELECT * FROM users WHERE name LIKE ?',
    variables: [Variable.withString('%$query%')],
    readsFrom: {users},
  ).map((row) => User.fromData(row.data)).get();
}
```

### 4. Mapping Complex Results
For queries that return custom shapes, Drift generates classes automatically if defined in `.drift` files:

```sql
countUsers: SELECT COUNT(*) FROM users;
```
Drift will generate a `countUsers` method that returns an `int`.

## Guidelines
- Use `.drift` files for complex queries to keep them organized and readable.
- `customSelect` and `customStatement` are useful for one-off raw SQL queries.
- Always specify `readsFrom` in `customSelect` to ensure reactive streams (`watch()`) work correctly.
- Use named parameters (`:email`) in `.drift` files for better clarity.
- Leverage SQLite extensions (like FTS5 for full-text search) by defining them in `.drift` files.
