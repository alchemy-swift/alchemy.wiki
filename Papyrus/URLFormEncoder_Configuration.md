# URLFormEncoder.Configuration

Used to capture URLForm Coding Configuration used for encoding.

``` swift
public struct Configuration
```

## Initializers

### `init(arrayEncoding:dateEncodingStrategy:)`

Creates a new `Configuration`.

``` swift
public init(arrayEncoding: ArrayEncoding = .bracket, dateEncodingStrategy: DateEncodingStrategy = .secondsSince1970)
```

#### Parameters

  - arrayEncoding: Specified array encoding. Defaults to `.bracket`.
  - dateFormat: Format to encode date format too. Defaults to `secondsSince1970`

## Properties

### `arrayEncoding`

Specified array encoding.

``` swift
var arrayEncoding: ArrayEncoding
```

### `dateEncodingStrategy`

``` swift
var dateEncodingStrategy: DateEncodingStrategy
```
