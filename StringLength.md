# StringLength

The length of an SQL string column in characters.

``` swift
public enum StringLength
```

## Enumeration Cases

### `unlimited`

This value of this column can be any number of characters.

``` swift
case unlimited
```

### `limit`

This value of this column must be at most the provided number
of characters.

``` swift
case limit(: Int)
```
