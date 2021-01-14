# HTTPAuth

A type representing any auth that may be on an HTTP request.
Supports `Basic` and `Bearer`.

``` swift
public enum HTTPAuth
```

## Enumeration Cases

### `basic`

The `Authorization` of this request is `Basic`.

``` swift
case basic(: Basic)
```

### `bearer`

The `Authorization` of this request is `Bearer`.

``` swift
case bearer(: Bearer)
```
