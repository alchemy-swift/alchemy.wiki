# BodyEncoding

Indicates the type of a request's body. The content type affects
how and where the content is encoded.

``` swift
public enum BodyEncoding
```

## Enumeration Cases

### `json`

The content of this request is encoded to its body as JSON.

``` swift
case json
```

### `urlEncoded`

The content of this request is encoded to its URL.

``` swift
case urlEncoded
```
