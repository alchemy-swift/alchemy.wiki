# Request

A simplified Request type as you'll come across in many web
frameworks

``` swift
public final class Request
```

## Inheritance

[`DecodableRequest`](/DecodableRequest)

## Properties

### `defaultJSONDecoder`

The default JSONDecoder with which to decode HTTP request
bodies.

``` swift
var defaultJSONDecoder
```

### `head`

The head contains all request "metadata" like the URI and
request method.

``` swift
let head: HTTPRequestHead
```

The headers are also found in the head, and they are often
used to describe the body as well.

### `components`

The url components of this request.

``` swift
let components: URLComponents?
```

### `pathParameters`

The any parameters inside the path.

``` swift
var pathParameters: [PathParameter] = []
```

### `method`

The HTTPMethod of the request.

``` swift
var method: HTTPMethod
```

### `path`

The path of the request. Does not include the query string.

``` swift
var path: String
```

### `headers`

Any headers associated with the request.

``` swift
var headers: HTTPHeaders
```

### `queryItems`

Any query items parsed from the URL. These are not percent
encoded.

``` swift
var queryItems: [URLQueryItem]
```

### `body`

The body is a wrapper used to provide simple access to any
body data, such as JSON.

``` swift
var body: HTTPBody?
```

## Methods

### `header(for:)`

``` swift
public func header(for key: String) -> String?
```

### `query(for:)`

``` swift
public func query(for key: String) -> String?
```

### `pathComponent(for:)`

``` swift
public func pathComponent(for key: String) -> String?
```

### `decodeBody(encoding:)`

``` swift
public func decodeBody<T>(encoding: BodyEncoding = .json) throws -> T where T: Decodable
```

### `getAuth()`

Get any authorization data from the request's `Authorization`
header.

``` swift
public func getAuth() -> HTTPAuth?
```

#### Returns

An `HTTPAuth` representing relevant info in the `Authorization` header, if it exists. Currently only supports `Basic` and `Bearer` auth.

### `basicAuth()`

Gets any `Basic` authorization data from this request.

``` swift
public func basicAuth() -> HTTPAuth.Basic?
```

#### Returns

The data from the `Authorization` header, if the authorization type is `Basic`.

### `bearerAuth()`

Gets any `Bearer` authorization data from this request.

``` swift
public func bearerAuth() -> HTTPAuth.Bearer?
```

#### Returns

The data from the `Authorization` header, if the authorization type is `Bearer`.

### `pathParameter(named:)`

Returns the first `PathParameter` for the given key, if there
is one.

``` swift
public func pathParameter(named key: String) -> PathParameter?
```

Use this to fetch any parameters from the path.

``` 
app.post("/users/:user_id") { request in
    let theUserID = request.pathParameter(named: "user_id")?.stringValue
    ...
}
```

### `set(_:)`

Sets a value associated with this request. Useful for setting
objects with middleware.

``` swift
@discardableResult public func set<T>(_ value: T) -> Self
```

Usage:

``` 
struct ExampleMiddleware: Middleware {
    func intercept(_ request: Request) -> EventLoopFuture<Request> {
        let someData: SomeData = ...
        request.set(someData)
        return .new(value: request)
    }
}

app
    .use(ExampleMiddleware())
    .on(.GET, at: "/example") { request in
        let theData = try request.get(SomeData.self)
    }

```

#### Parameters

  - value: The value to set.

#### Returns

`self`, with the new value set internally for access with `self.get(Value.self)`.

### `get(_:)`

Gets a value associated with this request, throws if there is
not a value of type `T` already set.

``` swift
public func get<T>(_ type: T.Type = T.self) throws -> T
```

#### Parameters

  - type: The type of the associated value to get from the request.

#### Throws

An `AssociatedValueError` if there isn't a value of type `T` found associated with the request.

#### Returns

The value of type `T` from the request.
