# Body

Represents the body of a request.

``` swift
@propertyWrapper public struct Body<Value: Codable>: Codable, AnyBody
```

## Inheritance

[`AnyBody`](/AnyBody), `Codable`

## Initializers

### `init(wrappedValue:)`

Initialize with a content value.

``` swift
public init(wrappedValue: Value)
```

#### Parameters

  - wrappedValue: The content of this request.

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `wrappedValue`

The value of the this body.

``` swift
var wrappedValue: Value
```

### `content`

``` swift
var content: AnyEncodable
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
