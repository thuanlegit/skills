---
name: flutter-drift-migrations
description: Expert guidance for handling database migrations in Flutter using Drift. Use this skill when schema changes are required, such as adding tables, columns, or performing data transformations during upgrades.
---

# Flutter Drift Migrations

## Overview

This skill provides a systematic approach to managing database migrations in Drift. It covers simple schema updates, complex data transformations, and the best practices for sequential (step-by-step) migrations to ensure data integrity across app versions.

## Migration Workflow

### 1. Schema Version Increment
Always increment the `schemaVersion` in your `DriftDatabase` class when any table or column definition changes.

### 2. Migration Strategy
Override the `migration` getter in your database class to define the `MigrationStrategy`.

```dart
@DriftDatabase(tables: [Todos, Categories])
class MyDatabase extends _$MyDatabase {
  MyDatabase(QueryExecutor e) : super(e);

  @override
  int get schemaVersion => 2; // Incremented from 1

  @override
  MigrationStrategy get migration => MigrationStrategy(
    onCreate: (m) => m.createAll(),
    onUpgrade: (m, from, to) async {
      // Migration logic here
    },
  );
}
```

### 3. Sequential Migrations (Step-by-Step)
For complex migrations, use a step-by-step approach to ensure that users upgrading from any version reach the final schema correctly.

```dart
onUpgrade: (m, from, to) async {
  await m.stepByStep(
    from: from,
    to: to,
    runMigration: (version, migration) async {
      if (version == 1) {
        // Version 1 to 2: Add a new column
        await migration.addColumn(categories, categories.description);
      } else if (version == 2) {
        // Version 2 to 3: Create a new table
        await migration.createTable(labels);
      }
    },
  );
},
```

### 4. Common Migration Tasks

#### Adding a Column
```dart
await m.addColumn(tableName, tableName.columnName);
```

#### Creating a New Table
```dart
await m.createTable(newTableName);
```

#### Renaming a Column
Drift doesn't have a direct `renameColumn` helper for all platforms. Usually involves:
1. Creating a new table with the new column name.
2. Copying data from the old table.
3. Dropping the old table.
4. Renaming the new table to the old name.
Alternatively, for simple SQLite cases, you can use `m.issueCustomQuery`.

### 5. Data Integrity & Foreign Keys
Remember that foreign key constraints are disabled by default during migrations in SQLite. If you need them enabled, you must handle it in `beforeOpen`.

```dart
beforeOpen: (details) async {
  if (details.wasCreated || details.hadUpgrade) {
    // Optional: Validate data or pre-populate
  }
  await customStatement('PRAGMA foreign_keys = ON');
},
```

## Migration Verification

It is critical to test migrations. Use the `drift_dev` schema exporter to generate schema files and use them in tests.

1. Export schema: `dart run drift_dev schema dump lib/database/database.dart schemas/`
2. Generate migration code: `dart run drift_dev schema steps schemas/ lib/database/schema_versions.dart`
3. Write tests using the generated `SchemaVerifier`.

## Guidelines

- **Never** change existing table/column definitions without incrementing `schemaVersion`.
- **Always** use `stepByStep` for multi-version support.
- **Test** migrations using the `drift_dev` schema tools to prevent data loss.
- Use `m.createAll()` in `onCreate` to ensure new installations get the latest schema immediately.
