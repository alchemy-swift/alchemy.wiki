# SQLJSON

A type used to signify that a column on a database has a JSON
type.

``` swift
public struct SQLJSON: Sequelizable
```

This type can't be instantiated and so can't be passed to the
generic `default` function on `CreateColumnBuilder`. Instead,
opt to use `.default(jsonString:)` or `.default(encodable:)`
to set a default value for a JSON column.

## Inheritance

[`Sequelizable`](/Sequelizable)

## Methods

### `toSQL()`

``` swift
public func toSQL() -> SQL
```
