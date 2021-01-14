# Header

Represents an item in a request's headers.

``` swift
@propertyWrapper public struct Header: Codable
```

## Inheritance

`Codable`

## Initializers

### `init(wrappedValue:)`

Initialize with a header value. The key for this header will
be the name of the property this wraps.

``` swift
public init(wrappedValue: String)
```

#### Parameters

  - wrappedValue: The value of this header.

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `wrappedValue`

The value of the this header.

``` swift
var wrappedValue: String
```
