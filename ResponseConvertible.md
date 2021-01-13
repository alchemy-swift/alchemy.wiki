# ResponseConvertible

Represents any type that can be converted into a response & is
thus returnable from a request handler.

``` swift
public protocol ResponseConvertible
```

## Requirements

### convert()

Takes the response and turns it into an
`EventLoopFuture<Response>`.

``` swift
func convert() throws -> EventLoopFuture<Response>
```

#### Throws

Any error that might occur when this is turned into a `Response` future.

#### Returns

A future containing an `Response` to respond to a `Request` with.
