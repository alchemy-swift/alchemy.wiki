# URLFormEncoder.Configuration.ArrayEncoding

Supported array encodings.

``` swift
public enum ArrayEncoding
```

## Enumeration Cases

### `bracket`

Arrays are serialized as separate values with bracket suffixed keys.
For example, `foo = [1,2,3]` would be serialized as `foo[]=1&foo[]=2&foo[]=3`.

``` swift
case bracket
```

### `separator`

Arrays are serialized as a single value with character-separated items.
For example, `foo = [1,2,3]` would be serialized as `foo=1,2,3`.

``` swift
case separator(: Character)
```

### `values`

Arrays are serialized as separate values.
For example, `foo = [1,2,3]` would be serialized as `foo=1&foo=2&foo=3`.

``` swift
case values
```
