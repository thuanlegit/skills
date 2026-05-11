---
name: flutter-drift-advanced
description: Advanced Drift techniques for Flutter applications, including Data Access Objects (DAOs), custom Type Converters for complex data types, and using Isolates for background database operations.
---

# Flutter Drift Advanced

## Overview

This skill covers advanced features of the Drift database library to help build scalable, maintainable, and high-performance Flutter applications. It focuses on organizing code with DAOs, handling complex Dart types with Type Converters, and offloading database work to background Isolates.

## Data Access Objects (DAOs)

DAOs help in splitting a large database class into multiple smaller classes, each focused on a specific set of tables.

### Defining a DAO
```dart
@DriftAccessor(tables: [Todos, Categories])
class TodosDao extends DatabaseAccessor<MyDatabase> with _$TodosDaoMixin {
  TodosDao(MyDatabase db) : super(db);

  Stream<List<Todo>> watchAllTodos() => select(todos).watch();
  Future insertTodo(Insertable<Todo> todo) => into(todos).insert(todo);
}
```

### Using DAOs in the Database
Include the DAO in the `@DriftDatabase` annotation.

```dart
@DriftDatabase(tables: [Todos, Categories], daos: [TodosDao])
class MyDatabase extends _$MyDatabase {
  // ...
  
  // Access via: db.todosDao.watchAllTodos()
}
```

## Type Converters

Type Converters allow you to store complex Dart types (like `DateTime`, `enums`, or custom classes) in SQLite columns by converting them to supported types (like `String`, `int`, or `double`).

### Enum Converter
Drift has a built-in `EnumIndexConverter`.

```dart
enum Status { todo, doing, done }

class Todos extends Table {
  IntColumn get id => integer().autoIncrement()();
  IntColumn get status => intEnum<Status>()(); // Uses EnumIndexConverter
}
```

### Custom Type Converter
For JSON or other custom types:

```dart
class MyCustomType {
  final String data;
  MyCustomType(this.data);
}

class MyConverter extends TypeConverter<MyCustomType, String> {
  const MyConverter();
  @override
  MyCustomType fromSql(String fromDb) => MyCustomType(fromDb);
  @override
  String toSql(MyCustomType value) => value.data;
}

class Users extends Table {
  TextColumn get customData => text().map(const MyConverter())();
}
```

## Background Isolates

Using Isolates is recommended for heavy database operations to keep the UI thread responsive.

### Setting up a Background Isolate

1. Create a function to open the connection in an isolate.
2. Use `DriftIsolate` to wrap the connection.

```dart
Future<DriftIsolate> _createDriftIsolate() async {
  final token = RootIsolateToken.instance!;
  return await DriftIsolate.spawn(() {
    BackgroundIsolateBinaryMessenger.ensureInitialized(token);
    return NativeDatabase(File('db.sqlite'));
  });
}

Future<DatabaseConnection> _connect() async {
  final isolate = await _createDriftIsolate();
  return isolate.connect();
}

// Pass this connection to your Database constructor
final db = MyDatabase(await _connect());
```

### Shared Isolates
You can also share a single `DriftIsolate` across multiple database connections or even multiple isolates.

## Best Practices

- **DAOs:** Use DAOs once your main database class grows beyond 300-500 lines or manages more than 5 tables.
- **Type Converters:** Prefer `intEnum` or `textEnum` for enums. For JSON, ensure you handle serialization errors gracefully in `fromSql`.
- **Isolates:** Always use Isolates if you expect large datasets or frequent complex queries that might cause UI jank.
- **Testing:** DAOs can be tested in isolation by providing a mock or in-memory database instance.
