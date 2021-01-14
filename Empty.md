# Empty

Represents an Empty request or response on an `Endpoint`.

``` swift
public struct Empty: EndpointRequest
```

A workaround for not being able to conform `Void` to `Codable`.

## Inheritance

[`EndpointRequest`](/EndpointRequest)

## Properties

### `value`

Static `Empty` instance used for all `Empty` responses and
requests.

``` swift
let value
```
