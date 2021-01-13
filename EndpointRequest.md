# EndpointRequest

A type that can be the `Request` type of an `Endpoint`.

``` swift
public protocol EndpointRequest: Codable
```

## Inheritance

`Codable`

## Requirements

### bodyEncoding

The method of encoding for the request body. Defaults to
`.json`.

``` swift
var bodyEncoding: BodyEncoding
```
