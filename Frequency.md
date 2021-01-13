# Frequency

Represents a frequency that occurs at a `rate` and may have
specific requirements for when it should start running,
such as "every day at 9:​30 am".

``` swift
public protocol Frequency
```

## Requirements

### rate

The interval at which this `Frequency` is repeated.

``` swift
var rate: TimeAmount
```

### timeUntilNext()

An interval until the next time this frequency can begin.

``` swift
func timeUntilNext() -> TimeAmount
```

#### Returns

A `TimeAmount` representing the interval between now and when this frequency's start time will next occur.
