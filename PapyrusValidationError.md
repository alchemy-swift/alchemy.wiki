# PapyrusValidationError

An error related to decoding a type from a `DecodableRequest`.

``` swift
public struct PapyrusValidationError: Error
```

## Inheritance

`Error`, [`ResponseConvertible`](/ResponseConvertible)

## Initializers

### `init(_:)`

Create an error with the specified message.

``` swift
public init(_ message: String)
```

#### Parameters

  - message: What went wrong.

## Properties

### `message`

What went wrong.

``` swift
let message: String
```

## Methods

### `convert()`

``` swift
public func convert() throws -> EventLoopFuture<Response>
```
