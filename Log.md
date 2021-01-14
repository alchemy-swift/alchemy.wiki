# Log

Convenience struct for logging logs of various levels to a default
`Logger`. By default, this logger has label `Alchemy`.

``` swift
public struct Log
```

``` swift
Log.debug("Hello, world!")
```

You can set a custom default logger like so:

``` swift
// In Application.setup...
Log.logger = Logger(label: "my_default_logger")
```

## Properties

### `logger`

The logger to which all logs will be logged. By default it's a
logger with label `Alchemy`.

``` swift
var logger
```

## Methods

### `trace(_:metadata:)`

Log a message with the `Logger.Level.trace` log level.

``` swift
public static func trace(_ message: String, metadata: Logger.Metadata? = nil)
```

#### Parameters

  - message: the message to log.
  - metadata: any metadata (a typealias of `[String: Logger.MetadataType]`) to log.

### `debug(_:metadata:)`

Log a message with the `Logger.Level.trace` log level.

``` swift
public static func debug(_ message: String, metadata: Logger.Metadata? = nil)
```

#### Parameters

  - message: the message to log.
  - metadata: any metadata (a typealias of `[String: Logger.MetadataType]`) to log.

### `info(_:metadata:)`

Log a message with the `Logger.Level.info` log level.

``` swift
public static func info(_ message: String, metadata: Logger.Metadata? = nil)
```

#### Parameters

  - message: the message to log.
  - metadata: any metadata (a typealias of `[String: Logger.MetadataType]`) to log.

### `notice(_:metadata:)`

Log a message with the `Logger.Level.notice` log level.

``` swift
public static func notice(_ message: String, metadata: Logger.Metadata? = nil)
```

#### Parameters

  - message: the message to log.
  - metadata: any metadata (a typealias of `[String: Logger.MetadataType]`) to log.

### `warning(_:metadata:)`

Log a message with the `Logger.Level.warning` log level.

``` swift
public static func warning(_ message: String, metadata: Logger.Metadata? = nil)
```

#### Parameters

  - message: the message to log.
  - metadata: any metadata (a typealias of `[String: Logger.MetadataType]`) to log.

### `error(_:metadata:)`

Log a message with the `Logger.Level.error` log level.

``` swift
public static func error(_ message: String, metadata: Logger.Metadata? = nil)
```

#### Parameters

  - message: the message to log.
  - metadata: any metadata (a typealias of `[String: Logger.MetadataType]`) to log.

### `critical(_:metadata:)`

Log a message with the `Logger.Level.critical` log level.

``` swift
public static func critical(_ message: String, metadata: Logger.Metadata? = nil)
```

#### Parameters

  - message: the message to log.
  - metadata: any metadata (a typealias of `[String: Logger.MetadataType]`) to log.
