# Scheduler

Schedules `Job`s at recurring intervals, like a cron.

``` swift
public struct Scheduler
```

Usage:

``` swift
self.scheduler
    .every(1.days.at(hr: 12), run: UpdateQueries())
    .every(1.days.at(hr: 9, min: 27, sec: 43), run: SyncSubscriptions())
    .every(1.minutes.at(sec: 30), run: RunQueries())
    .every(1.minutes, run: CheckAlerts())
```

## Methods

### `every(_:run:)`

Schedules a `Job` at a recurring interval.

``` swift
@discardableResult public func every<J: Job>(_ frequency: Frequency, run job: J) -> Scheduler
```

#### Parameters

  - frequency: The frequency at which this `Job` should be run. See `Frequency`.
  - job: The `Job` to schedule.

#### Returns

This `Scheduler` with which more `Job`s can be scheduled.
