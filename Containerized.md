# Containerized

Conform a class to `Containerized` lets the `@Inject` property
wrapper know that there is a custom container from which
services should be resolved.

``` swift
public protocol Containerized: class
```

If the enclosing type of the property wrapper is not
`Containerized`, injected services will be resolved
from `Container.global`.

Usage:

``` swift
final class UsersController: Containerized {
    let container = Container()

    // Will be resolved from `self.container` instead of
    // `Container.global`
    @Inject var database: Database
}
```

## Inheritance

`class`

## Requirements

### container

The container from which `@Inject`ed services on this type
should be resolved.

``` swift
var container: Container
```
