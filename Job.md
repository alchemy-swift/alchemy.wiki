# Job

An abstract block of work to be run.

``` swift
public protocol Job
```

## Requirements

### run()

The function that should be called when it's time for this
`Job` to run.

``` swift
func run() -> EventLoopFuture<Void>
```
