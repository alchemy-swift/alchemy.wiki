# BasicAuthMiddleware

A `Middleware` type configured to work with `BasicAuthable`. This
middleware will intercept requests and queries the table backing
`B` for a row matching the basic auth headers of the request. If a
matching row is found, that value will be associated with the
request. If there is no `Authentication:​ Basic ...` header, or the
basic auth values don't match a row in the database, an
`HTTPError(.unauthorized)` will be thrown.

``` swift
public struct BasicAuthMiddleware<B: BasicAuthable>: Middleware
```

## Inheritance

[`Middleware`](/Middleware)

## Methods

### `intercept(_:next:)`

``` swift
public func intercept(_ request: Request, next: @escaping Next) -> EventLoopFuture<Response>
```
