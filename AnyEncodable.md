# AnyEncodable

An erased `Encodable`.

``` swift
public struct AnyEncodable: Encodable
```

## Inheritance

`Encodable`

## Initializers

### `init(_:)`

Initialize with a generic `Encodable` instance.

``` swift
public init<T: Encodable>(_ wrapped: T)
```

#### Parameters

  - wrapped: An instance of `Encodable`.

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
