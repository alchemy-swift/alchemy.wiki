# Model

An ActiveRecord-esque type used for modeling a table in a
relational database. Contains many extensions for making
database queries, supporting relationships & much more.

``` swift
public protocol Model: Identifiable, ModelMaybeOptional
```

> 

## Inheritance

`Identifiable`, [`ModelMaybeOptional`](/ModelMaybeOptional)

## Requirements

### id

The identifier / primary key of this type.

``` swift
var id: Self.Identifier?
```

### tableName

The table with which this object is associated. Defaults to
`String(describing:​ Self.self)` aka the name of the type. Can
be overridden for custom table names.

``` swift
var tableName: String
```

``` swift
struct User: Model {
    static var tableName: String = "my_user_table"

    var id: Int?
    let name: String
    let email: String
}
```

### keyMappingStrategy

How should the Swift `CodingKey`s be mapped to database
columns? Defaults to `.convertToSnakeCase`. Can be
overridden on a per-type basis.

``` swift
var keyMappingStrategy: DatabaseKeyMappingStrategy
```

### belongsToColumnSuffix

When mapping a &#16;`Model` to an SQL table, `@BelongsTo`
properties will have their property names suffixed by this
`String`. Defaults to `Id`. This value is affected by
`keyMappingStrategy`, so if the `keyMappingStrategy` of the
database is `.convertToSnakeCase`, the default suffix will
effectively be `_id`.

``` swift
var belongsToColumnSuffix: String
```

Usage:

``` swift
struct User: Model {
    ...
    @BelongsTo
    var parent: User // will map to column `parentId` of type
                     // `User.ID`.
}
```

### jsonDecoder

The `JSONDecoder` to use when decoding any JSON fields of this
type. A JSON field is any `Codable` field that doesn't have a
corresponding `DatabaseValue`.

``` swift
var jsonDecoder: JSONDecoder
```

Defaults to `JSONDecoder()`.

### jsonEncoder

The `JSONEncoder` to use when decoding any JSON fields of this
type. A JSON field is any `Codable` field on this type that
doesn't have a corresponding `DatabaseValue`.

``` swift
var jsonEncoder: JSONEncoder
```

Defaults to `JSONEncoder()`.
