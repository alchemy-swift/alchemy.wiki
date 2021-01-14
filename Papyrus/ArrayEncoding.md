# ArrayEncoding

Configures how `Array` parameters are encoded.

``` swift
public enum ArrayEncoding
```

## Enumeration Cases

### `brackets`

An empty set of square brackets is appended to the key for every value. This is the default behavior.

``` swift
case brackets
```

### `noBrackets`

No brackets are appended. The key is encoded as is.

``` swift
case noBrackets
```
