# PrimaryKey

Represents a type that may be a primary key in a database. Out of
the box `UUID`, `String` and `Int` are supported but you can
easily support your own by conforming to this protocol.

``` swift
public protocol PrimaryKey: Hashable, Parameter, Codable
```

## Inheritance

`Codable`, `Hashable`, [`Parameter`](/Parameter)
