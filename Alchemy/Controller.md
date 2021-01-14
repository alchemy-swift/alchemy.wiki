# Controller

Represents a type that adds handlers to a router. Used for
organizing your app's handlers
into smaller components.

``` swift
public protocol Controller
```

## Requirements

### route(\_:​)

Add this controller's handlers to a router.

``` swift
func route(_ app: Application)
```

#### Parameters

  - router: The Router on which to add handlers.
