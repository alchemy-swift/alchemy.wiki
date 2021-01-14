# AlterTableBuilder

A builder for altering the columns of an existing table.

``` swift
public final class AlterTableBuilder: CreateTableBuilder
```

## Inheritance

[`CreateTableBuilder`](/CreateTableBuilder)

## Methods

### `drop(column:)`

Drop a column.

``` swift
public func drop(column: String)
```

#### Parameters

  - column: The name of the column to drop.

### `rename(column:to:)`

Rename a column.

``` swift
public func rename(column: String, to: String)
```

#### Parameters

  - column: The name of the column to rename.
  - to: The new name for the column.

### `drop(index:)`

Drop an index.

``` swift
public func drop(index: String)
```

#### Parameters

  - index: The name of the index to drop.
