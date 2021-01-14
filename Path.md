# Path

Represents a path component value on an endpoint. This value will
replace a path component with the name of the property this
wraps.

``` swift
@propertyWrapper public struct Path: Codable
```

## Inheritance

`Codable`

## Initializers

### `init(wrappedValue:)`

Initialize with a path component value.

``` swift
public init(wrappedValue: String)
```

#### Parameters

  - wrappedValue: The value of this path component.

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `wrappedValue`

The value of this path component.

``` swift
var wrappedValue: String
```
