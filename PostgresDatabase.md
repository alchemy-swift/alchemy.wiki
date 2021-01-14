# PostgresDatabase

A concrete `Database` for connecting to and querying a PostgreSQL
database.

``` swift
public final class PostgresDatabase: Database
```

## Inheritance

[`Database`](/Database)

## Initializers

### `init(config:)`

Initialize with the given configuration. The configuration
will be connected to when a query is run.

``` swift
public init(config: DatabaseConfig)
```

#### Parameters

  - config: the info needed to connect to the database.

## Properties

### `grammar`

``` swift
let grammar: Grammar
```

### `migrations`

``` swift
var migrations: [Migration] = []
```

## Methods

### `runRawQuery(_:values:)`

``` swift
public func runRawQuery(_ sql: String, values: [DatabaseValue]) -> EventLoopFuture<[DatabaseRow]>
```

### `shutdown()`

``` swift
public func shutdown() throws
```
