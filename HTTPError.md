# HTTPError

An HTTPError that can be thrown during routing. When intercepted,
Alchemy will return an error response with the status code of
this error and a body containing the message, if there is one.

``` swift
public struct HTTPError: Error, ResponseConvertible
```

Note that if you conform your own, custom `Error`s to
`ResponseConvertible`, they will be converted to that response if
they are thrown during the `Router` chain.

Usage:

``` swift
app.post("/error") {
    // Client will see a 501 response status with body
    // { "message": "This endpoint isn't implemented yet" }
    throw HTTPError(.notImplemented, "This endpoint isn't implemented yet")
}
```

## Inheritance

`Error`, [`ResponseConvertible`](/ResponseConvertible)

## Initializers

### `init(_:message:)`

Create the error with a custom `HTTPResponseStatus` and
optional message.

``` swift
public init(_ status: HTTPResponseStatus, message: String? = nil)
```

#### Parameters

  - status: The status code of this error.
  - message: The message associated with this error, defaults to nil.

## Properties

### `status`

The status code of this error.

``` swift
let status: HTTPResponseStatus
```

### `message`

An optional message to include in a

``` swift
let message: String?
```

## Methods

### `convert()`

``` swift
public func convert() throws -> EventLoopFuture<Response>
```
