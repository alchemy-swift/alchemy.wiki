# ColumnType

An abstraction around various supported SQL column types.
`Grammar`s will map the `ColumnType` to the backing
dialect type string.

``` swift
public enum ColumnType
```

## Enumeration Cases

### `increments`

Self incrementing integer.

``` swift
case increments
```

### `int`

Integer.

``` swift
case int
```

### `double`

Double.

``` swift
case double
```

### `string`

String, with a given max length.

``` swift
case string(: StringLength)
```

### `uuid`

UUID.

``` swift
case uuid
```

### `bool`

Boolean.

``` swift
case bool
```

### `date`

Date.

``` swift
case date
```

### `json`

JSON.

``` swift
case json
```
