# SQL

``` swift
public struct SQL
```

## Inheritance

`Equatable`

## Initializers

### `init(_:bindings:)`

``` swift
public init(_ query: String = "", bindings: [DatabaseValue] = [])
```

### `init(_:binding:)`

``` swift
public init(_ query: String, binding: DatabaseValue)
```

## Methods

### `==(lhs:rhs:)`

``` swift
public static func ==(lhs: SQL, rhs: SQL) -> Bool
```
