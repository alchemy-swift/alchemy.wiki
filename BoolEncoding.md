# BoolEncoding

Configures how `Bool` parameters are encoded.

``` swift
public enum BoolEncoding
```

## Enumeration Cases

### `numeric`

Encode `true` as `1` and `false` as `0`. This is the default behavior.

``` swift
case numeric
```

### `literal`

Encode `true` and `false` as string literals.

``` swift
case literal
```
