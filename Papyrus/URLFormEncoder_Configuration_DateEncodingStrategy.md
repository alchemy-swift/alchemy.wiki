# URLFormEncoder.Configuration.DateEncodingStrategy

Supported date formats

``` swift
public enum DateEncodingStrategy
```

## Enumeration Cases

### `secondsSince1970`

Seconds since 1 January 1970 00:​00:​00 UTC (Unix Timestamp)

``` swift
case secondsSince1970
```

### `iso8601`

ISO 8601 formatted date

``` swift
case iso8601
```

### `custom`

Using custom callback

``` swift
case custom(: (Date, Encoder) throws -> Void)
```
