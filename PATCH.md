# PATCH

Represents a PATCH `Endpoint`.

``` swift
@propertyWrapper public class PATCH<Req: EndpointRequest, Res: Codable>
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

A PATCH REST endpoint with the given path.

``` swift
var wrappedValue: Endpoint<Req, Res>
```
