# StaticFileMiddleware

Middleware for serving static files from a given directory.

``` swift
public struct StaticFileMiddleware: Middleware
```

Usage:

``` swift
self.router.globalMiddlewares = [
    // Will server static files from the 'Public' directory of
    // your project.
    StaticFileMiddleware(from: "Public")
]
```

Now your router will serve the files that are in the `Public`
directory.

## Inheritance

[`Middleware`](/Middleware)

## Initializers

### `init(from:)`

Creates a new middleware to serve static files from a given
directory. Directory defaults to "public/".

``` swift
public init(from directory: String = "Public/")
```

#### Parameters

  - directory: The directory to server static files from. Defaults to "Public/".

## Methods

### `intercept(_:next:)`

``` swift
public func intercept(_ request: Request, next: @escaping Next) throws -> EventLoopFuture<Response>
```
