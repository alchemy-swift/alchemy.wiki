# Application

The core type for an Alchemy application. Implement this & it's
`setup` function, then call `MyApplication.launch()` in your
`main.swift`.

``` swift
public protocol Application
```

``` swift
// MyApplication.swift
struct App: Application {
    func setup() {
        self.get("/hello") { _ in
            "Hello, world!"
        }
        ...
    }
}

// main.swift
App.launch()
```

## Requirements

### setup()

Called before any launch command is run. Called AFTER any
environment is loaded and the global
`MultiThreadedEventLoopGroup` is set. Called on an event loop,
so `Services.eventLoop` is available for use if needed.

``` swift
func setup()
```
