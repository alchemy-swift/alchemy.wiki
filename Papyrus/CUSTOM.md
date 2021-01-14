# CUSTOM

Represents an `Endpoint` with a custom HTTP method.

``` swift
@propertyWrapper public class CUSTOM<Req: EndpointRequest, Res: Codable>
```

## Initializers

### `init(method:_:)`

Initialize with a method and path.

``` swift
public init(method: String, _ path: String)
```

#### Parameters

  - method: The string of the HTTP method of the endpoint.
  - path: The path of the endpoint.

## Properties

### `wrappedValue`

A REST endpoint with the given method & path.

``` swift
var wrappedValue: Endpoint<Req, Res>
```
