# Grammar

Used for compiling query builders into raw SQL statements.

``` swift
open class Grammar
```

## Methods

### `compileSelect(query:)`

``` swift
open func compileSelect(query: Query) throws -> SQL
```

### `compileJoins(_:joins:)`

``` swift
open func compileJoins(_ query: Query, joins: [JoinClause]?) -> SQL?
```

### `compileGroups(_:groups:)`

``` swift
open func compileGroups(_ query: Query, groups: [String]) -> SQL?
```

### `compileHavings(_:)`

``` swift
open func compileHavings(_ query: Query) -> SQL?
```

### `compileOrders(_:orders:)`

``` swift
open func compileOrders(_ query: Query, orders: [OrderClause]) -> SQL?
```

### `compileLimit(_:limit:)`

``` swift
open func compileLimit(_ query: Query, limit: Int?) -> SQL?
```

### `compileOffset(_:offset:)`

``` swift
open func compileOffset(_ query: Query, offset: Int?) -> SQL?
```

### `compileInsert(_:values:)`

``` swift
open func compileInsert(_ query: Query, values: [OrderedDictionary<String, Parameter>]) throws -> SQL
```

### `compileUpdate(_:values:)`

``` swift
open func compileUpdate(_ query: Query, values: [String: Parameter]) throws -> SQL
```

### `compileUpdateColumns(_:values:)`

``` swift
open func compileUpdateColumns(_ query: Query, values: [String: Parameter]) -> SQL
```

### `compileDelete(_:)`

``` swift
open func compileDelete(_ query: Query) throws -> SQL
```

### `compileCreate(table:ifNotExists:columns:)`

``` swift
open func compileCreate(table: String, ifNotExists: Bool, columns: [CreateColumn]) -> SQL
```

### `compileRename(table:to:)`

``` swift
open func compileRename(table: String, to: String) -> SQL
```

### `compileDrop(table:)`

``` swift
open func compileDrop(table: String) -> SQL
```

### `compileAlter(table:dropColumns:addColumns:)`

``` swift
open func compileAlter(table: String, dropColumns: [String], addColumns: [CreateColumn]) -> [SQL]
```

### `compileRenameColumn(table:column:to:)`

``` swift
open func compileRenameColumn(table: String, column: String, to: String) -> SQL
```

### `compileCreateIndexes(table:indexes:)`

``` swift
open func compileCreateIndexes(table: String, indexes: [CreateIndex]) -> [SQL]
```

### `compileDropIndex(table:indexName:)`

``` swift
open func compileDropIndex(table: String, indexName: String) -> SQL
```

### `typeString(for:)`

``` swift
open func typeString(for type: ColumnType) -> String
```

### `jsonLiteral(from:)`

``` swift
open func jsonLiteral(from jsonString: String) -> String
```
