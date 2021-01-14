# URLQuery

Represents a value in the query of an endpoint's URL.

``` swift
@propertyWrapper public struct URLQuery<Value: Codable>: Codable, AnyQuery
```

## Inheritance

`AnyQuery`, `Codable`

## Initializers

### `init(wrappedValue:)`

Initialize with a query value.

``` swift
public init(wrappedValue: Value)
```

#### Parameters

  - wrappedValue: The value of this query item.

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `value`

``` swift
var value: Codable
```

### `wrappedValue`

The value of the query item.

``` swift
var wrappedValue: Value
```
