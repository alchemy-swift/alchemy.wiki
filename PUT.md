# PUT

Represents a PUT `Endpoint`.

``` swift
@propertyWrapper public class PUT<Req: EndpointRequest, Res: Codable>
```

## Initializers

### `init(_:)`

Initialize with a path.

``` swift
public init(_ path: String)
```

#### Parameters

  - path: The path of the endpoint.

## Properties

### `wrappedValue`

A PUT REST endpoint with the given path.

``` swift
var wrappedValue: Endpoint<Req, Res>
```
