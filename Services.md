# Services

Provides easy access to some commonly used services in Alchemy.
These services are Injected from the global `Container`. You
can add your own services in extensions if you'd like.

``` swift
public enum Services
```

``` swift
Services.db
// equivalant to
Container.global.resolve(Database.self)
// equivalent to
@Inject
var db: Database
```

## Properties

### `db`

The main database of your app. By default, this isn't
registered, so don't forget to do so in your
`Application.setup`\!

``` swift
var db: Database
```

``` swift
struct MyServer: Application {
    func setup() {
        Services.db = PostgresDatabase(
            DatabaseConfig(
                socket: .ip(host: "localhost", port: 5432),
                database: "alchemy",
                username: "admin",
                password: "password"
            )
        )
    }
}

// Now, `Services.db` is usable elsewhere.
Services.db // `PostgresDatabase(...)` registered above
    .runRawQuery("select * from users;")
    .whenSuccess { rows in
        print("Got \(rows.count) results!")
    }
```

### `router`

The router to which all incoming requests in your application
are routed.

``` swift
var router: Router
```

### `scheduler`

A scheduler for scheduling recurring tasks.

``` swift
var scheduler: Scheduler
```

### `client`

An `HTTPClient` for making HTTP requests.

``` swift
var client: HTTPClient
```

> 

Usage:

``` swift
Services.client
    .get(url: "https://swift.org")
    .whenComplete { result in
        switch result {
        case .failure(let error):
            ...
        case .success(let response):
            ...
        }
    }
```

### `eventLoop`

The current `EventLoop`.

``` swift
var eventLoop: EventLoop
```

### `eventLoopGroup`

The `EventLoopGroup` of this application.

``` swift
var eventLoopGroup: EventLoopGroup
```

### `threadPool`

A `NIOThreadPool` for running expensive/blocking work on.

``` swift
var threadPool: NIOThreadPool
```

By default, this pool has a number of threads equal to the
number of logical cores on this machine. This pool is
created and started when first accessed.

### `lifecycle`

A `ServiceLifecycle` hooking into this application's
lifecycle.

``` swift
var lifecycle: ServiceLifecycle
```

## Methods

### `mock()`

Mocks many common services. Can be called in the `setUp()`
function of test cases.

``` swift
public static func mock()
```
