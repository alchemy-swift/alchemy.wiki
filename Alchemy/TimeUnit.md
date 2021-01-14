# TimeUnit

A unit of time.

``` swift
public protocol TimeUnit
```

## Requirements

### time(\_:​)

Returns a `TimeAmount` for a measure of time with this unit.

``` swift
static func time(_ value: Int64) -> TimeAmount
```

  - Returns An interval representing `value` units of this
    `TimeUnit`.

#### Parameters

  - value: The measurement of time.
