# PapyrusClientError

An error that occurred when requesting a `Papyrus.Endpoint`.

``` swift
public struct PapyrusClientError: Error
```

## Inheritance

`Error`

## Properties

### `message`

What went wrong.

``` swift
let message: String
```

### `response`

The `HTTPClient.Response` of the failed response.

``` swift
let response: HTTPClient.Response
```
