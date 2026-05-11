---
name: flutter-drift-queries
description: Expert guidance on performing CRUD operations, using the fluent query API, and handling reactive stream queries in Drift.
---

# Flutter Drift Queries

## Overview
This skill covers how to interact with your Drift database using the fluent API. It includes examples for selecting, inserting, updating, and deleting data, as well as working with reactive streams.

## Workflow

### 1. Selects
Get all entries or filter them:

```dart
// All entries
List<Todo> allEntries = await select(todos).get();

// Single entry
Todo entry = await (select(todos)..where((t) => t.id.equals(1))).getSingle();

// Watch for changes (Stream)
Stream<List<Todo>> watchEntries = select(todos).watch();
```

### 2. Inserts
Add new data to your tables:

```dart
// Basic insert
await into(todos).insert(TodosCompanion.insert(
  title: 'todo title',
  content: 'content',
));

// Insert with returning
int id = await into(todos).insert(TodosCompanion.insert(
  title: 'another title',
  content: 'another content',
));
```

### 3. Updates
Modify existing entries:

```dart
await (update(todos)..where((t) => t.id.equals(1))).write(
  TodosCompanion(
    title: Value('updated title'),
  ),
);
```

### 4. Deletes
Remove entries from your database:

```dart
await (delete(todos)..where((t) => t.id.equals(1))).go();
```

### 5. Complex Queries
Use joins and expressions:

```dart
final query = select(todos).join([
  leftOuterJoin(categories, categories.id.equalsExp(todos.category)),
]);

final results = await query.get();
for (final row in results) {
  final todo = row.readTable(todos);
  final category = row.readTableOrNull(categories);
}
```

## Guidelines
- Use `Companions` for inserts and updates to distinguish between "not present" and "null".
- Prefer `watch()` for UI-bound data to get automatic updates when the database changes.
- Use `where` to filter queries and avoid loading unnecessary data.
- For joins, remember that results are returned as `TypedResult` objects.
