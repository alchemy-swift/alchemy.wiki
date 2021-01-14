# FrequencyTyped

A generic frequency for handling amounts of time.

``` swift
public struct FrequencyTyped<T: TimeUnit>: Frequency
```

## Inheritance

[`Frequency`](/Frequency)

## Properties

### `rate`

``` swift
var rate: TimeAmount
```

## Methods

### `timeUntilNext()`

``` swift
public func timeUntilNext() -> TimeAmount
```
