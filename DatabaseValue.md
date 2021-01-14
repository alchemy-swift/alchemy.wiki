# DatabaseValue

Represents the type / value combo of an SQL database field. These
don't necessarily correspond to a specific SQL database's types;
they just represent the types that Alchemy current supports.

``` swift
public enum DatabaseValue
```

All fields are optional by default, it's up to the end user to
decide if a nil value in that field is appropriate and
potentially throw an error.

## Inheritance

`Equatable`, [`Parameter`](/Parameter)

## Enumeration Cases

### `int`

An `Int` value.

``` swift
case int(: Int?)
```

### `double`

A `Double` value.

``` swift
case double(: Double?)
```

### `bool`

A `Bool` value.

``` swift
case bool(: Bool?)
```

### `string`

A `String` value.

``` swift
case string(: String?)
```

### `date`

A `Date` value.

``` swift
case date(: Date?)
```

### `json`

A JSON value, given as `Data`.

``` swift
case json(: Data?)
```

### `uuid`

A `UUID` value.

``` swift
case uuid(: UUID?)
```

## Properties

### `isNil`

Indicates if the associated value inside this enum is nil.

``` swift
var isNil: Bool
```

### `value`

``` swift
var value: DatabaseValue
```
